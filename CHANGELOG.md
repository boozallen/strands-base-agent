# Changelog

All notable changes to `strands-base-agent` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [4.1.1] - 2026-12-14

### Security

- The AWS SDK loggers (`botocore`, `boto3`, `urllib3`, `s3transfer`) stay at `INFO` or above at any `LOG_LEVEL`, so AWS credentials no longer show up in the logs.
- `LOG_LEVEL` now defaults to `INFO` instead of `DEBUG`.

### Fixed

- `a2a_servers` headers now reach the peer agent (`foundry-strands-agent` 3.2.6). Before, the peer got no headers and answered 401.
- Shutdown and signal log lines now show the application's logger name, `strands_base_agent.application.lifecycle`.
- `just setup` no longer fails when the pre-commit hook can't be installed.

### Documentation

- The environment-variables guide gives the new `LOG_LEVEL` default, and the configuration guides show an `a2a_servers` entry with `headers`.
- The guardrails guide sets its override variables in Linux/WSL and PowerShell, and says where Bedrock returns the guardrail trace.
- `SECURITY.md` says only the latest minor release is supported, and `CONTRIBUTING.md` says Code Owners review and bypass permissions follow this repository's branch protection settings.

## [4.0.0] - 2026-11-19

### Breaking

- All HTTP routes now need a bearer token that matches `STRANDS_API_KEY`. The agent refuses requests when the variable is unset.
- With `config.yaml` present, the `STRANDS_AGENT_NAME`, `STRANDS_AGENT_DESCRIPTION`, `STRANDS_AGENT_VERSION` and `STRANDS_AGENT_PORT` variables no longer override it. Use the double-underscore `STRANDS__AGENT_*` names instead.
- `STRANDS_TLS_MODE=platform` is no longer accepted. Use `STRANDS_TLS_MODE=off` instead.
- The server fails at startup if the agent factory has no `create_agent_builder()` method.
- `STRANDS_A2A_MAX_CONTEXTS` accepts only a whole number from 1 to 10000. Any other value stops the server at startup.
- A2A answers now use A2A-compliant streaming. A client that read only the first text part of the answer now gets just the first chunk; join the text of every part instead.
- The A2A endpoint no longer returns the `mcp_session_stale` and `mcp_reconnect_failed` errors. Every A2A server error now returns HTTP 500 with `internal_error`.

### Security

- Each A2A conversation now gets its own agent, so one caller can no longer see another caller's messages.
- The memory tool can no longer pick its own knowledge base or AWS region.
- Chat history logs mask the `session_id` and cap its length.
- Security updates for pyasn1, OpenTelemetry, soupsieve, pyjwt, urllib3, virtualenv, filelock and pydantic-settings.

### Fixed

- Values in `config.yaml` such as `max_query_length` now take effect. Before, the chat history ignored them.
- The `agent_*` settings in `config.yaml` now apply to the agent card and to the port the server listens on.
- The A2A executor no longer crashes on its first request.
- Docker Compose fixes. `PORT` now sets only the host port, and the container can use the host AWS login on WSL and Windows.
- Several guides were corrected to match the code.

### Added

- Optional mTLS for native TLS mode.
- A circuit breaker on MCP reconnection.
- The agent card now says that A2A calls need the API key.
- A new OpenAPI spec for the query endpoints is in `docs/openapi.yml`.

### Changed

- The default model is now Claude Haiku 5.5, and `config.yaml` no longer sets `temperature`.
- The session-list endpoint is off by default, and deleting a chat session is opt-in.
- The container image runs Python 3.15, on the latest Chainguard base image.
- The README tells adopters to pin a release tag when they fork.

## [1.0.1] - 2026-06-30

### Changed

- `pyproject.toml` — the four `foundry-agent-*` dependencies now use
  direct-URL specs pointing at
  [`boozallen/foundry-agent-packages`](https://github.com/boozallen/foundry-agent-packages)
  GitHub Release wheels. `[tool.hatch.metadata] allow-direct-references = true`
  added so Hatchling accepts the URL specs in this repo's own metadata.
- `uv.lock` — regenerated against the public GitHub Release wheels.

### Added

- README — "Installing the `foundry-*` packages" section documenting the
  GitHub-Release install path (for evaluation / POCs) and the intended
  adoption pattern (mirror wheels into an internal index for production).
- AGENTS.md — one-line pointer to the README install note.

## [1.0.0] - 2026-06-29

### Added

- **Runtime package** (`strands_base_agent/`) — FastAPI composition root,
  A2A agent server, application factory, lifecycle management, runtime
  container, TLS config, and query/chat-history/health API routes.
- **Test suite** (`tests/`) — unit coverage for API routes, application
  factory/lifecycle, runtime container, TLS config, A2A server, and main
  entrypoint; integration tests for tool loading, concurrent MCP dispatch,
  and application startup.
- **Tooling & packaging** — `pyproject.toml` (Python 3.13, version 1.0.0),
  `uv.lock`, `Dockerfile`, `compose.yaml`, `justfile`,
  `.pre-commit-config.yaml`, `.grype.yaml`.
- **Governance** — `LICENSE`, `NOTICE`, `CONTRIBUTING.md`, `SECURITY.md`,
  `CODEOWNERS`, GitHub issue templates, Dependabot config, PR template.
- **Documentation** (`docs/foundry/`) — quickstart (local + Docker),
  configuration reference (environment variables), and guides for
  guardrails, A2A protocol, HTTP API, MCP servers, tool integration,
  adding API endpoints, customizing the server, embedding the query
  process, and post-fork workflows.
- **AI assistant integrations** — Claude Code, Cursor, and GitHub Copilot
  skill/prompt scaffolding; OpenSpec workflow (`openspec/`) initialized
  with a clean changes archive.

### Notes

- GitHub Actions workflows (CI/CD, CodeQL) are intentionally not included
  in this initial scaffold; corresponding badges were removed from the
  README.
- `develop` is the primary integration branch for this OSS repo.