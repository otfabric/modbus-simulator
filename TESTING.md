# Testing

No devices or external services are needed: tests start the simulator in-process on a local port. The test code is in `internal/simulator` and `cmd`; `internal/leakcheck` is the goroutine leak check they share.

## Tiers

| Tier | Command | What | In CI |
|---|---|---|---|
| Unit, integration, e2e, short chaos and stress, with race | `make test` | All tests, every fixture in `examples/` included | yes |
| Coverage | `make coverage` writes `coverage.out`; `make cover` opens it | The Makefile target has no threshold | gate in CI |
| Fuzz | `make fuzz` (`FUZZTIME`, default 30s per target) | Every `Fuzz` target that `go test -list '^Fuzz'` finds in a package of the module (today `FuzzValidateFixture`, `FuzzExpectation`, `FuzzHandlerRequests`); fails when it finds none | yes, `fuzz-time: 10s` |
| Soak | `make soak` (`SOAKTIME`, default 2m) | Loops `TestChaos_*` and `TestStress_*` under the race detector | no |
| Vulnerabilities | `make vuln` | govulncheck | yes |
| Generated examples | `make generate-check` | Regenerates the codec fixtures in `examples/` and fails when they differ from the committed files | yes, job `Generated codec examples` |

`make check` runs fmt, lint, lint-ci, vet, test and the per-package coverage floor. CI calls the shared `go-ci` workflow on Go 1.26 and 1.27 (`.github/workflows/ci.yml`), and runs the per-package coverage floor and `make generate-check` as jobs of their own.

## Coverage policy

CI enforces `coverage-min: 85` over the module and, through `make coverage-pkg-check`, `COVER_PKG_MIN` (85) per package. `tools/` and example paths are excluded through `test-exclude-regex` in `.github/workflows/ci.yml`: the generator is not part of the binary. `cmd/` has tests and is included.

## What the suites check

`README.md`, Chaos, stress and fuzz tests, describes these suites. After each run the trace must be schema-valid, numbered `1, 2, 3, …` in file order, and replay as a sequential history. `TestExamples_AllFixturesHaveIntegrationCase` requires an integration case for every example fixture, and `TestExamples_AllCodecsHaveExample` an example for every codec.

Goroutine leaks: `TestMain` of `internal/simulator` and of `cmd` compares the goroutines running after all tests with those before them and fails the package, with the stack of each one, when one is left (`internal/leakcheck`; not while fuzzing). The stress, chaos and lifecycle tests also check after each test. Lifecycle and shutdown tests wait for events (a hook when `Run` serves, the handler's count of requests in progress), not for time.

## Callback isolation matrix (C1 to C12)

The callback regression rows C1 to C12 (otfabric/engineering `standards/concurrency.md`, policy 1.8, CONC-R01 and CONC-R02) cover application code: code that a component does not own and runs under its own locks or from its own goroutines. The simulator has no such boundary. It is one binary whose packages are all under `cmd/` and `internal/`, so no other module supplies code to it; it loads no plugin, script or hook, and a fixture is data (JSON validated against `schemas/`), not code. `OnTraceError` is set only by `Run`, to a function of its own that writes one progress line (`internal/simulator/server.go`).

The other direction is go-modbus's boundary, not the simulator's: `Handler` is the application code that go-modbus calls on each connection's goroutine, and the logger is go-modbus's `NopLogger` or `NewStdLogger` with `--debug`. What go-modbus holds when it calls them is covered by its policy 1.8 review (otfabric/engineering `audit/reviews/policy-1.8/go-modbus.md`). The simulator's side of that contract: the handler takes only its own `commitMu` and `Store.mu` and calls nothing of go-modbus back; a `delay` or `timeout` fault waits on the connection's context (`sleepCtx`), and `Run` waits at most 10 s for the requests in progress (`TestRun_ShutdownIsBounded`, `TestStress_ShutdownWithRequestsInFlight`). The TLS server uses a static certificate and client CA (`loadTLS`), with no TLS callback.

The trace file is the run's ordered record, written under `commitMu` so that `seq` follows the order in which requests took effect (`ARCHITECTURE.md`, Concurrency and ownership). A trace path whose writes block (a FIFO nobody reads) therefore holds every request: backpressure by design, not application code. A write error is sticky, reported once, and requests go on untraced (`TestRun_TraceWriteFailureIsReported`).

| Row | Reason it does not apply |
|---|---|
| C1 A callback blocks indefinitely | n/a: no code the simulator does not own runs on its goroutines or under its locks |
| C2 A callback re-enters the API that called it | n/a: no callback of the simulator's |
| C3 A callback calls another API of the library | n/a: no callback, so no lock order to invert |
| C4 A callback calls `Close` | n/a: no callback |
| C5 Every execution reservation is occupied | n/a: no execution reservation for code the simulator does not own; the client limit is go-modbus's `MaxClients` (`TestStress_ClientLimit`) |
| C6 Timeouts repeat under sustained load | n/a: no callback runs under a timeout of the simulator's |
| C7 A result arrives after its deadline, session end or `Close` | n/a: the simulator applies no result of code it does not own |
| C8 An observer or event consumer blocks or fails during a state change | n/a: no observer or event consumer; a failing trace file is the simulator's own output, reported as above |
| C9 A store commits and then fails or stops responding | n/a: no application-supplied store; device state is in memory |
| C10 A callback panics or calls `runtime.Goexit` during a concurrent mutation | n/a: no code the simulator does not own runs under its locks |
| C11 Shutdown while a callback is abandoned | n/a: no callback of the simulator's to abandon; `Run`'s shutdown is bounded (`TestRun_ShutdownIsBounded`) |
| C12 No callback is configured | n/a: nothing can be configured from outside the module |

## Replaying a failure

- Randomized tests log their seed; replay one with `MODBUS_SIMULATOR_TEST_SEED=<seed>`.
- Fuzz: a failing input lands in `internal/simulator/testdata/fuzz/<target>/`. Commit it with the fix: `make test` replays that corpus.

## When CI runs

| Event | Workflow | What runs |
|---|---|---|
| Pull request | `pr.yml` | `policy.yml` (otfabric-policy) always; `ci.yml` unless every changed file is documentation; then `OT Fabric Required Checks` |
| Push to a branch | none | nothing; dispatch `ci.yml` to test a branch without a pull request |
| Push to `main` | `policy.yml` | the light checks; the merged commit was tested as the pull request's merge commit |
| Release | `release.yml` | the release workflow tests the release commit again |

Documentation means an added or modified `*.md` file outside `.github/`, `testdata/` and `vendor/`, other than `AGENTS.md` and `CLAUDE.md`. A deleted or renamed document, or any other file, runs everything. `OT Fabric Required Checks` fails unless every job that applies succeeded; its summary lists them.
