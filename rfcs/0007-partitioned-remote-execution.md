# RFC: Partitioned Remote Execution (Cloud Offload)

- Start Date: 2026-07-21
- Target Major Version: Frontend 1.x + ComfyUI backend (additive; no breaking change)
- Reference Issues:
  - https://github.com/comfyanonymous/ComfyUI/issues/8056 (worker control-plane API request)
  - https://github.com/Comfy-Org/rfcs/blob/main/rfcs/0005-subgraph.md (subgraphs — the natural marking UI)
  - https://github.com/Comfy-Org/comfy-remote-nodes (RNP/1 — the complementary server-published-nodes direction)
- Implementation PR: (leave this empty)

## Summary

Let a user draw a boundary around part of their local workflow — a subgraph or a
group — and have exactly that part execute on a remote ComfyUI, while the rest of
the workflow runs locally, with live per-node progress and previews flowing back
into the local client as if the remote nodes were local.

This RFC standardizes three things, and deliberately nothing more:

1. **Partition marking** — a small, versioned metadata object attached to an
   RFC-0005 subgraph (or a group, for flat workflows) that designates its
   contents for remote execution, plus the queue-time compilation of that
   boundary into gateway/bridge nodes — including compilation of
   asset-residency constraints (an asset tagged *on-prem only* prevents any
   partition that uses it from routing to rented hardware, while still
   permitting operator-controlled machines).
2. **A boundary-value bundle format** (`comfy.partition.bundle.v1`) — a
   pickle-free, safetensors-based container for the values that cross the
   partition boundary, with explicit portability rules: tensors, JSON-compatible
   data, and file artifacts are portable; live objects (`MODEL`, `CLIP`, `VAE`,
   …) are rejected *before* anything is queued, with a "move the loader inside
   the partition" error.
3. **Progress relay as a first-class protocol** — the remote executor's
   per-node `executing` / `executed` / `progress` / preview events are captured,
   sequenced, and re-emitted into the local client's event stream with a
   node-identity mapping, so the still-visible nodes inside the partition light
   up, show percentages, and stream previews exactly like local nodes. A
   partition that shows only a spinner until completion is explicitly
   non-compliant.

**What stays out of core:** how the remote ComfyUI comes to exist. Provisioning
is hidden behind a small pluggable *executor backend* interface. Core ships the
protocol, the compiler, the bundle library, the relay plumbing, and a loopback
reference backend (any reachable ComfyUI URL). The default *cloud* backend —
the reference implementation of the full provisioning lifecycle — targets
RunPod; Vast.ai is specified as an alternative backend and doubles as the
worked example of how a new provider plugs into the interface; Comfy Cloud can
implement the exact same interface. No provider is hard-coded into the
protocol.

This is complementary to the Remote Node Protocol (RNP/1) shipped in
`comfy-remote-nodes`. RNP/1 answers *"how does a server publish executable nodes
into a local graph?"* This RFC answers the inverse question: *"how does a local
graph designate an arbitrary user-authored subgraph for execution somewhere
else?"* The two share infrastructure needs (typed value transport, async
execute/cancel, streaming progress — the last of which RNP/1 lists as not yet
done) and this RFC is written so its pieces can be adopted by RNP rather than
duplicating it.

## Basic example

A user on a 12 GB laptop GPU builds a video workflow. The video-generation
portion needs ~40 GB of VRAM; everything else (prompt building, image loading,
post-processing, interpolation, save) runs fine locally.

1. The user selects the video-generation nodes (model loader, conditioning,
   sampler, decode) and converts them to a subgraph (RFC 0005), or draws a
   group around them.
2. From the selection toolbox they choose **"Execute remotely"**. The subgraph
   gets a visible colored boundary and a `partition` metadata object. The nodes
   inside remain fully visible and editable — marking a partition never
   collapses it into an opaque proxy node.
3. They press **Queue**. Before anything is submitted, the frontend compiler
   validates every link crossing the boundary. A `MODEL` link crossing the
   boundary fails immediately with:

   > `Input 14.model is MODEL, which cannot cross a partition boundary. Move its
   > loader into the remote partition.`

   The user drags the checkpoint loader inside the boundary and queues again.
4. The local graph executes normally until it reaches the partition. Boundary
   inputs (an `IMAGE`, a `STRING`, an `INT` seed) are packed into a bundle and
   handed to the configured executor backend — by default the RunPod backend,
   which rents a GPU matching the partition's `backend_options` — along with
   the compiled remote sub-workflow. While the remote side runs, the local
   canvas shows a `renting RTX 6000 Ada…` provisioning status and then, on the
   original nodes inside the boundary: which node is executing (highlighted),
   which are done or cached, the sampler's step progress, live latent previews,
   and an overall percentage on the boundary title
   (`Remote partition · 63% · node 17`).
5. The remote side finishes, output bundles come back, and the local downstream
   graph resumes with ordinary `LATENT`/`IMAGE` values. Cancelling the local
   prompt cancels the remote prompt. A remote node error is reported *on that
   node* in the local canvas, not as an anonymous gateway failure.

The workflow JSON remains loadable on any ComfyUI: the partition metadata is
additive, and with no backend configured the marked nodes simply execute
locally.

### Marking metadata (attached to the subgraph/group)

```json
{
  "version": 1,
  "enabled": true,
  "partition_id": "8c7f0f0e-6d0e-4a54-9c31-2f1f2f6f0b7a",
  "backend": "runpod",
  "backend_options": {
    "gpu_type": "any",
    "min_gpu_ram_gb": 48,
    "keep_warm": true
  }
}
```

`backend` selects a registered executor backend by name; `"runpod"` is the
default cloud backend, with `"vast"` and `"loopback"` selectable in the same
dropdown (the configuration dialog offers **RunPod (default) / Vast.ai /
Loopback (URL) / any other registered backend**). `backend_options` is an
opaque object passed through to the chosen backend (GPU type, VRAM floor,
keep-warm, region, …) — core does not interpret it, so provider knobs never
leak into the protocol.

## Motivation

**The constraint being solved:** a single workflow frequently has heterogeneous
hardware requirements. One section needs 40–80 GB of VRAM or a specific
accelerator for two minutes; the rest runs comfortably on the user's machine,
uses their local files, and benefits from local iteration speed. Today the
user's options are all-or-nothing:

- Run the *whole* workflow remotely (Comfy Cloud, `ComfyUI-Distributed`,
  RunPod templates). This forfeits local files, local custom nodes, local
  iteration on the cheap 90% of the graph, and privacy for inputs that never
  needed to leave the machine.
- Split the workflow *by hand* into two workflows and ship intermediate values
  between instances (`ComfyUI_NetDist`'s `SaveLatentNumpy`-style nodes). This
  works but is manual, fragile, loses caching, and — critically — loses all
  execution feedback: the local side blocks blindly.
- Use provider-specific cloud nodes (BizyAir, core API Nodes). These prove that
  *cloud-executing nodes inside a local graph* are accepted, mainstream UX —
  but each covers only the node set its provider chose to wrap, and the user
  cannot point them at an arbitrary subgraph of their own nodes.

Meanwhile, issue #8056 ("Allow for job workers support") has asked since May
2025 for exactly the control-plane piece — a standard way for external compute
to take work from a ComfyUI — and has sat unanswered, arguably because the
*data-plane* questions (what crosses the boundary, in what format, with what
feedback) were unspecified. This RFC specifies them.

The expected outcome:

- Any user can offload any VRAM-heavy region of any workflow with two clicks,
  keeping the rest local.
- The ecosystem gets one neutral bundle format and one progress-relay contract,
  instead of each cloud vendor inventing incompatible ones inside custom nodes.
- Comfy Cloud gains a natural hybrid story (local graph, cloud partition) by
  implementing one backend interface — without core hard-coding any provider.
- RNP gains its missing streaming-execute design from a protocol that has to
  solve it anyway.

If this RFC is rejected, the motivating constraints remain: heterogeneous
hardware needs within one graph, no standard boundary-value format safer than
pickle, and no standard way for remote execution progress to reach the local
client.

## Detailed design

### Terminology

- **Partition** — a user-marked set of nodes designated for remote execution.
- **Boundary link** — a link with exactly one endpoint inside the partition.
- **Boundary value** — the runtime value carried by a boundary link.
- **Bundle** — the serialized container for one boundary value
  (`comfy.partition.bundle.v1`).
- **Job spec** — the compiled description of one partition execution
  (`comfy.partition.job.v1`).
- **Executor backend** — the pluggable component that takes a job spec plus
  input bundles, causes a remote ComfyUI to execute it, streams events back,
  and returns output bundles.
- **Relay event** — a remote execution event re-emitted into the local client
  event stream (`partition_progress`).

All schema identifiers are versioned independently of ComfyUI releases.
Readers MUST reject unknown schema identifiers.

### Part 1 — Partition marking and queue-time compilation

#### Marking

A partition is an RFC-0005 subgraph (preferred) or a LiteGraph group whose
flags contain the `partition` object shown in the Basic example. Both carriers
are supported because both survive workflow serialization today; subgraphs are
the better long-term home since they already define an explicit input/output
boundary, which makes boundary links first-class rather than inferred.

Rules:

- The original nodes remain visible and editable. Marking never replaces them
  with a proxy node.
- Partitions may not overlap (a node belongs to at most one partition);
  overlapping marks are a queue-time error.
- Partitions may be nested only via subgraph nesting, in which case the
  outermost marked boundary wins and inner marks are inert.
- `enabled: false` leaves the metadata in place but executes locally —
  a one-click A/B between local and remote.
- Multiple independent partitions in one workflow may execute concurrently;
  partitions with a data dependency execute in graph order (this falls out of
  ordinary execution-order rules, see compilation below).

#### Queue-time compilation

Compilation happens in the frontend during `graphToPrompt`, after subgraph
flattening, on the API-format prompt. For each enabled partition:

1. **Collect members.** Resolve the partition's member node IDs in the
   flattened prompt. (For subgraph carriers, the flattener's node-ID mapping is
   recorded so relay events can be routed back to visible nodes — see Part 3.)
2. **Validate the boundary.** For every boundary link, resolve the concrete
   socket type and apply the portability rules of Part 2. Validation failures
   abort the queue *before* any upload, submission, or paid provisioning, and
   name the exact node, socket, and remedy.
3. **Split the prompt.**
   - Member nodes are copied into a *remote prompt* and removed from the local
     prompt.
   - Each inbound boundary link becomes a `PartitionInput` bridge node in the
     remote prompt (keyed `input_0000`, `input_0001`, …) feeding the original
     socket; the original upstream link is rewired into the local gateway (see
     below).
   - Each *distinct* member output consumed outside becomes a
     `PartitionOutput` bridge node in the remote prompt (keyed `output_0000`,
     …). Multiple external consumers of the same socket share one boundary
     output.
4. **Emit local plumbing.** The local prompt gains:
   - one hidden **`PartitionGateway`** node per partition, carrying the JSON
     job spec, the backend selection, a timeout, and the boundary inputs as
     dynamic inputs (`input_NNNN`). It is an output-style async node: it packs
     input bundles, invokes the executor backend, republishes relay events, and
     returns a single opaque `PARTITION_RESULT` value. It is marked
     non-idempotent; caching rules are below.
   - one hidden **`PartitionExtract`** node per boundary output, taking the
     `PARTITION_RESULT` plus a boundary key and declared type name, and
     returning an ordinary ComfyUI value. External consumers are rewired to
     these extractors, so the unchanged downstream graph simply resumes.

   Gateway and extract nodes are compiler-generated, hidden from the node
   library, and never persisted in workflow JSON — the workflow keeps only the
   marking metadata, so it stays fully portable and editable.

#### Job spec — `comfy.partition.job.v1`

```json
{
  "schema": "comfy.partition.job.v1",
  "partition_id": "8c7f0f0e-…",
  "workflow": { "…": "API-format prompt: member nodes + PartitionInput/PartitionOutput bridges" },
  "inputs": [
    { "key": "input_0000", "type": "IMAGE",  "target_node": "12", "target_input": "image" },
    { "key": "input_0001", "type": "STRING", "target_node": "9",  "target_input": "text" }
  ],
  "outputs": [
    { "key": "output_0000", "type": "LATENT", "source_node": "17", "source_output": 0 }
  ],
  "runner": { "profile": "comfyui", "gpu_type": "any", "min_gpu_ram_gb": 48, "keep_warm": false }
}
```

The marking metadata's `backend_options` compiles into the job spec's `runner`
object: the runtime-environment requirements the backend must satisfy (a named
runner profile plus GPU constraints), kept separate from provider-specific
knobs so the job spec stays backend-portable.

The remote prompt preserves original node IDs, which is what makes node-level
progress mapping (Part 3) trivial. `PartitionInput` / `PartitionOutput` are
ordinary registered nodes on the remote side (shipped with core): the input
bridge loads a staged bundle from a path confined to a configured artifact
root, validates the declared type, and outputs the restored value; the output
bridge validates the type, writes a bundle, and reports
`{boundary_key, path, sha256, size}` in its UI result. Both refuse to resolve
paths outside the artifact root.

#### Executor backend interface

```python
class PartitionExecutorBackend(Protocol):
    name: str

    async def execute(
        self,
        job: dict,                       # comfy.partition.job.v1
        input_bundles: dict[str, Path],  # boundary key -> bundle file
        on_event: Callable[[dict], None],# relay events, Part 3
        cancel: CancelToken,
    ) -> dict[str, Path]:                # boundary key -> output bundle file
        ...
```

Backends register through the extension API (same mechanism custom nodes use).
Everything providers differ on — provisioning, images, auth, warm pools,
pricing, retries across spot reclaims — lives inside a backend, never in the
protocol. The obligations every backend shares: never require the remote
ComfyUI to be publicly exposed (workers pull work over their own authenticated
outbound channel), deliver events in order with sequence numbers, honor
cancellation, and perform validation-before-provisioning (a job spec that
fails validation must never cost the user money).

Three backends anchor the design:

**`loopback` (in core, for testing and LAN offload).** Executes the remote
prompt on any reachable ComfyUI URL (`http://host:8188`) using only the
standard `/prompt`, `/ws`, `/history`, `/view` APIs. It needs zero new server
endpoints, makes the whole feature testable with two local processes, and
doubles as "offload to the big desktop upstairs" — a complete feature for many
users on day one. It never emits provisioning-lifecycle events.

**`runpod` (default cloud backend; reference implementation of the full
lifecycle).** The reference for what a provisioning backend looks like:
select or reuse a warm pod matching `backend_options` (`gpu_type`,
`min_gpu_ram_gb`), boot an immutable runner image containing headless ComfyUI
plus the worker agent, have the worker pull the job over its authenticated
outbound channel, download input bundles, execute against its colocated
ComfyUI while relaying the websocket stream (Part 3), upload output bundles,
and either tear down or keep the pod warm per `keep_warm`. It emits the
optional lifecycle events (`provisioning_started`, `runner_starting`,
`provisioning_failed` with `retry_seconds`) so the local canvas can show
"renting RTX 6000 Ada…" honestly instead of a dead progress bar. Runner
profiles may pin model weights declaratively (repo + revision + destination);
the worker stages them at its first job, with `weights_staging` progress
relayed into the graph, so the runner image itself stays model-agnostic —
one image serves every workflow. RunPod is the
default only in the sense that it is the first-supported, fully-worked cloud
path — nothing in core imports it.

**`vast` (alternative backend, and the worked example of adding a provider).**
Adding Vast.ai — or any provider — is implementing the four-method surface
above, and nothing else:

1. *Provision*: translate `backend_options` into a Vast.ai offer query (GPU
   name filter, `gpu_ram >= min_gpu_ram_gb`, price sort), create the instance
   from the same immutable runner image, and emit `provisioning_started` /
   `runner_starting` as the instance comes up; on a lost bid or capacity
   failure, emit `provisioning_failed` with `retry_seconds` and retry — the
   attempt identity (Required behavior, above) guarantees the partition itself
   is never double-executed.
2. *Transfer*: the worker downloads input bundles and later uploads output
   bundles over its authenticated outbound channel; bundles are provider-blind
   ZIPs addressed by SHA-256, so this step is identical to RunPod's.
3. *Relay*: the worker-side executor is shared code — connect to the colocated
   ComfyUI websocket, normalize events, forward with sequence numbers. A
   provider adds no event types; the Part 3 schema is closed.
4. *Terminate or keep warm*: map `keep_warm` onto Vast.ai instance
   stop/destroy semantics and report the environment fingerprint (image digest
   + node/model manifest) for gateway cache identity.

That the Vast.ai backend differs from the RunPod one only in step 1 and step 4
is the design claim being made: the provider surface is provisioning and
teardown, full stop. The existing implementation proves this claim in the
strongest available form — its Vast.ai support is not code at all, but a
declarative JSON spec interpreted by a generic REST-connector engine, with
differential tests pinning it to the behavior of the hand-written connector it
replaced. A provider whose API is plain REST can be added *as data*. **Comfy Cloud can implement this same interface** — its
"provision" step is scheduling onto its own fleet — which gives Comfy Cloud a
hybrid local/cloud story with no special-casing in core, on equal footing with
every other backend.

#### Data residency: on-prem-only assets

Studios adopt hybrid execution under a hard constraint this protocol must
respect rather than work around: some assets — licensed models, NDA'd
character meshes, unannounced-project inputs — are not permitted to leave the
building, no matter how cheap the rented GPU is. Whole-graph tools force an
all-or-nothing answer. Partitioning can do better: let the *graph* decide what
is allowed to leave.

Two small, composable pieces:

1. **Backends declare a residency class**: `"on-prem"` (execution on
   infrastructure the operator controls — the loopback backend, a LAN machine,
   a studio fleet worker) or `"cloud"` (rented third-party hardware). The
   class is a property of the backend registration, visible in the
   configuration UI.
2. **Assets carry a residency tag.** An asset marked `on-prem` taints every
   value derived from it: the taint enters at the node whose widget references
   the asset (a checkpoint name, a LoRA, a loaded file) and propagates
   downstream along graph links. A partition is *cloud-eligible* only if no
   tainted asset is referenced inside it and no tainted value crosses into it.
   Otherwise its eligible backends are restricted to the `on-prem` class —
   offload to the machine upstairs or the studio fleet stays allowed; a rented
   pod does not.

Enforcement is layered, like boundary validation: the queue-time compiler
computes taint from the flattened prompt (asset references are widget values,
so this is static analysis, not runtime tracking) and fails a cloud-backed
partition *before* anything is uploaded or provisioned, naming the tainted
asset and the node that introduced it:

> `Partition uses "studioX_hero_character.safetensors", which is tagged
> on-prem only. Choose an on-prem backend for this partition, or remove the
> asset.`

Backends of class `cloud` additionally MUST refuse a job spec whose
`residency` field (compiled from the taint analysis into
`comfy.partition.job.v1`) is `"on-prem"` — the client-side check is UX, the
backend-side check is the guarantee.

How assets *acquire* the tag is deliberately left to implementations in v1 (a
path-pattern policy file, per-model sidecar metadata, or a future core asset
registry — see unresolved question 9); the protocol standardizes only the tag
semantics, the taint propagation rule, and the two-sided enforcement. The tag
also composes with everything else in this RFC unchanged: a tainted partition
still gets full progress relay, caching, and bundles — it is a routing
constraint, not a feature fork.

#### Required behavior (normative)

- Boundary validation happens before any upload or provisioning.
- Cancelling the local prompt cancels the backend job and the remote prompt
  (loopback: `POST /interrupt`).
- Cache identity of a gateway execution includes: the remote prompt, all input
  bundle digests, the partition settings, and a backend-reported environment
  fingerprint (e.g. image digest + custom-node/model manifest). Backends that
  cannot fingerprint their environment must report so, disabling gateway
  caching rather than serving stale results.
- Retries must never execute a non-idempotent partition twice without an
  explicit attempt identity.
- Errors identify the failing internal remote node and are displayed on that
  node in the local canvas, not only as a gateway failure.

### Part 2 — Boundary-value bundles: `comfy.partition.bundle.v1`

#### Portability rules

Portable across a boundary:

- `IMAGE`, `MASK`, `LATENT`, `CONDITIONING`, `AUDIO`, and any custom value
  whose runtime representation consists only of tensors and JSON-compatible
  data;
- `STRING`, `INT`, `FLOAT`, `BOOLEAN`;
- byte buffers and declared file-backed artifacts (e.g. 3D files), copied into
  the bundle and restored to a fresh local file on the other side.

**Not portable:** `MODEL`, `CLIP`, `VAE`, `CONTROL_NET`, `SAMPLER`, `SIGMAS`,
`GUIDER`, `NOISE`, `HOOKS`, `MODEL_PATCH`, unresolved wildcard (`*`) sockets,
callables, and arbitrary Python objects. These are live objects whose identity
is a loaded runtime state, not a value; shipping them would mean shipping
pickles or gigabytes of weights per queue. The compiler rejects such crossings
at queue time with a directed remedy:

> `X cannot cross a partition boundary; move its loader or producer inside the
> partition.`

This restriction is a feature, not a limitation to be engineered away:
partition *boundaries* are deliberately more restrictive than partition
*contents*. Inside the partition, anything installed on the remote environment
may run, including loaders for the very types that cannot cross.

A custom type becomes portable only by registering an explicit serializer
(unresolved question 1); there is no fallback to pickle under any
circumstances.

#### Container format

A bundle is a ZIP (zip64 allowed) with exactly three kinds of members:

| Member | Content |
|---|---|
| `manifest.json` | `{"schema": "comfy.partition.bundle.v1", "root": <value tree>}` — canonical JSON (sorted keys, compact separators, UTF-8) |
| `tensors.safetensors` | all tensor leaves, contiguous, CPU, stored via safetensors (no pickle); omitted when there are no tensors |
| `blobs/<id>` | byte/file leaves addressed by generated identifiers |

The **value tree** is a recursive structure of typed nodes:

```
{"kind": "none"}
{"kind": "bool" | "int" | "float" | "string", "value": …}   // floats must be finite
{"kind": "bytes",  "blob": "blob-00000000"}
{"kind": "tensor", "tensor": "tensor-00000000"}
{"kind": "file_artifact", "artifact_type": "file_3d", "blob": "…",
 "format": "glb", "metadata": <value tree>}                  // format: alnum, ≤16 chars
{"kind": "list" | "tuple", "items": [<value tree>, …]}
{"kind": "dict", "items": {"key": <value tree>, …}}          // string keys only, sorted
```

This covers every portable Comfy value: an `IMAGE` is a tensor leaf; a `LATENT`
is a dict containing a tensor; `CONDITIONING` is a list of
(tensor, dict) tuples; a 3D file is a `file_artifact`.

Limits (writer-enforced, reader-verified): manifest ≤ 8 MiB, tree depth ≤ 64,
≤ 100,000 tree items. Sparse/non-strided tensors and non-finite floats are
rejected at encode time.

**Reader hardening (normative).** Readers MUST reject: unknown `schema`;
duplicate ZIP member names; absolute or `..`-containing member paths; any
member not declared by the set {manifest, tensors, referenced blobs};
manifests over the size limit or that are not valid JSON; references to
undeclared tensors/blobs; unknown `kind` or `artifact_type` values; bundles
exceeding a configured total-size limit. There is no code execution path in a
bundle: no pickle, no eval, no format autodetection.

**Identity.** The identity of a bundle is the SHA-256 digest of the complete
ZIP. Job submissions reference bundles by digest; storage layers may dedupe by
digest; the digest participates in gateway cache identity.

#### Relationship to RNP/1 media envelopes

RNP/1 defines typed media envelopes (image/mask/audio/video) for node
inputs/outputs, plus presigned uploads for large payloads. Bundles solve a
superset problem — arbitrary composite Comfy values crossing a graph boundary —
but the two should converge rather than fork: an RNP media envelope is
representable as a single-leaf bundle, and a future RNP revision could adopt
`comfy.partition.bundle.v1` as its large-composite-value envelope. This RFC
keeps the format free of any partition-specific fields precisely so it can be
reused there (unresolved question 5).

### Part 3 — Progress relay as a first-class protocol

#### Capture (remote side)

The executor connects to the remote ComfyUI's websocket (`/ws?clientId=…`)
*before* submitting the remote prompt, then relays the execution stream. Every
relayed event is assigned a monotonically increasing per-job `sequence` number
by the backend, enabling resume after a dropped connection
(e.g. `GET …/jobs/{id}/events?after={sequence}` on hosted backends; loopback
relays live and re-polls `/history` on gaps).

The relay's event vocabulary has two layers. **Native execution events** are
the remote ComfyUI's own websocket types, forwarded unchanged (with sequence
numbers added): `execution_submitted`, `execution_start`, `executing`,
`execution_cached`, `progress`, `progress_state`, `executed`, and the terminal
`execution_success` / `execution_error` / `execution_cancelled`. Forwarding
them verbatim means the relay never lags ComfyUI's event schema — a new native
event type flows through without a protocol revision. **Executor-added
lifecycle events** wrap them:

| `type` | Payload highlights |
|---|---|
| `provisioning_started` / `runner_starting` / `provisioning_failed` | backend-lifecycle (optional; loopback never emits them), `retry_seconds` on failure |
| `weights_staging` | pinned runner weights downloading before the first job: `repo_id`, `file`, `downloaded_files`, `total_files` (optional; only for backends with declarative weight staging) |
| `partition_staging` | input bundles staging to the runner |
| `preview` | `node_id`, `mime_type`, `data_base64` — websocket binary preview frames and preview/output images, normalized to JSON, **capped at 2 MiB per preview** |
| `partition_uploading` | output bundles uploading |

Lifecycle and progress events carry a computed `overall_progress` 0–100 for
the partition as a whole. The authoritative terminal state is the *job
status* reported by the backend (completed / failed / cancelled), not any
single event — a consumer that misses the tail of the stream still converges
by polling job status.

Because the remote prompt preserves original node IDs (Part 1), `node_id` in
these events is directly meaningful to the local frontend. Binary preview
frames from the remote websocket (types 1 and 4, including their JSON metadata
headers) are decoded by the executor and normalized into `preview` events, so
the relay channel itself is JSON-only.

#### Re-emission (local side)

The gateway node republishes each event to the local client over the existing
ComfyUI websocket as a **`partition_progress`** message:

```json
{
  "type": "partition_progress",
  "data": {
    "partition_id": "8c7f0f0e-…",
    "sequence": 412,
    "event": { "type": "executing", "prompt_id": "…", "node_id": "17", "data": { } }
  }
}
```

It also drives the standard node progress bar on itself from
`overall_progress`, so even a frontend that ignores `partition_progress`
degrades to a correct percentage on the partition.

Telemetry must never kill inference: a failed event emission is dropped; the
terminal job status remains authoritative.

#### Frontend contract (normative)

On `partition_progress`, the frontend maps `node_id` back to the visible node
(directly for group carriers; through the recorded flattening ID map for
subgraph carriers) and must:

- highlight the currently executing node; mark executed/cached nodes;
- render node-local progress and the overall partition percentage on the
  boundary (e.g. in the group/subgraph title);
- display live previews as they stream;
- on `execution_error`, surface the error *on the failing internal node*;
- restore normal styling on terminal events.

**Compliance rule:** an implementation that provides only a generic
spinner/blocked state until partition completion is not compliant with this
protocol. The entire point of Part 3 is that remote execution feels local.

## Drawbacks

- **Three new surfaces to maintain**: a frontend compiler, a bundle library,
  and relay plumbing, plus two bridge nodes and a backend interface. This is
  real complexity in core, though each piece is small and independently
  testable (the bundle library and compiler in this design are a few hundred
  lines each, with pure-function cores).
- **Environment drift is now a user-visible failure mode.** The remote ComfyUI
  must have the partition's nodes and models installed. The protocol makes the
  failure *legible* (validation and per-node remote errors) and cacheable
  (environment fingerprint), but it cannot make it disappear; environment
  manifests are backend territory.
- **Boundary restrictions require teaching.** "Why can't my MODEL cross?" is a
  guaranteed FAQ. The mitigations are the directed error message and the fact
  that the fix (drag the loader inside) is a five-second canvas operation.
- **Could partially be done in user space** — and has been (see Prior art),
  which is exactly the problem: without a core standard, every vendor ships an
  incompatible pickle-or-bespoke transport and a spinner. The frontend hooks
  (queue-time compile, selection toolbox, event mapping), the neutral bundle
  format, and the relay contract are the parts user space cannot standardize.
- **Bundles copy data by value.** Very large boundary values (long video
  latents) pay serialize/upload/download costs on every uncached queue.
  Digest-based dedupe removes repeat costs; streaming bundles are an
  unresolved question rather than a v1 requirement.
- **Interaction with future scheduler work**: if core later grows a native
  multi-worker scheduler (#8056's ultimate ambition), gateway nodes must not
  fight it. The mitigation is that this design is scheduler-agnostic — a future
  scheduler can treat a partition as a schedulable unit and reuse the same job
  spec, bundles, and relay events.

## Alternatives

- **Whole-graph remote execution only** (Comfy Cloud today,
  `ComfyUI-Distributed`): mature for its use case, but does not address the
  hybrid constraint at all — local files, local custom nodes, and local
  iteration on the cheap parts of the graph are forfeited. Distributed's model
  is parallel *replication* of a whole graph across manually-launched workers,
  not partitioning of one graph.
- **Manual split + value shipping** (`ComfyUI_NetDist`): proved in 2023–2024
  that boundary-value shipping between instances works, and also demonstrated
  the ceiling of the approach — dormant since 2024 with its README noting the
  lack of progress reporting/previews. This RFC is essentially "NetDist's
  insight, automated, made safe (no pickle/numpy ad-hoc formats), and given the
  feedback channel it was missing."
- **RNP-only**: model every remote capability as server-published nodes. This
  is the right answer when the *server* owns the computation (proprietary
  models, curated APIs) — but it cannot express "run *my* nodes, *my* subgraph,
  as I drew it, over there." The two compose: an RNP server could *itself* be
  a partition backend, and partition execution could become an RNP/2 method
  (`execute_graph`) once proven (unresolved question 5).
- **Opaque proxy-node collapse** (partition becomes a single black-box node at
  mark time): simpler to compile, catastrophic UX — it destroys editability and
  makes per-node progress meaningless. Rejected as a hard design rule.
- **Pickle/torch.save transport**: rejected unconditionally. Remote execution
  workflows are exactly the environment where deserialization-time code
  execution is unacceptable; hence safetensors + JSON manifest + hardened ZIP
  reading with no autodetection.
- **Do nothing**: vendors continue to ship provider-locked cloud nodes with
  incompatible transports, #8056 remains unanswered, and hybrid execution
  remains a per-vendor moat instead of a platform capability.

## Adoption strategy

Purely additive; no breaking change.

- **Workflows**: partition metadata is inert extra data. Old frontends ignore
  it; new frontends with no backend configured execute the marked nodes
  locally. Nothing about existing workflows changes.
- **Phasing**:
  1. Bundle library + `PartitionInput`/`PartitionOutput` bridge nodes +
     loopback backend (server side; independently useful and testable).
  2. Frontend marking UI + queue-time compiler + gateway/extract nodes.
  3. `partition_progress` relay + frontend node-identity mapping.
  4. The `runpod` default cloud backend ships as a companion package (not in
     core), followed by the `vast` alternative backend built per the worked
     example above.
  Each phase is shippable alone; phase 1+2 without 3 already works (with the
  degraded progress bar), though 3 is required for protocol compliance.
- **Ecosystem**: custom-node authors are unaffected unless they want their
  custom types portable, in which case they register a serializer. Cloud
  vendors (Comfy Cloud included) implement one backend class instead of
  forking the UX, exactly as the `vast` walk-through demonstrates.
  `comfy-remote-nodes` can adopt the relay event schema for its missing
  streaming-execute, and the bundle format for composite values.
- **A working end-to-end implementation** of all three parts is public and
  installable today: the
  [`cloud-offload` node pack](https://registry.comfy.org/publishers/jethac/nodes/cloud-offload)
  (marking UI, queue-time compiler, gateway/bridge nodes, relay consumption;
  [source](https://github.com/jethac/ComfyUI-Cloud-Offload)) paired with the
  [`cloud-offload` coordinator](https://github.com/jethac/cloud-offload)
  (bundle library, job queue, RunPod backend, declarative-spec Vast.ai
  backend, worker/relay implementation). Both Apache-2.0, offered as the
  starting point for a reference implementation. The full loop has been
  exercised on real rented hardware end to end — provisioning lifecycle,
  24-event relay, byte-verified output bundles, confirmed teardown — for
  under $0.10 per run, and a designed-but-unbuilt
  [fleet backend](https://github.com/jethac/cloud-offload/blob/main/docs/fleet-provider.md)
  (studio LAN machines as an on-prem backend class) shows where the
  residency model above lands next.

## Prior art

- **`Comfy-Org/comfy-remote-nodes` (RNP/1, 2026)** — first-party client where
  remote servers publish executable nodes: manifest/capability handshake,
  dynamic V3 class generation, typed media envelopes, presigned uploads, async
  execute/poll/cancel, task-loss-safe resubmission. Explicitly lists
  *"streaming execute (server-sent events for incremental previews)"* as not
  yet done — the exact gap Part 3 specifies. Direction is complementary
  (server-defined nodes vs. user-defined subgraphs), and this RFC deliberately
  reuses its stance on provider-agnosticism.
- **`comfyanonymous/ComfyUI` issue #8056** (open since 2025-05-11, zero
  comments) — requests a worker control-plane interface, explicitly *not*
  asking Comfy to build workers, just the standard. This RFC supplies the
  data-plane and feedback contracts such a control plane needs, and its
  executor-backend seam is where a worker-registration control plane would
  plug in.
- **`city96/ComfyUI_NetDist`** — the earliest proof that shipping boundary
  values between ComfyUI instances works (`SaveLatentNumpy` and friends);
  manual, pickle/numpy-era transport, no progress relay; dormant since 2024.
- **`robertvoy/ComfyUI-Distributed`** — live and popular; parallel whole-graph
  replication across manually launched workers (e.g. RunPod pods). Validates
  demand for multi-machine ComfyUI; does not partition a single graph.
- **BizyAir (SiliconFlow) and core API Nodes** — precedent that
  cloud-executing nodes inside a local graph are accepted, mainstream UX; both
  are provider-locked and cover only pre-wrapped node sets.
- **RFC 0005 (Subgraph)** — purely organizational (no execution placement),
  but establishes exactly the visible, editable boundary object this RFC
  attaches placement metadata to.
- **Comfy Cloud** — all-cloud execution today, with no public hybrid/partial
  offload; under this RFC it becomes one executor backend.
- **Outside ComfyUI**: distributed dataflow systems (Ray, Dask) and ML
  serving graphs solve placement with the same two primitives this RFC
  standardizes — explicit serialization boundaries and streamed task events —
  supporting the claim that these, not provisioning, are the stable core
  abstractions.

## Unresolved questions

1. **Custom-type serializer registry.** What is the registration API for
   making a custom type portable (entry point on the type? extension hook?),
   and how do the two sides negotiate serializer versions?
2. **COMBO and wildcard sockets.** Concrete COMBO values are strings and
   portable, but remote validation may see different option lists (different
   installed models). Should the job spec carry the local option list for
   remote validation, or defer entirely to remote validation errors?
3. **Remote-side caching granularity.** Gateway-level caching is specified;
   should backends additionally be encouraged to preserve the remote ComfyUI's
   per-node cache across jobs of the same partition (keep-warm), and does that
   belong in the protocol or in backend documentation?
4. **Streaming bundles.** For very large latents (video), is a chunked/
   streaming variant of the bundle format needed in v1, or is digest-dedupe
   sufficient until proven otherwise?
5. **Convergence with RNP.** Should `comfy.partition.bundle.v1` become RNP's
   composite-value envelope, and should partition execution eventually be an
   RNP/2 server method (`execute_graph`), making any RNP server a potential
   partition backend? This RFC is written to permit both without committing
   core to either.
6. **Placement of the compiler.** Queue-time compilation in the frontend
   matches how subgraph flattening works today; should it eventually move
   server-side (so API-only clients get partitions too), and if so, does the
   marking metadata become part of the API-format prompt?
7. **Idempotency and seeds.** The gateway is marked non-idempotent; should the
   protocol define an explicit attempt-identity field so backends can retry
   provisioning failures without re-running a partition that already started
   executing?
8. **Event durability window.** How long must hosted backends retain the
   sequenced event log for resume, and is `after={sequence}` polling the right
   resume primitive versus a resumable stream?
9. **Asset residency tagging mechanism.** Where does the on-prem tag live —
   a user-maintained path-pattern policy, sidecar metadata next to the model
   file, or a core asset registry if one emerges? And should taint propagation
   have an explicit laundering escape (an "I know what I'm doing" node that
   clears the tag, with an audit event), or is that hole worse than the
   friction it removes?

---

# Positioning notes (not part of RFC)

*Working notes for the submission — delete before opening the PR.*

**RNP/1 alignment tactics.** Lead with "complementary, not competing" in the PR
description and repeat it in the first comment; the fastest way to die is to be
read as a rival remote-execution protocol from outside the org. Concretely:
(a) frame Part 3 as a ready-made design for RNP's explicitly-missing streaming
execute and offer to spec it against RNP's envelope conventions; (b) frame the
bundle format as a candidate RNP composite-value envelope (unresolved question
5 exists to give maintainers that door); (c) never propose new server endpoints
in v1 — the loopback backend using only `/prompt`, `/ws`, `/history`, `/view`
makes the whole RFC implementable with zero server API changes, which
drastically lowers the review bar. If Comfy-Org signals they'd rather absorb
partitioning into RNP/2, concede the transport naming instantly and keep the
three behavioral contracts (marking, portability rules + no-pickle bundles,
relay compliance) — those are the actual value.

**Who to engage.**
- The author of #8056 (worker control plane, open 14 months, zero comments) —
  invite them to the RFC thread; this RFC gives their request its missing
  data plane and their comment history gives the RFC ecosystem-demand
  evidence.
- `comfy-remote-nodes` maintainers/reviewers (visible in that repo's commit
  and PR history) — they own the adjacent protocol and are the likely assigned
  reviewers; share a pre-draft privately first if possible.
- RFC 0005's author(s) on the frontend team — Part 1 rides entirely on their
  subgraph machinery, and "partition marking is a subgraph property" is a
  flattering, low-cost extension of their design.
- city96 (NetDist) and robertvoy (Distributed) — a supportive "this is the
  standard I lacked" comment from either is strong social proof; NetDist's
  README already concedes the progress/preview gap this fills.
- SiliconFlow/BizyAir is precedent to cite, not a party to recruit.

**What to demo.** One video, under two minutes, no cuts: a real workflow on a
12 GB GPU; select the video-gen section; two clicks to mark; queue; show the
MODEL-crossing error and fix it by dragging the loader inside (the error UX is
a feature — demo it deliberately); then the money shot — nodes inside the box
lighting up one by one, live sampler progress and latent previews streaming
into the local canvas, title ticking percentages; finish, downstream nodes run
locally, image saved locally. Then 15 seconds: same workflow, `enabled: false`,
runs fully locally — proving the additive/no-lock-in claim. Run the primary
demo on the default RunPod backend so the provisioning lifecycle ("renting
GPU…", `runner_starting`) is shown honestly end-to-end, then a 20-second
repeat on the loopback backend (plain second ComfyUI on LAN) to prove the
interface is vendor-neutral and needs zero new server endpoints. Keep two
demos in reserve for the thread: the same partition on the Vast.ai backend
(the "adding a provider is just provisioning + teardown" claim, live), and two
independent partitions executing concurrently.
