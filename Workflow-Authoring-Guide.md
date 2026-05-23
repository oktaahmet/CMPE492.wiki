## Model

A workflow is a directed acyclic graph (DAG) of jobs. In normal terms: each
node is one job, and `depends_on` says which jobs must finish before another
job can start.

- A JSON file describes the workflow, its nodes, dependencies, artifacts, and
  validation rules.
- Each node points to one small C++ source file.
- Browser nodes are compiled to WebAssembly and executed in a browser Worker.
- Server nodes are compiled to native binaries and executed by the scheduler.
- The runtime handles dependency transport, large output chunking, replica
  assignment, result validation, persistence, and payments.

Node authors should remember to:

- Read this node's own settings from `args[0]`.
- Read previous nodes' finalized results from `inputs`.
- Write one JSON value as this node's output.

## Minimal Workflow

```json
{
  "id": "wf-mini-text-consensus",
  "nodes": [
    {
      "id": "emit-text",
      "program": "emit_text.cpp",
      "args": [{ "repeat": 8 }],
      "replication_factor": 2,
      "acceptance_policy": "consensus",
      "result_schema": { "output": { "type": "string", "required": true } },
      "reward_usdc": "0.05"
    },
    {
      "id": "summarize-text",
      "depends_on": ["emit-text"],
      "program": "summarize_text.cpp",
      "args": [{ "passes": 2 }],
      "replication_factor": 2,
      "acceptance_policy": "consensus",
      "result_schema": { "output": { "type": "string", "required": true } },
      "reward_usdc": "0.08"
    }
  ]
}
```

This JSON defines two nodes:

- `emit-text` runs `emit_text.cpp`. It has no dependencies, so it runs first.
- `summarize-text` runs `summarize_text.cpp`. Its `depends_on` points to
  `emit-text`, so it runs only after `emit-text` has finalized.

The first C++ file, `emit_text.cpp`, reads its own `args[0].repeat` value and
returns a string:

```cpp
#include <cstdio>
#include "../common/workflow.hpp"

WORKFLOW_NODE(input, output) {
    const int repeat = input.int_("repeat", 8);

    char buf[4096];
    int pos = 0;
    for (int i = 0; i < repeat && pos + 32 < (int)sizeof(buf); ++i) {
        pos += std::snprintf(buf + pos, sizeof(buf) - pos, "item_%d ", i);
    }
    output.text(std::string_view(buf, (size_t)pos));
}
```

The second C++ file, `summarize_text.cpp`, reads its own `args[0].passes` value
and reads the finalized output of the `emit-text` node:

```cpp
#include <cstdio>
#include "../common/workflow.hpp"

WORKFLOW_NODE(input, output) {
    const int passes = input.int_("passes", 2);
    const auto upstream = input.node("emit-text").string("output");

    char buf[256];
    const int n = std::snprintf(
        buf, sizeof(buf), "passes_%d upstream_bytes_%d",
        passes, (int)upstream.size());
    output.text(std::string_view(buf, (size_t)n));
}
```

`output.text(...)` writes a JSON string, including quotes and escaping. Do not
add quotes yourself.

## Workflow JSON

Top-level fields:

| Field | Required | Notes |
| --- | --- | --- |
| `id` | yes | Use URL/path-safe ids: letters, numbers, `_`, `-`. |
| `artifacts` | no | Workflow input files, usually under `data/`. |
| `nodes` | yes | DAG nodes. Must be non-empty. |

Node fields:

| Field | Required | Notes |
| --- | --- | --- |
| `id` | yes | Unique inside the workflow. Keep it URL/path-safe. |
| `program` | yes for new workflows | `.cpp` filename, for example `score.cpp`. The server derives the runtime artifact URL from this. |
| `wasm_url` | no when `program` is set | Compatibility field. Leave it out for new workflows unless you are maintaining an older spec. |
| `execution_target` | no | `browser_worker` by default, or `server`. |
| `args` | no | Node config array. The SDK shorthand accessors read the first item, `args[0]`. |
| `depends_on` | no | Parent node ids. Duplicates are removed and ids are sorted during normalization. |
| `priority` | no | Used only with `priority_aware` topology mode. |
| `shard_count` | no | Expands one template node into numbered sibling nodes. |
| `uses_artifacts` | no | Input artifact ids this node receives. |
| `output_artifacts` | no | Server-node output files. Browser output artifacts are not supported. |
| `replication_factor` | no | Defaults to `1`. Server nodes must be `0`/omitted or `1`. |
| `acceptance_policy` | no | Defaults to `consensus`; also supports `collect_all`. |
| `result_schema` | recommended | Server-side validation of submitted result payload fields. |
| `reward_usdc` | yes | USDC string paid to each accepted worker. |
| `traits` | no | Lowercased UI/capability metadata. |

Supported `result_schema` field types are `string`, `number`, `boolean`/`bool`,
`object`, `array`, and `null`.

## Runtime Input Shape

Every `WORKFLOW_NODE` receives one JSON input context:

```json
{
  "args": [
    { "node_config": "..." }
  ],
  "inputs": {
    "upstream-node-id": {
      "output": "..."
    }
  },
  "artifacts": {
    "artifact-id": {
      "id": "artifact-id",
      "path": "...",
      "url": "/api/workflow/artifact?...",
      "size": 123,
      "sha256": "..."
    }
  },
  "output_artifacts": {
    "artifact-id": {
      "id": "artifact-id",
      "path": "...",
      "url": "/api/workflow/artifact?..."
    }
  }
}
```

Rules:

- `args` are exactly the node's authored arguments.
- The scheduler does not inject dependency outputs into `args`.
- Upstream outputs live under `inputs`.
- "Finalized" means the scheduler has accepted the node result according to its
  `acceptance_policy`.
- Browser workers fetch finalized dependency outputs from the server before
  running WASM.
- Large dependency `output` values are automatically reassembled from chunks by
  the browser dependency loader.
- Server nodes receive the same logical context, built from persisted finalized
  outputs and local artifact paths.

## C++ SDK

Include the shared SDK from each node:

```cpp
#include "../common/workflow.hpp"
```

Wrap the node body with this macro:

```cpp
WORKFLOW_NODE(input, output) {
    // body
}
```

Default input and output buffers are 4 KiB each. For larger contexts or output:

```cpp
WORKFLOW_NODE_WITH_CAPS(input, output, 64 * 1024, 16 * 1024) {
    // body
}
```

If input exceeds the input cap, the worker fails before calling your node. If
your output exceeds the output cap, the SDK returns a runtime error code.

### Input API

The `input` object reads from `args[0]`, dependencies, and artifacts.

| Call | Meaning |
| --- | --- |
| `input.int_(key, fallback)` | Integer from `args[0]`. |
| `input.number(key, fallback)` | `long long` integer from `args[0]`. |
| `input.string(key)` | String from `args[0]`. |
| `input.char_(key)` | Single-character string from `args[0]`. |
| `input.node(node_id)` | Upstream output object; fails the node if missing. |
| `input.optional_node(node_id)` | Upstream output object without failure on missing node. |
| `input.artifact(id)` | Input artifact descriptor. |
| `input.output_artifact(id)` | Server output artifact descriptor. |

Important SDK behavior: these readers are for required fields. For example,
`input.int_("repeat", 8)` returns `8` when `repeat` is missing, but it also marks
the node as failed because the field was not present. The fallback is useful for
keeping local variables initialized; it is not optional-field semantics. Empty
strings are also treated like missing strings by the lightweight parser.

### Object API

`workflow::Object` wraps a JSON object, usually an upstream output or artifact
descriptor.

| Call | Meaning |
| --- | --- |
| `obj.int_(key, fallback)` | Integer field. |
| `obj.number(key, fallback)` | `long long` integer field. |
| `obj.numbers(key)` | Every matching integer field found recursively by name inside the object text. Useful for `collect_all` reducers. |
| `obj.string(key)` | String field as `std::string_view`. |
| `obj.strings(key)` | Every matching string field found by name. |
| `obj.number_array(key)` | Positive integer values from a JSON array field. |
| `obj.object(key)` | Nested object field. |
| `obj.char_(key)` | Single-character string field. |
| `obj.fetch_text(buf, cap, ms)` | Browser-only fetch of `obj.string("url")`. |
| `obj.fetch_bytes(buf, cap, ms)` | Browser-only binary fetch of `obj.string("url")`. |

Do not forget!!!

- Numeric readers parse integers, not decimals.
- `string(...)` returns a view into the runtime buffer and does not unescape JSON
  escape sequences.
- Escaped strings stop at the first quote or backslash in the low-level parser.
- `number_array(...)` is for simple positive integer arrays.
- For complex JSON, keep the payload shape simple, or parse manually in the node
  with code local to that workflow.

### Output API

Your node writes one JSON value. The browser/server runner wraps that value as
`{"output": <value>}` before submission or persistence.

| Call | Output value |
| --- | --- |
| `output.text(value)` | JSON string. |
| `output.number(value)` | JSON number from `long long`. |
| `output.null()` | JSON `null`. |
| `output.array(vec)` | JSON array of numbers. |
| `output.object()` | Object builder with `.field(...)` and `.done()`. |
| `output.raw_json(value)` | Verbatim JSON fragment. Use sparingly. |
| `output.fail(code)` | Abort the node. Use codes `30+` for node-specific failures. |

Object writer fields support `bool`, `int`, `long long`, and `const char*`.
For nested objects, arrays, or prebuilt fragments, use `raw_json(...)` carefully
and keep `result_schema` aligned with the produced value.

Runtime error codes `1-29` are reserved by `workflow::errors`.

## Result Format And Validation

A node does not manually submit the final result payload. It writes one JSON
value to its output buffer:

```cpp
output.text("ok");
```

The worker/server wraps it as:

```json
{ "output": "ok" }
```

Match `result_schema.output.type` to the value you write:

| Schema type | SDK call |
| --- | --- |
| `string` | `output.text(...)` |
| `number` | `output.number(...)` |
| `object` | `output.object()...done()` or valid `raw_json(...)` |
| `array` | `output.array(...)` |
| `null` | `output.null()` |

The engine canonicalizes `result_payload` server-side before consensus. The
worker-provided `result_sig` is treated as a claim; consensus uses the server's
canonical digest of the payload.

## Browser HTTP GET

Browser nodes can call HTTP `GET` through the `fetchx_*` WASM host imports.
Use the SDK helper first:

```cpp
WORKFLOW_NODE_WITH_CAPS(input, output, 1024, 1024) {
    char body[4096];
    const auto res = workflow::fetch_text(
        "https://en.wikipedia.org/w/api.php?action=query&format=json&origin=*&titles=WebAssembly",
        body,
        (int)sizeof(body),
        3000);

    auto json = output.object();
    json.field("ok", res.ok);
    json.field("http_status", res.http_status);
    json.field("bytes", res.bytes);
    json.done();
}
```

For field access on small JSON responses:

```cpp
auto json = workflow::fetch_json("https://example.com/data.json", 3000);
if (!json.ok()) { output.fail(31); return; }

const int code = json.int_("code", 0);
const auto msg = json.string("message");
```

`workflow::fetch_json(...)` uses a fixed 64 KiB buffer. For larger responses,
fetch into your own buffer with `workflow::fetch_text(...)`.

Low-level form:

```cpp
char buf[8192];
auto res = runtime_browser::get("https://example.com/data.json", buf, sizeof(buf), 3000);
if (!res.ok) { output.fail(30); return; }
```

`FetchResult`:

```cpp
struct FetchResult {
    bool ok;
    int bytes;
    int http_status;
    int error_code;
    const char* data;
};
```

Fetch limits:

- `GET` only.
- `http` and `https` only.
- Timeout is capped at 10,000 ms.
- Response body must fit in your provided buffer and is capped at 16 MiB.
- Normal browser CORS rules apply.
- Server nodes cannot use `runtime_browser`/`workflow::fetch_text`; use a
  server-side HTTP client outside this SDK if you add that capability.

Fetch error codes:

| Code | Meaning |
| --- | --- |
| `FETCH_OK = 0` | Success. |
| `FETCH_INVALID_ARGS = 1` | Bad pointer or length. |
| `FETCH_INVALID_MEMORY = 2` | Host could not read/write WASM memory. |
| `FETCH_INVALID_URL = 3` | URL could not be parsed. |
| `FETCH_BAD_PROTOCOL = 4` | URL is not `http`/`https`. |
| `FETCH_REQUEST_FAILED = 5` | Network, DNS, CORS, or request failure. |
| `FETCH_TIMEOUT = 6` | Timeout. |
| `FETCH_HTTP_STATUS = 7` | Non-2xx HTTP status. |
| `FETCH_RESPONSE_TOO_LARGE = 8` | Body exceeded buffer or host cap. |

Good browser targets are same-origin endpoints, browser-friendly public APIs,
and APIs that explicitly allow CORS. Do not assume arbitrary websites can be
fetched from a browser worker.

## Input Artifacts

Use workflow artifacts for input files such as CSV, text, or binary data. New
workflow input artifacts usually live under `data/`.

Layout:

```text
example/
  example.json
  process_numbers.cpp
  data/
    numbers.txt
```

Workflow JSON:

```json
{
  "id": "wf-file-input-demo",
  "artifacts": [
    { "id": "numbers", "file": "numbers.txt" }
  ],
  "nodes": [
    {
      "id": "process-numbers",
      "program": "process_numbers.cpp",
      "uses_artifacts": ["numbers"],
      "args": [{}],
      "result_schema": { "output": { "type": "object", "required": true } },
      "reward_usdc": "0.05"
    }
  ]
}
```

Inside a browser-worker node, the artifact descriptor contains a URL. Fetch it
through the SDK:

```cpp
char buf[64 * 1024];
auto res = input.artifact("numbers").fetch_text(buf, sizeof(buf), 4000);
if (!res.ok) { output.fail(40); return; }
```

Inside a server node, the artifact descriptor contains a local filesystem path.
Open that path directly:

```cpp
const auto numbers = input.artifact("numbers");
const auto path = numbers.string("path");
std::string p(path);
std::FILE* f = std::fopen(p.c_str(), "rb");
```

Input artifact `file` must be a plain filename. The scheduler normalizes it to
`data/<file>`. `path` is also supported for relative paths that stay inside the
workflow folder.

Uploaded workflow input files are accepted through `workflow_input_files` and
are limited to 10 MiB each.

## Server Output Artifacts

Only server nodes can write output artifacts. The file body stays on disk under
`workflow-data/artifacts/...`; PostgreSQL stores metadata and the small JSON
node output.

```json
{
  "id": "wf-build-report",
  "nodes": [
    {
      "id": "build-report",
      "execution_target": "server",
      "program": "build_report.cpp",
      "output_artifacts": [
        { "id": "report", "file": "report.txt" }
      ],
      "args": [{}],
      "result_schema": { "output": { "type": "object", "required": true } },
      "reward_usdc": "0.00"
    }
  ]
}
```

Inside `build_report.cpp`, ask for the reserved output artifact path, write the
file, then return a small JSON summary:

```cpp
const auto report = input.output_artifact("report");
const auto path = report.string("path");
std::string p(path);
std::FILE* f = std::fopen(p.c_str(), "wb");
if (!f) { output.fail(40); return; }
std::fputs("hello\n", f);
std::fclose(f);

auto json = output.object();
json.field("written", true);
json.done();
```

After successful execution, the persisted payload includes artifact metadata:

```json
{
  "output": { "written": true },
  "artifacts": {
    "report": {
      "id": "report",
      "path": "report.txt",
      "url": "/api/workflow/artifact?...",
      "size": 123,
      "sha256": "..."
    }
  }
}
```

The server verifies each declared output file exists after the node exits.

## Sharding

`shard_count` is for "run this same node N times but give different index" cases, kind of shortcut. The authored node is a
template; at load time the scheduler expands it into numbered sibling nodes:

```json
{
  "id": "prime-gap-shard",
  "program": "prime_gap_shard.cpp",
  "shard_count": 30,
  "args": [{ "range_size": 1000000000 }],
  "result_schema": { "output": { "type": "object", "required": true } },
  "reward_usdc": "0.03"
}
```

Expansion rules:

- `shard_count > 0` creates `<id>-0`, `<id>-1`, ..., `<id>-(N-1)`.
- `shard_count` must be at most `10000`.
- If `args` is empty, the runtime creates `args[0]`.
- If `args` is present, `args[0]` must be an object.
- The scheduler injects `args[0].shard_index`.
- Any downstream `depends_on` entry that names the template id is rewritten to
  depend on all expanded child ids.

Inside `prime_gap_shard.cpp`, each expanded node reads the injected
`shard_index` and computes only its own slice:

```cpp
WORKFLOW_NODE(input, output) {
    const int shard_index = input.int_("shard_index", 0);
    const long long range_size = input.number("range_size", 1000);
    const long long start = (long long)shard_index * range_size;
    // compute over this shard
}
```

Reducers usually run on the server. If the template id was `prime-gap-shard`,
the expanded upstream ids are `prime-gap-shard-0`, `prime-gap-shard-1`, and so
on; the reducer can loop over those ids with `input.optional_node(...)`.

## Replication And Acceptance

`replication_factor` controls how many workers run a browser job. If omitted or
`0`, it behaves as `1`.

| Policy | Use for | Behavior |
| --- | --- | --- |
| `consensus` | Deterministic compute | Finalizes when a majority of replicas submit the same canonical payload. |
| `collect_all` | Sampling or stochastic compute | Finalizes after all required replicas submit; downstream receives all samples. |

Consensus quorum is `(replication_factor / 2) + 1`.

For `collect_all`, downstream nodes do not receive one winning replica result.
They receive a wrapper containing every submitted sample:

```json
{
  "output": {
    "sample_count": 3,
    "samples": [
      { "output": { "score": 10 } },
      { "output": { "score": 12 } },
      { "output": { "score": 11 } }
    ]
  }
}
```

In a reducer, `input.node("sample-node").object("output")` gives access to that
wrapper. The SDK helpers `numbers(...)` and `strings(...)` scan for matching
field names inside the object text, which is why they are convenient for simple
sample aggregation.

Do not use random output with `consensus`; replicas will disagree and the job
will keep retrying. Use randomness in `collect_all` jobs, then reduce samples
downstream.

Server nodes are trusted scheduler-side executions and must use replication
factor `1` or omit it.

## Random Helpers

```cpp
const uint32_t r = workflow::random_u32();
const uint64_t seed = workflow::random_seed();
const long long k = workflow::random_between(1, 100);
```

Browser random uses the WASI `random_get` host import. Server random uses
`std::random_device`. `random_seed()` returns a non-zero 64-bit seed.

## Scheduling And Priority

Topology modes:

| Mode | Behavior |
| --- | --- |
| `plain` | Ready nodes are sorted by node id. This is the default. |
| `priority_aware` | Ready nodes are sorted by descending `priority`, ties by node id. |

Priority mode can be changed in the admin panel.

Priority values are metadata, and does not affect unless the active topology mode is
`priority_aware`.

## Program, Compile, And Upload Rules

For new workflow JSON, use `program`:

```json
{ "id": "score", "program": "score.cpp", "reward_usdc": "0.01" }
```

The server derives the `.wasm` URL from the workflow folder and source stem:

```text
score.cpp -> /<workflow-folder>/score.wasm?v=1
```

Program rules:

- Must be a `.cpp` filename, not a path.
- Filename stem may use letters, numbers, `_`, and `-`.
- Source stems must be unique within the workflow source search area.

Bundled workflows place `.cpp` files next to their JSON. Uploaded workflows
store source files under `workflows/uploaded/<workflow-id>/cpp/`.

Compilation:

- Browser nodes compile with `emcc` to `static/.../*.wasm`.
- Server nodes compile with `g++` plus `workflows/common/native_json_runner.cpp`
  to `native/...`.
- The server rebuilds when the output is missing or older than its direct source
  inputs.

Uploaded workflow limits:

- Workflow JSON read limit: 4 MiB.
- Each `.cpp` file write limit: 64 MiB.
- Each workflow input artifact file limit: 10 MiB.

## Examples In The Repository
Check the provided example workflows for further information, they show different different features.

| Workflow | Features |
| --- | --- |
| `scheduler/app/workflows/mini-text-consensus` | Two browser nodes, dependency passing, consensus. |
| `scheduler/app/workflows/wikipedia-api-fetch` | One-node browser HTTP GET. |
| `scheduler/app/workflows/binary-artifact-hash-search` | Binary input artifact, sharded browser search, server merge, output artifact. |
| `scheduler/app/workflows/metrics-review-pipeline` | Consensus, collect-all, server reducer. |
| `scheduler/app/workflows/queue-simulation-capability` | Priority, fetch, artifacts, large output, server artifact. |
| `scheduler/app/workflows/wikipedia-letter-prime-scan` | Multiple HTTP fetches, null output, artifact pipeline. |
| `scheduler/app/workflows/distributed-tsp` | Multi-stage DAG with artifacts, random search, reducers, verification. |
| `scheduler/app/workflows/monte-carlo-pi` | `collect_all` benchmark with server average. |
| `scheduler/app/workflows/staged-sha256-nonce-search` | Iterative collect-all rounds with server verification. |
| `scheduler/app/workflows/prime-range-analysis-dag` | Browser-only multi-level DAG. |
| `scheduler/app/workflows/hash-bruteforce-200-shards` | `shard_count: 200` plus consensus and server reducer. |
| `scheduler/app/workflows/prime-gap-30b` | `shard_count: 30` large-range prime gap search. |
| `scheduler/app/workflows/two-billion-prime-search` | `shard_count: 200` without reducer. |
| `scheduler/app/workflows/synthetic-load-500` | Load-test workflow with 500 shards. |
