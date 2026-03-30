# Suggested Commands

- `go tool task build` - Build binary to ./build/arduino-app-cli
- `go tool task test` - Run all tests
- `go tool task test:pkg` - Cross-platform tests only
- `go tool task test:internal` - Linux-only tests
- `go tool task lint` - Run golangci-lint
- `go tool task fmt` - Format code (goimports + dprint)
- `go tool task fmt-check` - Check formatting
- `go tool task doc` - Generate OpenAPI spec and client
- `go tool task generate` - Run go generate
- Single test: `go tool task test:pkg -- -run TestName`
- Start daemon: `ARDUINO_APP_CLI__DATA_DIR=debian/arduino-app-cli/var/lib/arduino-app-cli go tool task start`
