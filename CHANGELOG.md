# Changelog

All notable changes to the public mcp-forge MCP server
(`https://mcp.mcp-forge.vulcai.io/mcp`, Streamable HTTP) and to the API behaviour that AI agents see
through it are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

Changes to the CLI (`vulcai-mcp-forge-cli` on PyPI) are tracked in the
[MCP-FORGE-CLI repository](https://github.com/vulcai-io/MCP-FORGE-CLI/blob/main/CHANGELOG.md).

---

## 2026-11-29

### Security

- A generated server started over HTTP without `MCP_SERVER_TOKEN` (and outside proxy mode)
  accepts every request on `/mcp`, yet `python server.py` listened on every interface
  (`0.0.0.0:8000`). It now listens on `127.0.0.1` only in that case, and says so at startup:
  why, and how to open it to the network (set `MCP_SERVER_TOKEN`). With a token, nothing
  changes. In a container, set `MCP_SERVER_TOKEN` too, or the server cannot be reached from the
  host. Applies to every generation tool (`generate_from_openapi`, `generate_from_graphql`,
  `generate_from_website`, `create_generation`, `generate_async`). Regenerate servers generated
  before, or set `MCP_SERVER_TOKEN`.

### Fixed

- After the AI enrichment, a tool could get the description, title and function name of another
  tool of the same server, while still calling its own endpoint: the answers of the model were
  matched to the tools by position, and a batch sent back in another order mixed them up. Each
  answer is now matched by an id the model sends back; an answer that cannot be matched is
  dropped and its tool keeps the description from the source. Regenerate a server when a tool's
  description does not match what it does.

## 2026-11-28

### Security

- Path parameters of the generated servers (`generate_from_openapi`, `generate_from_website`,
  `create_generation`) are percent-encoded, one URL segment each, and `""`, `.` and `..` are
  refused without any request. Before, `petId="../store/inventory"` called `/store/inventory`
  with the server's credentials and the tool's HTTP method. Regenerate such servers. Limit: an
  API that expects a `/` as is inside a parameter, such as GitHub `contents/{path}`, now
  receives `%2F`.

### Fixed

- The evaluation no longer counts `readOnlyHint=False` on a codebase tool as a defect: the
  generator sets it on purpose, as a server cannot see what the code does. Such findings are
  listed apart in the report, off the score. A tool marked read-only that changes data is
  always counted.

## 2026-11-27

### Fixed

- Codebase servers generated through `create_generation` or `generate_async` (Kotlin, Scala,
  C#, Dart, TypeScript, Groovy, Swift, Java, Julia) warm up their toolchain at startup, as Go
  and Rust servers already did: the first call no longer fails on a fresh machine while the
  runtime loads. Groovy calls have 30 s.
- The evaluation no longer lowers scores for defects of its own: the source facts it
  checks a server against give the location the server really uses (`/wiki/{slug}` is in
  the path, not the query).
- A generated server is refined only for a major or blocking finding: refining for minor
  findings cost money and was rejected in every case we measured. A refined function is
  put back only for a new major or blocking finding about it.

### Security

- Generated TypeScript servers run fixed versions of `tsx` (4.23.15) and `esbuild` (0.28.2)
  instead of the latest published.

## 2026-11-26

### Security

- Text from the source that looks like an instruction to the client's LLM (`<IMPORTANT>`
  tags, HTML comments, "ignore previous instructions", reading `~/.ssh/id_rsa`) is kept
  word for word in the generated server, but quoted as untrusted data: a header says
  where it comes from and that it is not an instruction, and each line starts with `> `.
  This lowers the risk without removing it: the client's LLM still reads the text. The
  evaluation counts such a finding as minor when the quoted text is the source's own.
  This applies to `generate_from_openapi`, `generate_from_graphql` and
  `generate_from_website`; through this server, the marking is always on.

### Fixed

- The evaluation no longer counts AWS `<important>` documentation as an injection:
  servers generated from 104 AWS specs of the APIs.guru corpus had a major
  poisoned-description finding.

## 2026-11-19

### Changed

- `generate_from_website` reads one page, the URL given: its forms, its links to other
  pages of the same site and the calls in its scripts (up to 30 tools), or the OpenAPI
  spec the site publishes. The URL of a Swagger UI or Redoc page gives the tools of the
  spec it shows, and the same server as `generate_from_openapi` with the spec's URL.
  It does not follow links to further pages; when the site has an OpenAPI spec or a
  GraphQL schema, use `generate_from_openapi` or `generate_from_graphql`.
- Generations per account are limited per UTC day; the count resets at 00:00 UTC. Over
  the limit, the error says so and when it resets.
- The server runs MCP Python SDK 1.30.0, the version the tests run with.

## [0.2.5] - 2026-09-22

### Changed

- No change to the tools or their responses. The version returned by `get_health`
  moves to `0.2.5` (release that adds the MIT licence to the CLI package).

## [0.2.4] - 2026-09-21

### Fixed

- Quota error messages ("Upgrade your plan...") now point to the billing page,
  https://mcp-forge.vulcai.io/dashboard/billing, instead of a domain that does not exist.

## [0.2.3] - 2026-07-20

### Added

- Troubleshooting page for the `NO_TOOLS_EXTRACTED` error, covering the four most
  common causes: wrong OpenAPI URL, GraphQL introspection disabled, JavaScript
  single-page app needing the CLI with Playwright, and a codebase with no public
  functions.

### Fixed

- `hint_url` in error responses now points to the live troubleshooting page.

## [0.2.2] - 2026-07-20

### Changed

- Quality evaluation and tool-description enrichment are more resilient to
  rate limits of their underlying model providers, thanks to automatic fallback.

## [0.2.1] - 2026-07-20

### Added

- `get_health` now returns `version`, `region` and `degraded_features` (for example
  `["llm_enrichment"]`). `status` becomes `"degraded"` when that list is not empty.

### Changed

- `validate_license` and `get_quota` are fully separated:
  - `validate_license` returns identity fields only (`valid`, `reason`, `plan`,
    `tenant_id`, `valid_until`, `license_mode`) and always answers HTTP 200,
    never 401. The new `reason` field explains an invalid key: `no key provided`,
    `unknown key`, `license revoked` or `license expired`.
  - Quota fields (`sources_used`, `sources_limit`) are exclusive to `get_quota`.
- Descriptions of `get_health`, `validate_license`, `get_quota` and all
  `generate_from_*` tools now follow a structured "When to call / Prerequisites /
  Returns JSON" format that guides agents.

## [0.2.0] - 2026-05-29

**Breaking release.** CLI `0.1.x` is not compatible with the `0.2.0` backend.

### Added

- High-level tools for agents, which need only a public URL and no pre-parsing:
  - `generate_from_openapi(spec_url, name?)`
  - `generate_from_graphql(endpoint_url, name?, headers?)`
  - `generate_from_website(url, name?)`
- Async job pattern for long generations, with the tools `generate_async` and
  `get_job_status` (a job is created in under 100 ms, and results are polled).
- Authenticated download of the generated server as a zip archive. Tenants are
  isolated: a wrong tenant receives a 404.
- `eval_score` (0-10) and a breakdown over six criteria (structure, coverage, auth,
  docs, fidelity, robustness) in every generation response.
- Public Trust & Security page (encryption, hosting, data retention, LLM access,
  compliance, subprocessors).

### Changed (breaking)

- Generation responses no longer inline file contents. They return `bundle_url`,
  `preview_tools` (the first 5 generated tools), `eval_score` and `eval_report`.
- A generation that extracts zero tools returns `success: false` with structured
  `errors` and an actionable hint, instead of `success: true` with 0 tools.
- Unlimited plans now report `"unlimited"` and `is_unlimited: true` instead of `null`.
- The license model is renamed from `sites` to `sources`: API fields `sites_used` and
  `sites_limit` become `sources_used` and `sources_limit`.
- Most generation parameters (`title`, `description`, `forge_version`, `tools`,
  `auth_schemes`) are optional with sensible defaults.
- `create_generation` is deprecated for agents (kept for CLI compatibility):
  use `generate_from_openapi` or `generate_async` instead.

### Fixed

- Descriptions of the high-level tools were silently empty for agents. They now show
  the full text, including limitations (GraphQL introspection disabled in
  production, JavaScript-only sites needing the CLI) and the pointer to the CLI for
  non-public sources. A regression test keeps them populated.
