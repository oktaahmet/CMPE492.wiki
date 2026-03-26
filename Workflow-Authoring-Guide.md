The goal of the authoring model is simple:

- You write a workflow JSON file that describes a DAG of jobs.
- You write one or more small C++ programs that act like local compute steps.
- The runtime handles dependency transport, large outputs, chunked fetch, and replica execution.

Each workflow is a JSON file with:

- `id`: workflow id
- `nodes`: ordered list of DAG nodes

Each node has:

- `id`: unique node id inside the workflow
- `wasm_url`: where the compiled `.wasm` will be served from
- `args`: the node's own input arguments
- `depends_on`: upstream node ids
- `result_schema`: expected shape of the result payload
- `reward_usdc`: reward paid when the node is accepted

Example:

```json
{
  "id": "wf-demo-001",
  "nodes": [
    {
      "id": "crawl-a",
      "wasm_url": "/demo/crawl_a.wasm?v=1",
      "args": [
        {
          "seed": 20260325,
          "target_bytes": 400000
        }
      ],
      "result_schema": {
        "output": { "type": "string", "required": true }
      },
      "reward_usdc": "0.10"
    },
    {
      "id": "score-a",
      "depends_on": ["crawl-a"],
      "wasm_url": "/demo/score_a.wasm?v=1",
      "args": [
        {
          "passes": 2,
          "window": 211
        }
      ],
      "result_schema": {
        "output": { "type": "string", "required": true }
      },
      "reward_usdc": "0.20"
    }
  ]
}
```

## Model

When your C++ node runs with `run_json`, it receives a JSON input context with this logical shape:

```json
{
  "args": [
    { "...": "..." }
  ],
  "inputs": {
    "upstream-node-id": {
      "output": "..."
    }
  }
}
```

Important rules:

- `args` are exactly the arguments written in the workflow JSON.
- The system does not inject dependency outputs into `args`.
- Upstream node outputs appear under `inputs`.
- Large dependency outputs are handled by the runtime automatically.

If an upstream node produced a very large string, your node still reads it the same way.

## Writing A C++ Node

There are two supported styles in this repo:

- `run(a, b, ...)`: simple positional integer arguments
- `run_json(input_len)`: structured JSON input with `args` and `inputs`

For new workflows, prefer `run_json`.

### Minimal `run_json` Skeleton

```cpp
#include <cstdint>
#include <cstdio>
#include <emscripten/emscripten.h>

#include "../common/runtime_json.hpp"

namespace {
constexpr int kInputCap = 4 * 1024 * 1024;
constexpr int kOutputCap = 4096;

unsigned char g_input[kInputCap];
char g_output[kOutputCap];
int g_output_len = 0;
}

extern "C" {
EMSCRIPTEN_KEEPALIVE int get_input_ptr() { return static_cast<int>(reinterpret_cast<uintptr_t>(g_input)); }
EMSCRIPTEN_KEEPALIVE int get_input_capacity() { return kInputCap; }
EMSCRIPTEN_KEEPALIVE int get_output_ptr() { return static_cast<int>(reinterpret_cast<uintptr_t>(g_output)); }
EMSCRIPTEN_KEEPALIVE int get_output_len() { return g_output_len; }

EMSCRIPTEN_KEEPALIVE int run_json(int input_len) {
    if (input_len < 0 || input_len > kInputCap) {
        return 1;
    }

    const char* in = reinterpret_cast<const char*>(g_input);

    long long values[2] = {2LL, 211LL};
    runtime_json::extract_ints(in, input_len, values, 2);
    const int passes = static_cast<int>(runtime_json::extract_named_int(in, input_len, "passes", values[0]));
    const int window = static_cast<int>(runtime_json::extract_named_int(in, input_len, "window", values[1]));

    const char* upstream = nullptr;
    const int upstream_len = runtime_json::extract_input_output_string(in, input_len, "crawl-a", &upstream);

    g_output_len = std::snprintf(
        g_output,
        kOutputCap,
        "\"passes=%d window=%d upstream_bytes=%d\"",
        passes,
        window,
        upstream_len);
    return 0;
}
}
```

## The Shared Helper Header

`workflows/common/runtime_json.hpp` is part of the platform SDK for workflow authors.

You include it like this:

```cpp
#include "../common/runtime_json.hpp"
```

Workflow authors should use this file, not edit it.

If the platform grows, new reusable helpers are added there so individual workflows stay short and readable.

### Available Helpers

`runtime_json::extract_ints(const char* data, int len, long long* out, int max_out)`

- Scans the input and extracts integer values in encounter order.
- Useful for simple defaults and backwards-compatible numeric parsing.

`runtime_json::extract_named_int(const char* data, int len, const char* key, long long fallback)`

- Looks for a named numeric field such as `"target_bytes": 400000`.
- Returns `fallback` if the key is not found.

`runtime_json::extract_first_output_string(const char* data, int len, const char** out_ptr)`

- Finds the first `"output":"..."` string in the input context.
- Useful for simple single-input reducers.

`runtime_json::extract_input_output_string(const char* data, int len, const char* input_key, const char** out_ptr)`

- Finds `inputs[input_key].output` when that output is a string.
- This is the preferred helper for dependency-aware `run_json` nodes.

`runtime_json::extract_tagged_int(const char* data, int len, const char* prefix, int fallback)`

- Extracts integer tags from compact summary strings such as `docs_19057` or `avg_risk_46`.
- Useful when reducer nodes consume small summary strings from upstream nodes.

## Result Format

Every node submits a JSON payload. In most examples in this repo that payload looks like:

```json
{
  "output": "some string"
}
```

Your node should write a valid JSON value into its output buffer:

- a JSON string
- a JSON number
- a JSON object
- a JSON array

The worker runtime parses that output and wraps it into the submitted payload.

## File Naming Convention

The admin compiler maps `.cpp` files to `.wasm` files by stem.

Examples:

- `crawl_sector_snapshot.cpp` -> `crawl_sector_snapshot.wasm`
- `score_sector_snapshot.cpp` -> `score_sector_snapshot.wasm`

Your workflow JSON should reference matching `.wasm` paths.

## Good Patterns

- Use one node per bounded unit of work.
- Split independent heavy work into parallel shard nodes.
- Let reducer nodes consume outputs from shard nodes.
- Keep `args` small and explicit.
- Return compact summaries from reducers when full raw data is no longer needed downstream.

## Anti-Patterns

- Encoding upstream dependency data manually into `args`
- Writing workflow logic that assumes small outputs only
- Adding workflow-specific parsing helpers to the shared helper header
- Making nodes depend on transport details such as chunk counts or fetch strategy

## Examples In This Repo

[`example-6/example-6.json`](https://github.com/oktaahmet/CMPE492/blob/main/scheduler/app/workflows/example-6/example-6.json)

- A minimal large-output producer + analyzer chain

Related C++ examples:

- [`example-6/crawl_news_snapshot.cpp`](/c:/Users/oktaa/Desktop/versions/v3/scheduler/app/workflows/example-6/crawl_news_snapshot.cpp)
- [`example-6/analyze_news_snapshot.cpp`](/c:/Users/oktaa/Desktop/versions/v3/scheduler/app/workflows/example-6/analyze_news_snapshot.cpp)

## Minimal Two-Node Example

If you just want to understand the authoring pattern, the smallest useful example in this repo is:

- [`example-8/example-8.json`](https://github.com/oktaahmet/CMPE492/blob/main/scheduler/app/workflows/example-8/example-8.json)
- [`example-8/emit_text.cpp`](https://github.com/oktaahmet/CMPE492/blob/main/scheduler/app/workflows/example-8/emit_text.cpp)
- [`example-8/summarize_text.cpp`](https://github.com/oktaahmet/CMPE492/blob/main/scheduler/app/workflows/example-8/summarize_text.cpp)

This example shows:

- one node that only reads its own `args`
- one downstream node that reads both its own `args` and an upstream dependency from `inputs`
- the basic `run_json` authoring pattern without extra complexity

Workflow JSON:

```json
{
  "id": "wf-mini-text-demo-008",
  "nodes": [
    {
      "id": "emit-text",
      "wasm_url": "/example-8/emit_text.wasm?v=1",
      "args": [
        {
          "repeat": 8
        }
      ],
      "result_schema": {
        "output": { "type": "string", "required": true }
      },
      "reward_usdc": "0.05"
    },
    {
      "id": "summarize-text",
      "depends_on": ["emit-text"],
      "wasm_url": "/example-8/summarize_text.wasm?v=1",
      "args": [
        {
          "passes": 2
        }
      ],
      "result_schema": {
        "output": { "type": "string", "required": true }
      },
      "reward_usdc": "0.08"
    }
  ]
}
```

First node:

```cpp
#include <cstdint>
#include <cstdio>
#include <emscripten/emscripten.h>

#include "../common/runtime_json.hpp"

namespace {
constexpr int kInputCap = 1024;
constexpr int kOutputCap = 4096;

unsigned char g_input[kInputCap];
char g_output[kOutputCap];
int g_output_len = 0;
}  // namespace

extern "C" {
EMSCRIPTEN_KEEPALIVE int get_input_ptr() { return static_cast<int>(reinterpret_cast<uintptr_t>(g_input)); }
EMSCRIPTEN_KEEPALIVE int get_input_capacity() { return kInputCap; }
EMSCRIPTEN_KEEPALIVE int get_output_ptr() { return static_cast<int>(reinterpret_cast<uintptr_t>(g_output)); }
EMSCRIPTEN_KEEPALIVE int get_output_len() { return g_output_len; }

EMSCRIPTEN_KEEPALIVE int run_json(int input_len) {
    if (input_len < 0 || input_len > kInputCap) {
        return 1;
    }

    const char* in = reinterpret_cast<const char*>(g_input);

    // Read the node's own configuration from args.
    const int repeat = static_cast<int>(runtime_json::extract_named_int(in, input_len, "repeat", 8));

    int pos = 0;
    g_output[pos++] = '"';

    // Produce a small text payload that the next node can read from inputs.
    for (int i = 0; i < repeat && pos + 32 < kOutputCap - 2; ++i) {
        pos += std::snprintf(g_output + pos, kOutputCap - pos - 2, "item_%d ", i);
    }

    g_output[pos++] = '"';
    g_output[pos] = '\0';
    g_output_len = pos;
    return 0;
}
}
```

Second node:

```cpp
#include <cstdint>
#include <cstdio>
#include <cstring>
#include <emscripten/emscripten.h>

#include "../common/runtime_json.hpp"

namespace {
constexpr int kInputCap = 4096;
constexpr int kOutputCap = 1024;

unsigned char g_input[kInputCap];
char g_output[kOutputCap];
int g_output_len = 0;

int count_token(const char* data, int len, const char* token) {
    const int token_len = static_cast<int>(std::strlen(token));
    if (token_len <= 0 || len < token_len) {
        return 0;
    }

    int count = 0;
    for (int i = 0; i + token_len <= len; ++i) {
        bool match = true;
        for (int j = 0; j < token_len; ++j) {
            if (data[i + j] != token[j]) {
                match = false;
                break;
            }
        }
        if (match) {
            ++count;
            i += token_len - 1;
        }
    }
    return count;
}
}  // namespace

extern "C" {
EMSCRIPTEN_KEEPALIVE int get_input_ptr() { return static_cast<int>(reinterpret_cast<uintptr_t>(g_input)); }
EMSCRIPTEN_KEEPALIVE int get_input_capacity() { return kInputCap; }
EMSCRIPTEN_KEEPALIVE int get_output_ptr() { return static_cast<int>(reinterpret_cast<uintptr_t>(g_output)); }
EMSCRIPTEN_KEEPALIVE int get_output_len() { return g_output_len; }

EMSCRIPTEN_KEEPALIVE int run_json(int input_len) {
    if (input_len < 0 || input_len > kInputCap) {
        return 1;
    }

    const char* in = reinterpret_cast<const char*>(g_input);

    // This node still has its own args even though it also consumes an input.
    const int passes = static_cast<int>(runtime_json::extract_named_int(in, input_len, "passes", 2));

    // Read the upstream node output from inputs["emit-text"].output.
    const char* upstream = nullptr;
    const int text_len = runtime_json::extract_input_output_string(in, input_len, "emit-text", &upstream);
    const int item_count = upstream ? count_token(upstream, text_len, "item_") : 0;

    // Return a compact summary string as this node's output.
    g_output_len = std::snprintf(
        g_output,
        kOutputCap,
        "\"passes_%d bytes_%d items_%d\"",
        passes,
        text_len,
        item_count);
    if (g_output_len < 0 || g_output_len >= kOutputCap) {
        g_output_len = 0;
        return 2;
    }
    return 0;
}
}
```
