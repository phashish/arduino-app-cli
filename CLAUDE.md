# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Arduino App CLI is a Go CLI tool that manages Arduino applications running on IoT boards (primarily Arduino UNO Q). It provides both a CLI interface and an HTTP daemon mode exposing REST APIs. The tool orchestrates Docker containers, manages app lifecycles, handles board connectivity via ADB/SSH, and integrates with Arduino CLI for firmware operations.

## Common Commands

```bash
go tool task init              # One-time setup: installs linter, goimports, dprint, oapi-codegen
go tool task build             # Build binary to ./build/arduino-app-cli
go tool task test              # Run all tests (test:internal + test:pkg)
go tool task test:pkg          # Cross-platform tests (pkg/ only)
go tool task test:internal     # Linux-only tests (internal/ + cmd/)
go tool task lint              # Run golangci-lint
go tool task fmt               # Format code (goimports + dprint)
go tool task fmt-check         # Check formatting without fixing
go tool task doc               # Generate OpenAPI spec and client code
go tool task generate          # Run go generate
```

Run a single test: `go tool task test:pkg -- -run TestName` or `go tool task test:internal -- -run TestName`

Start daemon locally: `ARDUINO_APP_CLI__DATA_DIR=debian/arduino-app-cli/var/lib/arduino-app-cli go tool task start`

## Architecture

**Layered design**: CLI commands (Cobra) -> Service Locator (DI) -> Orchestrator (business logic) -> Docker/Board APIs

- **`cmd/arduino-app-cli/`** - Cobra CLI commands organized by domain (app, brick, model, daemon, monitor, system, config). Uses a service locator pattern in `cmd/arduino-app-cli/internal/servicelocator/` for dependency injection.
- **`cmd/feedback/`** - Output formatting (text, JSON, colored). All user-facing output must go through this package, not `fmt.Print*` or `os.Stdout/Stderr` (enforced by linter).
- **`internal/api/`** - HTTP REST API layer with handlers, models, and OpenAPI spec. API docs are defined in `cmd/gendoc/docs.go` and generated to `internal/api/docs/openapi.yaml`.
- **`internal/orchestrator/`** - Core business logic: app lifecycle, bricks, models, peripherals, system properties. This is where most domain logic lives.
- **`internal/e2e/`** - End-to-end tests using a generated OpenAPI client (`internal/e2e/client/client.gen.go`).
- **`pkg/board/`** - Board abstraction layer with pluggable transports: `remote/adb/`, `remote/ssh/`, `remote/local/`. Also handles remote filesystem and OS images.
- **`pkg/x/`** - Experimental/extended packages (device tree, ports).

## Code Generation

- **OpenAPI**: Edit `cmd/gendoc/docs.go`, then run `go tool task doc` to regenerate `internal/api/docs/openapi.yaml` and `internal/e2e/client/client.gen.go`
- **Edge Impulse client**: `go tool task general:generate-ei-client` regenerates `internal/api/edgeimpulse/client.gen.go`
- **Assets**: `go tool task generate:assets` downloads brick/model index assets and updates testdata

## Linting Rules

- **No direct stdout/stderr**: Use `feedback.*` package instead of `fmt.Print*`, `print`, `println`, `os.Stdout`, `os.Stderr` (forbidigo linter). Exceptions: `cmd/feedback/`, `cmd/gendoc/`, test files, `pkg/board/remote/adb`, `internal/e2e`.
- **Import ordering**: Local imports (`github.com/arduino/arduino-app-cli`) must be in a separate group (goimports enforced).
- **No init functions**: `gochecknoinits` linter is enabled.

## Testing

- Tests use `stretchr/testify` (require/assert) and `google/go-cmp`
- `test:internal` requires Linux (Docker/board dependencies); `test:pkg` is cross-platform
- Test fixtures live in `testdata/` directories alongside their packages
- Integration tests in `internal/e2e/` use a generated HTTP client against the daemon
- Testing helpers in `internal/testtools/` (e.g., adbd container setup)

## Platform Notes

- **Build**: Windows builds are not supported
- **Target**: Primary deployment is Debian ARM64 (Arduino UNO Q board)
- **Docker**: Heavy use of Docker SDK and docker-compose for app container management
