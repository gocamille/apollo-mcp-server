# Fix: MCP Tool `input_schema` Incompatible with OpenAI Strict JSON Schema

> **Status:** Investigation complete, fix pending  
> **Last Updated:** 2026-03-11  
> **Affects:** All tools generated from GraphQL operations  
> **Impact:** OpenAI function calling fails; Claude uses repair-tool-call workarounds

---

## Problem Summary

Apollo MCP Server generates `input_schema` for MCP tools by converting GraphQL operation variables into JSON Schema (Draft-07). The schemas are technically valid, but they **violate three constraints that OpenAI's strict mode enforces**, causing:

- **OpenAI `generateObject`** → rejects the schema outright (`400 Bad Request`)
- **Claude tool calls** → triggers repair-tool-call loops when it encounters the schema
- **Any strict-mode consumer** → tools are unusable or unreliable

---

## Reproduction Steps

### Step 1: Set up a minimal GraphQL schema and operation

Create a config pointing at any GraphQL endpoint with this schema and operation:

**GraphQL Schema:**

```graphql
type Query {
  search(filter: SearchFilter): [Result]
}

input SearchFilter {
  """
  The search query string
  """
  query: String!

  """
  Maximum results to return
  """
  limit: Int

  """
  Include archived results
  """
  includeArchived: Boolean
}

type Result {
  id: ID!
  title: String
}
```

**Operation file** (`search.graphql`):

```graphql
query Search($filter: SearchFilter) {
  search(filter: $filter) {
    id
    title
  }
}
```

### Step 2: Start Apollo MCP Server and observe the tool schema

Start the server:

```bash
cargo run -p apollo-mcp-server -- config.yaml
```

The server registers a tool called `Search`. When a client calls `tools/list`, the tool's `input_schema` looks like this:

```json
{
  "type": "object",
  "properties": {
    "filter": {
      "$ref": "#/definitions/SearchFilter"
    }
  },
  "definitions": {
    "SearchFilter": {
      "type": "object",
      "properties": {
        "query": {
          "description": "The search query string",
          "type": "string"
        },
        "limit": {
          "description": "Maximum results to return",
          "type": "integer"
        },
        "includeArchived": {
          "description": "Include archived results",
          "type": "boolean"
        }
      },
      "required": ["query"]
    }
  }
}
```

### Step 3: Identify the three violations

This schema has **three problems** that make OpenAI reject it or cause other LLMs to mishandle it:

#### ❌ Violation 1: Missing `additionalProperties: false`

OpenAI strict mode requires `"additionalProperties": false` on **every** object in the schema. Without it, the model may hallucinate extra fields, or OpenAI rejects the schema entirely.

**What's missing:**

```diff
 {
   "type": "object",
+  "additionalProperties": false,
   "properties": { ... }
 }
```

This is missing on:

- The root `input_schema` object
- The `SearchFilter` definition object
- Any nested input objects

#### ❌ Violation 2: Optional properties omitted from `required`

OpenAI strict mode requires **ALL** properties to appear in the `required` array. Optional/nullable properties must be marked required but typed as nullable using `"type": ["string", "null"]` (or a `oneOf` with `{"type": "null"}`).

**Current behavior** — `limit` and `includeArchived` are just absent from `required`:

```json
"required": ["query"]
```

**OpenAI expects:**

```json
"required": ["query", "limit", "includeArchived"]
```

...with nullable properties having their type include `null`:

```json
"limit": {
  "description": "Maximum results to return",
  "type": ["integer", "null"]
}
```

#### ❌ Violation 3: Uses `$ref` / `definitions`

OpenAI strict mode has limited/no support for `$ref` and `definitions`. The `$ref: "#/definitions/SearchFilter"` reference causes failures. OpenAI expects all types to be inlined.

> **Note:** `$ref` works with Claude, Cursor, and Copilot. This violation may be a lower-priority fix — see [Approach](#approach) below.

### Step 4: Observe the failure

When an OpenAI-powered client (e.g., ChatGPT via Apps SDK, or any OpenAI API consumer using `strict: true`) connects to this MCP server:

1. Client calls `tools/list` and receives the tool schemas
2. Client passes schemas to OpenAI with `strict: true` for function calling
3. **OpenAI returns `400 Bad Request`** with an error like:

```
Invalid schema for function 'Search': In context=('properties', 'filter'),
'additionalProperties' is required to be supplied and to be false.
```

or:

```
In context=('properties', 'filter'), all properties must be listed in 'required'.
```

When using Claude or other LLMs that are more permissive:

1. The LLM receives the tool schema and attempts to call the tool
2. Because `limit` and `includeArchived` aren't in `required`, the LLM treats them as truly optional and may:
   - Omit them entirely (sometimes fine, sometimes causes downstream errors)
   - Include extra unlisted properties (no `additionalProperties: false` to prevent this)
3. **Claude's repair-tool-call mechanism fires** — it detects the schema mismatch and retries, adding latency and token cost

### Step 5: Confirm with existing unit tests

The existing test snapshots confirm the issue. Run:

```bash
cargo test -p apollo-mcp-server -- nullable_input_object --exact --nocapture
```

The snapshot for `nullable_input_object` shows the `RealInputObject` definition is **missing `additionalProperties: false`** and the `optional` field is **absent from `required`**:

```json
{
  "definitions": {
    "RealInputObject": {
      "properties": {
        "optional": {
          "description": "optional is a input field that is optional",
          "type": "string"
        },
        "required": {
          "description": "required is a input field that is required",
          "type": "string"
        }
      },
      "required": ["required"],
      "type": "object"
    }
  },
  "properties": {
    "id": { "$ref": "#/definitions/RealInputObject" }
  },
  "type": "object"
}
```

Similarly, a simple nullable variable like `$id: ID` in test `nullable_named_type` produces:

```json
{
  "properties": {
    "id": { "type": "string" }
  },
  "type": "object"
}
```

No `required` array at all — `id` is just silently optional.

---

## Root Cause

The schema generation code is in two locations:

| File                                                                                              | Function                            | What it does                                           |
| ------------------------------------------------------------------------------------------------- | ----------------------------------- | ------------------------------------------------------ |
| [`operation.rs`](crates/apollo-mcp-server/src/operations/operation.rs) L569-636                   | `get_json_schema()`                 | Builds root `input_schema` from operation variables    |
| [`schema_walker/name.rs`](crates/apollo-mcp-server/src/operations/schema_walker/name.rs) L100-144 | `Name::from()` → InputObject branch | Builds `definitions` entries for GraphQL input objects |

Both locations:

1. Initialize objects without `additionalProperties: false`
2. Only add **non-null** fields to `required` (correct per standard JSON Schema, but breaks OpenAI strict mode)
3. Don't type-wrap nullable fields with `"type": ["...", "null"]`

---

## Approach

### Recommended: Always strict (no config flag)

Apply the fix globally — `additionalProperties: false` and full `required` arrays are valid JSON Schema Draft-07 and compatible with **all** MCP clients (Claude, Cursor, Copilot, OpenAI). This follows the precedent set by PR #272 (list type fix for OpenAI).

### What changes

**In `get_json_schema()` (operation.rs):**

```diff
-let mut schema = json_schema!({"type": "object", "properties": {}});
+let mut schema = json_schema!({"type": "object", "properties": {}, "additionalProperties": false});

 // For each variable:
-if variable.ty.is_non_null() {
-    // add to required
-}
+// ALWAYS add to required
+// If nullable, wrap type: json_schema!({"oneOf": [nested, {"type": "null"}]})
```

**In `Name::from()` (schema_walker/name.rs) — InputObject branch:**

```diff
-json_schema!({"type": "object", "properties": {}})
+json_schema!({"type": "object", "properties": {}, "additionalProperties": false})

-if field.is_required() {
-    // add to required
-}
+// ALWAYS add to required
+// If NOT required, wrap type: json_schema!({"oneOf": [nested, {"type": "null"}]})
```

### What about `$ref`/`definitions`?

Keep `$ref`/`definitions` for now — they're valid Draft-07, and Claude/Cursor/Copilot handle them fine. If OpenAI still rejects schemas after the `additionalProperties` + `required` fix, we can add `$ref` inlining as a follow-up.

---

## Expected Output After Fix

The `Search` tool's `input_schema` should become:

```json
{
  "type": "object",
  "additionalProperties": false,
  "properties": {
    "filter": {
      "$ref": "#/definitions/SearchFilter"
    }
  },
  "required": ["filter"],
  "definitions": {
    "SearchFilter": {
      "type": "object",
      "additionalProperties": false,
      "properties": {
        "query": {
          "description": "The search query string",
          "type": "string"
        },
        "limit": {
          "description": "Maximum results to return",
          "type": ["integer", "null"]
        },
        "includeArchived": {
          "description": "Include archived results",
          "type": ["boolean", "null"]
        }
      },
      "required": ["query", "limit", "includeArchived"]
    }
  }
}
```

Key differences:

- ✅ `additionalProperties: false` on every object
- ✅ All properties in `required`
- ✅ Nullable properties typed as `["type", "null"]`

---

## Verification

```bash
# Run affected tests (will need snapshot updates)
cargo test -p apollo-mcp-server -- operation --nocapture

# Update snapshots after verifying diffs
cargo insta test -p apollo-mcp-server --accept

# Full test suite
cargo test
cargo clippy --all-targets -- --deny warnings
```

## Related

- **PR #272**: Fix for OpenAI-incompatible JSON schemas for list types (precedent)
- **PR #447**: Draft-07 downgrade for VSCode/Copilot compatibility
- **Issue #136**: Setting input_schema properties to empty when no args
- **OpenAI Structured Outputs docs**: https://platform.openai.com/docs/guides/structured-outputs
