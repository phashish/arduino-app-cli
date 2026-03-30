# Arduino App CLI — Architecture Deep Dive

## Overview

Arduino App CLI is a Go CLI tool that manages Arduino applications ("apps") running on IoT boards (primarily Arduino UNO Q). It provides two interfaces:

1. **CLI mode** — Direct command-line invocation (`arduino-app-cli app start`, `app stop`, etc.)
2. **Daemon mode** — An HTTP server exposing RESTful APIs (`arduino-app-cli daemon`)

Both modes share the same orchestration layer and service dependencies.

---

## Layered Architecture

```
┌──────────────────────────────────────────────────────┐
│                    User / Frontend                    │
└───────────┬──────────────────────────┬───────────────┘
            │                          │
     CLI Commands              HTTP REST API
     (Cobra)                   (net/http + handlers)
            │                          │
            ▼                          ▼
┌──────────────────────────────────────────────────────┐
│              Service Locator (DI Layer)               │
│         cmd/arduino-app-cli/internal/servicelocator   │
│                                                       │
│  Lazy-initialized singletons via sync.OnceValue:      │
│  • GetDockerClient()   • GetBricksIndex()             │
│  • GetProvisioner()    • GetModelsIndex()              │
│  • GetStaticStore()    • GetBrickService()             │
│  • GetAppIDProvider()  • GetPlatform()                 │
└───────────────────────┬──────────────────────────────┘
                        │
                        ▼
┌──────────────────────────────────────────────────────┐
│               Orchestrator (Business Logic)            │
│               internal/orchestrator/                   │
│                                                       │
│  • StartApp()         • StopApp()                     │
│  • RestartApp()       • StopAndDestroyApp()           │
│  • CreateApp()        • CloneApp()                    │
│  • DeleteApp()        • ListApps()                    │
│  • StartDefaultApp()  • AppDetails()                  │
│  • Provision.App()    (docker-compose generation)     │
│  • compileUploadSketch() (Arduino CLI integration)    │
└───────────┬──────────────────────────┬───────────────┘
            │                          │
            ▼                          ▼
┌────────────────────────┐  ┌─────────────────────────┐
│   Docker SDK / Compose │  │    Arduino CLI (gRPC)    │
│   Container lifecycle  │  │    Sketch compile/upload │
└────────────────────────┘  └─────────────────────────┘
            │
            ▼
┌──────────────────────────────────────────────────────┐
│              Board / Platform Abstraction             │
│              pkg/board/ + internal/platform/           │
│                                                       │
│  Transports: ADB, SSH, Local                          │
│  Hardware: Microcontroller, LED control, peripherals  │
└──────────────────────────────────────────────────────┘
```

---

## Entry Point: `main.go`

**File:** `cmd/arduino-app-cli/main.go`

```
main() → run(configuration)
```

`run()` does three things:
1. **Initializes the Service Locator** — `servicelocator.Init(cfg)` stores the global config
2. **Builds the Cobra command tree** — Registers all subcommands (`app`, `brick`, `daemon`, `model`, `system`, `config`, `monitor`, `version`, `completion`, `properties`)
3. **Executes** — `rootCmd.ExecuteContext(ctx)` with an interruptable context (handles SIGINT gracefully)

The `PersistentPreRun` hook on the root command parses the `--format` (text/json) and `--log-level` flags before any subcommand runs.

---

## CLI Command Flow: `app start`

When you run `arduino-app-cli app start my-app`, the following happens:

### Step 1: Command Resolution (Cobra)
```
rootCmd → app (NewAppCmd) → start (newStartCmd)
```
`newStartCmd()` in `cmd/arduino-app-cli/app/start.go` creates a Cobra command with `Use: "start app_path"`.

### Step 2: App Loading
```go
app, err := Load(args[0])  // Load() in cmd/arduino-app-cli/app/app.go
```
`Load()`:
- Calls `servicelocator.GetAppIDProvider().ParseID(idOrPath)` to resolve the app identifier
- Calls `app.Load(id.ToPath())` which reads the app descriptor from disk (the `ArduinoApp` struct: name, main python file, sketch path, full path, descriptor with bricks/models)

### Step 3: Start Handler
`startHandler()` calls `orchestrator.StartApp()` which returns an `iter.Seq[StreamMessage]` — a Go 1.23+ iterator that streams progress/info/error messages back.

### Step 4: Orchestrator — `StartApp()` (`internal/orchestrator/orchestrator.go`)

This is the core business logic. It runs these steps sequentially inside the iterator:

1. **Validate bricks** — `checkBricks()` verifies the app's bricks against the bricks/models index
2. **Detect peripherals** — `peripherals.Detect()` scans for connected hardware devices
3. **Check required devices** — `checkRequiredDevices()` ensures all bricks' required peripherals are present
4. **Check for running app** — `getRunningApp()` queries Docker for any containers with Arduino labels (`StatusRunning` or `StatusStarting`). **Only one app can run at a time.**
5. **Set status LEDs** — `setStatusLeds(platform, LedTriggerNone)` turns off the board's status LEDs
6. **Compile & upload sketch** (if app has a sketch):
   - Creates an Arduino CLI server instance (`commands.NewArduinoCoreServer()`)
   - Loads the sketch, finds its default profile
   - Initializes the Arduino CLI (downloads platform/libraries if needed)
   - Compiles the sketch (2 parallel jobs)
   - Uploads the compiled binary to the microcontroller in RAM mode
   - Falls back to reconfiguring the micro in RAM mode and retrying if upload fails
7. **Provision Python containers** (if app has a `MainPythonFile`):
   - `provisioner.App()` generates docker-compose files:
     - Pulls the base Python container image
     - Generates `docker-compose.yml` from brick templates
     - Generates `docker-compose.override.yml` for volume mounts, device access, ports, user/group mappings
   - Launches `docker compose up -d --remove-orphans --pull missing`
   - Parses Docker pull/build progress and maps it to a 0-100% progress bar
8. **Yields 100% progress** when everything is done

### Step 5: Stream Processing (CLI layer)
The `startHandler` iterates over the stream and:
- **ProgressType** → prints `Progress[name]: X%`
- **InfoType** → prints `[INFO] message`
- **ErrorType** → calls `feedback.Fatal()` and exits

Finally prints a `startAppResult` via `feedback.PrintResult()` (respects `--format text|json`).

---

## CLI Command Flow: `app stop`

### `stopHandler()` → `orchestrator.StopApp()` → `stopAppWithCmd(ctx, docker, platform, app, "stop")`

1. **Set status LEDs** — Restores default LED state (`LedTriggerDefault`)
2. **Stop microcontroller** (if app has a sketch):
   - Checks the app is actually the running one via `getRunningApp()`
   - Calls `platform.GetMicro().Disable()` to disable the microcontroller
3. **Stop Docker containers** (if app has Python):
   - Runs `docker compose -f <compose-file> stop --timeout=10`
   - Streams stdout/stderr back through the callback writer
4. **Yields 100% progress**

---

## CLI Command Flow: `app destroy`

### `destroyHandler()` → `orchestrator.StopAndDestroyApp()`

Two-phase operation:
1. **Stop with "down"** — `stopAppWithCmd(ctx, docker, platform, app, "down")` — runs `docker compose down --volumes --remove-orphans` instead of just `stop`, which removes containers, networks, and volumes
2. **Clean cache files** — `cleanAppCacheFiles(app)` removes provisioning state and build artifacts

---

## CLI Command Flow: `app restart`

### `restartHandler()` → `orchestrator.RestartApp()`

1. Check if any app is running
2. If a *different* app is running → error
3. If the *same* app is running → `StopApp()` first
4. Then `StartApp()` — full start sequence

---

## CLI Command Flow: `app new` (create)

### `createHandler()` → `orchestrator.CreateApp()` or `orchestrator.CloneApp()`

- **New app**: Creates directory structure, initializes descriptor, optionally creates sketch scaffold
- **Clone** (with `--from`): Copies an existing app to a new location with a new name

---

## Daemon Mode: `daemon`

### `NewDaemonCmd()` → `httpHandler()`

When `arduino-app-cli daemon` is invoked:

1. **Stop all Arduino containers** — `stopArduinoContainers()` cleans up any leftover containers from previous runs
2. **Start default app** (in background goroutine):
   - `orchestrator.StartDefaultApp()` checks if a default app is configured
   - If set and not already running, starts it via `StartApp()`
3. **Launch HTTP server**:
   - Creates `api.NewHTTPRouter()` with all service dependencies injected
   - Wraps with CORS middleware (allows Wails desktop app and localhost origins)
   - Wraps with panic recovery middleware
   - Listens on `127.0.0.1:8080` (configurable via `--port`)
   - Blocks until context cancellation (SIGINT)
   - Gracefully shuts down with 30s timeout

### REST API Routes (all under `/v1/`)

| Method | Path | Description |
|--------|------|-------------|
| POST | `/v1/apps/{appID}/start` | Start an app |
| POST | `/v1/apps/{appID}/stop` | Stop an app |
| DELETE | `/v1/apps/{appID}` | Destroy an app |
| POST | `/v1/apps` | Create a new app |
| POST | `/v1/apps/{appID}/clone` | Clone an app |
| GET | `/v1/apps` | List all apps |
| GET | `/v1/apps/{appID}` | App details |
| PATCH | `/v1/apps/{appID}` | Edit app metadata |
| GET | `/v1/apps/{appID}/logs` | Stream app logs |
| GET | `/v1/apps/events` | SSE stream of app status |
| GET/PUT/DELETE | `/v1/apps/{appID}/bricks/{brickID}` | Manage brick instances |
| GET/PUT/DELETE | `/v1/apps/{appID}/sketch/libraries/{libRef}` | Manage sketch libraries |
| GET | `/v1/bricks` | List available bricks |
| GET | `/v1/models` | List ML models |
| PUT | `/v1/models/ei/projects/{projectID}` | Install Edge Impulse model |
| GET/PUT/DELETE | `/v1/properties/{key}` | System properties |
| GET/PUT | `/v1/system/update/*` | System update management |
| GET | `/v1/monitor/ws` | WebSocket serial monitor |
| GET | `/v1/libraries` | List Arduino libraries |

The HTTP handlers call the same orchestrator functions as the CLI commands.

---

## Service Locator (Dependency Injection)

**File:** `cmd/arduino-app-cli/internal/servicelocator/servicelocator.go`

All dependencies are **lazy singletons** using `sync.OnceValue`:

```
Init(cfg) → stores globalConfig
                                        ┌─ GetDockerClient ──→ Docker CLI (docker.sock)
GetProvisioner ─────────────────────────┤
                                        └─ globalConfig
GetBricksIndex ─→ bricksindex.Load(assets)
GetModelsIndex ─→ modelsindex.Load(assets, customModelsDir)
GetStaticStore ─→ store.NewStaticStore(assetsDir/pythonTag)
GetBrickService ─→ bricks.NewService(models, bricks, store)
GetAppIDProvider ─→ app.NewAppIDProvider(cfg)
GetPlatform ─→ platform.GetPlatform() (hardware detection)
```

The first call to any getter initializes that dependency (and its transitive deps). Subsequent calls return the cached singleton.

---

## The App Model

**File:** `internal/orchestrator/app/app.go`

```go
type ArduinoApp struct {
    Name            string
    MainPythonFile  *paths.Path      // nil if no Python component
    mainSketchPath  *paths.Path      // nil if no Arduino sketch
    FullPath        *paths.Path      // absolute path on disk
    Descriptor      descriptor.Descriptor  // app.yaml: bricks, models, metadata
}
```

An app can have:
- **A Python component** (`MainPythonFile`) — runs in Docker containers via docker-compose
- **An Arduino sketch** (`mainSketchPath`) — compiled and uploaded to the microcontroller
- **Both** — the sketch runs on the micro while Python containers run alongside
- **Bricks** — modular components (ML models, sensors, actuators) defined in the descriptor

---

## Streaming Pattern

The orchestrator uses Go 1.23+ iterators (`iter.Seq[StreamMessage]`) for all long-running operations:

```go
type StreamMessage struct {
    data     string
    error    error
    progress *Progress  // {Name string, Progress float32}
}
```

Three message types flow through the stream:
- **InfoType** — status updates ("Starting app", "python provisioning")
- **ProgressType** — percentage progress (0-100%)
- **ErrorType** — fatal errors that halt the operation

CLI handlers consume the stream and format output. HTTP handlers can convert it to SSE (Server-Sent Events).

---

## Provisioning Flow

**File:** `internal/orchestrator/provision.go`

When starting an app with a Python component, `Provision.App()`:

1. Pulls the base Python container image
2. Reads brick compose templates from the bricks index
3. Generates `docker-compose.yml` with services for each brick
4. Generates `docker-compose.override.yml` with:
   - Volume mounts (app files, shared data)
   - Device passthrough (USB, serial ports, GPUs)
   - Port mappings
   - User/group mappings (runs as current user, not root)
   - Environment variables (model paths, brick configs)
5. Replaces Docker macros in compose templates (e.g., `${APP_HOME}`)

---

## Platform Abstraction

**File:** `internal/platform/`

`platform.GetPlatform()` detects the hardware platform and returns an interface for:
- **Microcontroller control** — `GetMicro().Disable()`, RAM mode configuration
- **LED control** — Status LEDs on the board
- **FQBN** — Fully Qualified Board Name for Arduino CLI compilation
- **Board-specific paths and capabilities**

Supported transports in `pkg/board/remote/`: ADB, SSH, Local.

---

## Key Design Decisions

1. **Single app at a time** — Only one app can run simultaneously. `StartApp` checks for running apps and errors if one exists.
2. **Streaming over channels** — Uses `iter.Seq` iterators instead of channels for type-safe, pull-based progress streaming.
3. **Lazy DI** — Service locator with `sync.OnceValue` avoids eager initialization of heavy dependencies (Docker client, index loading).
4. **Dual interface** — Same orchestrator code serves both CLI and HTTP, eliminating logic duplication.
5. **Compose-based containers** — Apps don't use Docker SDK directly for containers; instead they generate compose files and shell out to `docker compose`, enabling complex multi-service apps.
