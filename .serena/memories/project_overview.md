# Arduino App CLI - Project Overview

## Purpose
Go CLI tool managing Arduino applications on IoT boards (Arduino UNO Q). Provides CLI interface and HTTP daemon mode with REST APIs.

## Tech Stack
- Go (1.26.1), Cobra for CLI, Docker SDK, docker-compose for containers
- Arduino CLI (embedded as library) for firmware compilation/upload
- OpenAPI spec + generated client for e2e tests
- stretchr/testify for testing

## Architecture
Layered: CLI (Cobra) → Service Locator (DI) → Orchestrator (business logic) → Docker/Board APIs

## Key Commands
- `go tool task build` - Build binary
- `go tool task test` - Run all tests
- `go tool task lint` - Run linter
- `go tool task fmt` - Format code
- `go tool task doc` - Generate OpenAPI spec

## Conventions
- No direct stdout/stderr - use feedback package
- Import ordering: local imports in separate group
- No init functions
- Use testify require/assert
