# CLAUDE.md

This file provides guidance for Claude Code when working with this repository.

## Project Overview

The Notion MCP Server (`@notionhq/notion-mcp-server`) is an official [MCP (Model Context Protocol)](https://spec.modelcontextprotocol.io/) server that exposes the [Notion API](https://developers.notion.com/reference/intro) as MCP tools. All tools are **auto-generated from a single OpenAPI specification** — no hardcoded tool definitions exist in TypeScript source code.

- **Version**: 2.3.0
- **License**: MIT (Notion Labs, Inc.)
- **Notion API Version**: `2025-09-03` (Data Source Edition)
- **Node.js**: 18+ required (CI tests on 20.x and 22.x)

---

## Architecture

```
scripts/notion-openapi.json       # OpenAPI 3.1.0 spec — source of truth for ALL tools
        ↓  (loaded + validated)
src/init-server.ts                # Loads spec, creates MCPProxy instance
        ↓
src/openapi-mcp-server/
├── openapi/parser.ts             # Converts OpenAPI operations → MCP tools
├── mcp/proxy.ts                  # Registers tools with MCP SDK, handles tool calls
└── client/http-client.ts         # Executes HTTP calls against Notion API
```

### Full Data Flow

```
User invokes tool
        ↓
MCPProxy.CallToolRequestHandler (proxy.ts)
        ↓
deserializeParams() — fixes double-serialized JSON strings from MCP clients
        ↓
HttpClient.executeOperation() (http-client.ts)
        ↓  (separates path/query params from body params per OpenAPI spec)
openapi-client-axios → axios
        ↓
Notion API (api.notion.com)
        ↓  (response)
Formatted as MCP TextContent → returned to caller
```

---

## File Structure

### Entry Points

| File | Lines | Purpose |
|------|-------|---------|
| `scripts/start-server.ts` | 283 | CLI entry point. Parses args, creates Express app or stdio transport, starts server |
| `src/init-server.ts` | 50 | Loads/validates OpenAPI spec, constructs and returns `MCPProxy` |

### Core Library (`src/openapi-mcp-server/`)

| File | Lines | Purpose |
|------|-------|---------|
| `openapi/parser.ts` | 570 | `OpenAPIToMCPConverter` — converts OpenAPI → MCP tool definitions |
| `mcp/proxy.ts` | 274 | `MCPProxy` — registers tools with MCP SDK, handles ListTools/CallTool |
| `client/http-client.ts` | 198 | `HttpClient` — executes API operations via openapi-client-axios |
| `openapi/file-upload.ts` | 41 | Detects `multipart/form-data` file parameters in operations |
| `client/polyfill-headers.ts` | 43 | `Headers` polyfill for Node <18 |
| `auth/types.ts` | — | TypeScript interfaces for auth templates |
| `auth/template.ts` | 25 | Mustache-based auth template rendering (future OAuth use) |

### Other Important Files

| File | Purpose |
|------|---------|
| `scripts/notion-openapi.json` | OpenAPI 3.1.0 spec (the only file to edit when adding API endpoints) |
| `scripts/build-cli.js` | esbuild config — bundles `start-server.ts` → `bin/cli.mjs` |
| `Dockerfile` | Multi-stage build producing minimal Node 20-slim image |

---

## Common Commands

```bash
npm run build          # TypeScript compilation + esbuild CLI bundle → bin/cli.mjs
npm test               # Run all vitest tests
npm run test:watch     # Watch mode for TDD
npm run test:coverage  # Generate coverage report
npm run dev            # Hot-reloading dev server (tsx watch)
```

### Build Pipeline

`npm run build` runs two steps:
1. `tsc --build` — TypeScript compilation in composite/incremental mode
2. `node scripts/build-cli.js` — esbuild bundles `scripts/start-server.ts` into `bin/cli.mjs` (minified, Node 18 target, ESM, with Node shebang and 0o755 permissions)

---

## Key Patterns

### 1. OpenAPI as the Only Source of Truth

**To add a new Notion API endpoint**: only modify `scripts/notion-openapi.json`. Tools are auto-generated — no TypeScript changes needed elsewhere.

The generation pipeline:
1. `OpenAPIToMCPConverter.convertToMCPTools()` iterates all `paths` and HTTP operations
2. Each `operationId` becomes an MCP tool name (truncated to 64 chars)
3. `parameters` + `requestBody` → `inputSchema` (JSON Schema)
4. `responses` → `returnSchema` + error descriptions appended to tool description
5. `MCPProxy.setupHandlers()` registers all tools with the MCP SDK

### 2. Tool Naming

- Tool name = OpenAPI `operationId` (e.g., `retrieve-a-database`)
- Truncated to 64 characters; if collision after truncation, a numeric suffix is appended (`0001`, `0002`, …)
- Display title: `operationId` converted from camelCase to Title Case

### 3. Double-Serialization Handling

Some MCP clients serialize nested objects as JSON strings before sending. Two layers handle this:

- **`parser.ts`** — `withStringFallback()`: Wraps complex parameter schemas with `anyOf: [originalSchema, { type: "string" }]` so clients sending stringified objects still pass validation
- **`proxy.ts`** — `deserializeParams()`: Before executing, recursively detects strings starting/ending with `{}`/`[]` and `JSON.parse()`s them back into objects

See [issue #176](https://github.com/makenotion/notion-mcp-server/issues/176).

### 4. Tool Annotations

- `readOnlyHint: true` — set on all HTTP `GET` operations
- `destructiveHint: true` — set on all non-GET operations

### 5. Schema Conversion Details

`OpenAPIToMCPConverter.convertOpenApiSchemaToJsonSchema()` recursively converts OpenAPI SchemaObject to JSON Schema:
- Resolves `$ref` chains with cycle detection (uses a `Set` of visited refs per call)
- Schema results are cached to avoid recomputation
- `format: binary` → `format: uri-reference` (file path for uploads)
- Error response descriptions from the OpenAPI spec are appended to tool descriptions

### 6. Parameter Routing

`HttpClient.executeOperation()` separates parameters into two groups based on the OpenAPI operation definition:
- **URL params** — `in: path` or `in: query` → passed as URL/query string
- **Body params** — `requestBody` content → sent as JSON body (or `multipart/form-data` for file uploads)
- GET requests have `Content-Type: null` set explicitly (no request body)

---

## Environment Variables

| Variable | Purpose |
|----------|---------|
| `NOTION_TOKEN` | Notion integration token (`ntn_****`). Sets `Authorization: Bearer` and `Notion-Version` headers automatically |
| `OPENAPI_MCP_HEADERS` | JSON string of custom headers (e.g. `{"Authorization":"Bearer ntn_***","Notion-Version":"2025-09-03"}`). Takes precedence over `NOTION_TOKEN` if both are set |
| `BASE_URL` | Optional override for Notion API base URL (default: `https://api.notion.com`) |
| `AUTH_TOKEN` | Bearer token for HTTP transport clients (alternative to `--auth-token` CLI flag) |
| `NODE_ENV` | Set to `test` by Vitest — suppresses HTTP error logging in tests |

---

## Transport Modes

### STDIO (Default)
```bash
notion-mcp-server
# or explicitly:
notion-mcp-server --transport stdio
```
- Standard input/output — used by Claude Desktop, Cursor, and similar clients
- Single connection per process

### Streamable HTTP
```bash
notion-mcp-server --transport http --port 8080 --auth-token mytoken
# or via env:
AUTH_TOKEN=mytoken notion-mcp-server --transport http
```
- Express.js server, binds to `0.0.0.0:3000` by default
- Requires `Authorization: Bearer <token>` header
- Auth token auto-generated and saved to `/tmp` with `0o600` permissions if not provided
- Endpoints:
  - `POST /mcp` — client→server requests
  - `GET /mcp` — server→client notifications (SSE)
  - `DELETE /mcp` — session cleanup
  - `GET /health` — health check (no auth required)
- Session management via UUID-based `mcp-session-id` header

---

## Testing

Tests use **Vitest**. Test files live in `__tests__/` directories adjacent to source files.

### Test Suites

| File | What it covers |
|------|---------------|
| `client/__tests__/http-client.test.ts` | Unit tests for `HttpClient`: operation execution, error handling, param routing |
| `client/__tests__/http-client-upload.test.ts` | File upload: single/multiple files, FormData construction |
| `client/__tests__/http-client.integration.test.ts` | Integration tests with real Express server mocking a pet store API |
| `mcp/__tests__/proxy.test.ts` | `MCPProxy`: tool listing, name truncation, tool call execution, annotations |
| `openapi/__tests__/parser.test.ts` | `OpenAPIToMCPConverter`: schema conversion, `$ref` resolution, required fields |
| `openapi/__tests__/file-upload.test.ts` | `isFileUploadParameter()`: detection of binary format params |
| `openapi/__tests__/parser-multipart.test.ts` | Multipart form data schema handling |

### Running Tests

```bash
npm test                  # All tests
npm run test:watch        # Watch mode
npm run test:coverage     # With coverage report
```

---

## CI/CD

GitHub Actions (`.github/workflows/ci.yml`):
1. Checkout → Setup Node (20.x and 22.x matrix)
2. `npm ci`
3. `npm run build`
4. Check for uncommitted changes (build artifacts must be pre-committed)
5. `npm test`

---

## Deployment

### Docker
```dockerfile
# Multi-stage build: builder (node:20) → runtime (node:20-slim)
# Compiled CLI copied to /usr/local/bin/notion-mcp-server
# OpenAPI spec copied to /usr/local/scripts/
```

### npm
```bash
npm login
npm publish --access public
```

### Claude Desktop configuration example
```json
{
  "mcpServers": {
    "notion": {
      "command": "notion-mcp-server",
      "env": {
        "NOTION_TOKEN": "ntn_****"
      }
    }
  }
}
```

---

## Notable Quirks & Gotchas

1. **Binary format conversion**: OpenAPI `format: binary` is converted to `format: uri-reference` in MCP schemas so users provide local file paths rather than raw binary data.
2. **Node <18 polyfill**: `polyfill-headers.ts` provides a `Headers` class for older Node versions.
3. **Schema caching**: `convertOpenApiSchemaToJsonSchema()` caches results to prevent redundant work on shared `$ref` targets and to break circular reference loops.
4. **Content-Type null for GET**: Axios requires explicitly setting `Content-Type: null` for GET requests to avoid sending a content-type header with no body.
5. **FormData boundary**: When uploading files, `formData.getHeaders()` extracts the multipart boundary for the `Content-Type` header.
6. **Auth token security**: Auto-generated HTTP transport tokens are written to `/tmp` with `0o600` permissions and never logged in plaintext.
7. **Data Source Edition**: Version 2.0.0 migrated from `database_id` to `data_source_id` in several endpoints. The spec includes both `/v1/databases/*` (legacy) and `/v1/data_sources/*` (current) paths.
