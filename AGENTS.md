# AGENTS.md

## What This Repo Is

Shared Go CLI (`local-ci`) that loads `.local-ci.toml`, optionally invokes a
repo-owned planner, executes black-box verification steps inside an immutable
snapshot, persists runs under `.local-ci/runs/<run-id>/`, exposes read-back
commands (`runs`, `show`, `logs`, `publish`), and posts GitHub commit statuses
for the exact verified snapshot.

It is **not** responsible for Django, pytest, npm, CircleCI, or any
consumer-repo-specific workflow logic.

## Commands

```bash
gofmt -w cmd internal
go test ./...
go vet ./...
go build ./cmd/local-ci
go run ./cmd/local-ci --help
go run ./cmd/local-ci manual
local-ci run --no-github             # Self-verification on dirty/local work
local-ci run                         # Clean pushed commit (posts GitHub commit statuses)
```

## Non-Negotiable Rules & Gotchas

- **Generic runner boundary:** Keep repo-specific CI logic out of the runner;
  consumer repos own their checks and planners.
- **Package graph & typing:** No relative/local Go imports; keep `internal/`
  acyclic. Persist typed contracts, never `map[string]any`.
- **Single execution path:** `internal/engine` is the source of truth;
  `cmd/local-ci` stays a thin operator surface. Inspection commands read
  persisted artifacts and never attach to a running process.
- **Fail-closed resume & publish:** Resume and publish must reject repo
  identity, SHA, config hash, plan hash, and snapshot mismatches.
- **Env var prefix:** Third-party auth env vars exposed by `local-ci` use
  `LOCAL_CI_` prefixes.
- **Testing contract:** Test each contract once, at its owner, through a real
  boundary; never add a production seam solely for tests
  ([docs/quality/testing.md](docs/quality/testing.md)).
- **Releases:** Tagged `vX.Y.Z` via `.github/workflows/release.yml`, which runs
  `scripts/release/write-homebrew-formula.sh` to update `DiversioTeam/homebrew-tap`
  (requires `HOMEBREW_TAP_TOKEN`).

## Task Routes

Load deeper docs only when working on that area:

- [docs/README.md](docs/README.md) — full docs index.
- [docs/contracts.md](docs/contracts.md) — `.local-ci.toml`, planner, run
  artifact, event log, and GitHub-posting contracts.
- [docs/architecture.md](docs/architecture.md) — package layout, write/read
  paths, persistence, snapshot isolation, and resume safety.
- [docs/inspection.md](docs/inspection.md) &
  [cmd/local-ci/MANUAL.md](cmd/local-ci/MANUAL.md) — operator mental model and
  full CLI/help surface.
- [docs/quality/gates.md](docs/quality/gates.md) &
  [docs/quality/testing.md](docs/quality/testing.md) — local gates, release CI,
  and testing rules.
- [docs/runbooks/development.md](docs/runbooks/development.md) — everyday dev
  loop and release-helper workflow.

## Completion & Permissions

- Local `gofmt`, `go test ./...`, `go vet ./...`, `go build ./cmd/local-ci`, and
  `local-ci run --no-github` are safe locally without external writes.
- Require explicit authorization before running `local-ci run` / `publish`
  (posts GitHub statuses), pushing branches, creating `vX.Y.Z` release tags, or
  opening PRs.
