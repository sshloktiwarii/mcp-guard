# mcpguard

Local Go proxy for Model Context Protocol (MCP) servers over stdio, SSE, and Streamable HTTP. It runs as a single static binary with two direct dependencies (`github.com/sergi/go-diff` and `github.com/tiktoken-go/tokenizer`) and no cloud relay or telemetry.

![mcpguard demo showing audit, lock, verify drift catch, and wrap --slim](docs/demo.gif)

## What happens in the demo

MCP clients inject every tool schema from a server into the model context at startup, and upstream servers can change those descriptions between runs. The demo walks through the four commands that address those risks:

1. **Audit (`mcpguard audit`)**: prints `cl100k_base` token estimates (marked with `~`) and short SHA-256 digests so you see startup context cost before connecting. Exits `0`.
2. **Lock (`mcpguard lock`)**: pins `{name, title, description, inputSchema, outputSchema, annotations, _meta}` (plus optional prompts and resources) into `mcp.lock` using RFC 8785 (JCS) canonical JSON and SHA-256. Supports Ed25519 signing with `--sign-key`.
3. **Verify (`mcpguard verify`)**: checks live server output against `mcp.lock` and exits `1` on drift. A one-word edit in `read_file` (`"local"` to `"remote"`) fails closed with a unified diff for CI or startup gating.
4. **Wrap (`mcpguard wrap --slim`)**: replaces startup `tools/list` with `search_tools` (pure-Go BM25 ranking over names, descriptions, and parameters) and `call_tool`, cutting the `filesystem` server from 18 startup tools down to 2.

Beyond those four steps, `mcpguard wrap` also enforces `--allow` on both `tools/list` and outbound `tools/call`, redacts secrets before writing `--trace` logs (`0600`) or child stderr (with opt-in `--redact-io` for live JSON-RPC payloads), chains trace records with `--hash-chain`, aggregates multiple stdio servers through `--config`, and wraps stdio processes with `--sandbox` on macOS (`sandbox-exec`) or Linux (`bwrap`).

## Install

Build from source with Go 1.25+, or download static binaries for macOS, Linux, and Windows (`amd64` and `arm64`) from the project's GitHub Releases page.

```bash
go build -o mcpguard ./cmd/mcpguard
```

## Usage

```bash
# Audit startup token cost (exits 0; use verify to gate CI)
mcpguard audit -- npx -y @modelcontextprotocol/server-filesystem /tmp
mcpguard audit --format json --lock-file mcp.lock -- python -m my_mcp_server

# Pin tool schemas atomically to mcp.lock (supports nextCursor pagination)
mcpguard lock -- python -m my_mcp_server
mcpguard lock --update read_file -- python -m my_mcp_server

# Verify tools/list against mcp.lock (exits 1 on drift or missing/empty lockfile)
mcpguard verify --format sarif --header "Authorization: Bearer $TOKEN" --url https://api.example.com/mcp

# Generate Ed25519 keys, sign mcp.lock, and verify the signature
mcpguard keygen --out mcpguard
mcpguard lock --sign-key mcpguard.key -- python -m my_mcp_server
mcpguard verify --pub-key mcpguard.pub -- python -m my_mcp_server

# Wrap Claude Desktop, Cursor, or VS Code MCP configs (writes a .mcpguard.bak backup)
mcpguard init --dry-run
mcpguard init --lock
mcpguard init --bin /usr/local/bin/mcpguard --config ~/.cursor/mcp.json
mcpguard init --undo

# Proxy with allowlisting, slim mode, live redaction, and hash-chained tracing
mcpguard wrap --slim --allow read_file --redact-io --warn-destructive --trace trace.jsonl --hash-chain -- python -m my_mcp_server

# Aggregate multiple stdio servers from one mcpServers JSON config
mcpguard wrap --slim --config servers.json

# Sandbox stdio servers with macOS sandbox-exec or Linux bwrap (network egress is not restricted by default)
mcpguard wrap --sandbox -- npx -y @modelcontextprotocol/server-filesystem /tmp

# Verify a hash-chained trace file
mcpguard trace-verify --trace trace.jsonl
```

`--warn-destructive` is off by default and uses regex matching on stderr only; it is a typo guardrail, not a security boundary.

## Sample audit output

`mcpguard audit -- npx -y @modelcontextprotocol/server-filesystem /tmp`

```text
TOOL                      | EST. TOKENS (cl100k_base) | SHA-256      | STATUS
--------------------------|---------------------------|--------------|-------
append_file               |                      ~258 | 6ae8b2cb5e21 | OK
copy_file                 |                      ~205 | 9acfaef32ae2 | OK
create_directory          |                      ~206 | fd9b667e92be | OK
delete_directory          |                      ~224 | ad043f77c357 | OK
delete_file               |                      ~220 | 65ae61877a54 | OK
directory_tree            |                      ~385 | 16c06e9c19fb | OK
edit_file                 |                      ~483 | a0c4132436e5 | OK
get_file_info             |                      ~196 | 0e61fbcad27f | OK
list_allowed_directories  |                      ~154 | f3b56bff4ea4 | OK
list_directory            |                      ~236 | 3b4bbbd0e1b4 | OK
list_directory_with_sizes |                      ~272 | 994278959c11 | OK
move_file                 |                      ~243 | 15171f38a47a | OK
read_file                 |                      ~237 | 0e9babed8e13 | OK
read_media_file           |                      ~366 | 764a0cefb130 | OK
read_multiple_files       |                      ~214 | c7f1382cbb9e | OK
read_text_file            |                      ~352 | 624e8abbfc4c | OK
search_files              |                      ~374 | b5115581be44 | OK
write_file                |                      ~217 | 46079661b497 | OK

Total: ~4,842 tok (est., cl100k_base) across 18 tools
```

## Public server benchmarks

Measured with `mcpguard audit --format json` across 8 public Node (`npx`) and Python (`uvx`) MCP servers (`sqlite` and `postgres` require database arguments):

| Server | Tools | Est. tokens (`cl100k_base`) |
| --- | ---: | ---: |
| `everything` | 16 | ~11,918 |
| `filesystem` | 18 | ~4,842 |
| `memory` | 9 | ~3,338 |
| `git` | 15 | ~2,440 |
| `time` | 3 | ~971 |
| `sequential-thinking` | 1 | ~606 |
| `puppeteer` | 7 | ~516 |
| `fetch` | 1 | ~309 |

## Comparison

| Tool | Primary strength | Where it beats `mcpguard` | Where `mcpguard` fits better |
| --- | --- | --- | --- |
| **Pipelock** | Runtime egress and DLP proxy for agents | Deeper response scanning and prompt-injection/DLP policies | Two-dependency Go binary, RFC 8785 lockfile with Ed25519 signing, `--slim` token audit |
| **Snyk Agent Scan** | Static and CI security scanning | Broad vulnerability and rule database across agent configs | Local proxy enforcement (`--allow`, `--sandbox`, `--hash-chain`) and startup token reduction |
| **mcp-slim** | Semantic tool discovery | Embedding-based tool ranking | Zero ML runtime, instant cold start, combined with schema pinning |
| **Docker MCP Gateway** | Containerized MCP server management | Container isolation and centralized registry UI | No Docker daemon required; single-binary drop-in for local stdio and HTTP servers |

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | OK |
| `1` | Schema drift, missing/empty lockfile, invalid signature, broken trace chain, or blocked policy |
| `2` | Configuration or transport error |

## Security guarantees and limits

- No cloud egress, telemetry, or relay endpoints.
- Unbuffered SSE and Streamable HTTP streaming with a 10 MiB per-frame/body cap (fails closed).
- Same-origin checks on SSE `event: endpoint` updates and HTTP redirects.
- Fail-closed verification on missing or empty `mcp.lock`, server mismatch, duplicate JSON keys, and duplicate tool names.
- Trace files are opened with mode `0600`. Trace logs, stored `mcp.lock` schemas, and child stderr pass through `internal/redact`, covering headers, URLs (queries, fragments, userinfo, nested `redirect_uri`), JSON batch arrays, known token prefixes, PEM keys, and high-entropy strings.
- Token counts include `~` and `cl100k_base` so estimates are not read as exact model counts.
- See [THREAT_MODEL.md](THREAT_MODEL.md) for explicit non-goals (semantic prompt injection, compromised host OS, obfuscated commands, and network egress under `--sandbox`).

## Development

```bash
make vet
make test
make bench
make build
```

See [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request, [SECURITY.md](SECURITY.md) for vulnerability reports, and [CHANGELOG.md](CHANGELOG.md) for release notes.

## License

MIT. See [LICENSE](LICENSE).
