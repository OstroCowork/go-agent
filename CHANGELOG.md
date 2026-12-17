# Changelog

All notable changes to `go-agent` (**Go Agent**) are documented in this file.

## 1.0.0

- Initial baseline release of **Go Agent** (`go-agent`).
- Configured **General Go Backend & Systems Developer** persona (`PROMPT.md`) for concurrent Go services, CLI tools, HTTP/gRPC APIs, and table-driven `go test` suites.
- Set execution profile to `write` mode (`coding` model tier, `auto` policy) with `code_patch` handoff contract and static skill `root-cause-debugger`.
- Enforced Layer-A file access policy restricting writes to `**/*.go`, `go.mod`, `go.sum`, `cmd/**`, `internal/**`, and `pkg/**` while blocking DevOps/IaC paths.
