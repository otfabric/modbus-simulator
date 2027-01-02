# modbus-simulator Releases

## v1.6.13

**Date:** 2027-01-02
**Previous release:** v1.6.12

No feature is added or changed. Nothing changes on the wire.

### Changed

- Built on go-modbus v1.35.4 (was v1.35.2) (go-modbus RELEASE.md, v1.35.3..v1.35.4). v1.35.4 changes only the `rtu://` server, and the simulator serves `tcp://` and `tcp+tls://` only, so it behaves as before.

---

## v1.6.12

**Date:** 2027-01-01
**Previous release:** v1.6.11

No feature is added or changed. Nothing changes on the wire.

### Changed

- Built on go-modbus v1.35.2 (was v1.35.0) (go-modbus RELEASE.md, v1.35.1..v1.35.2). The simulator's code is unchanged and its tests pass with the race detector. v1.35.2 fixes a case of `Client.Close`, which the simulator, a server, does not use, and no longer formats debug log entries that nobody receives.

---

## v1.6.11

**Date:** 2026-12-12
**Previous release:** v1.6.10

No feature is added or changed. Nothing changes on the wire.

### Changed

- Built on go-modbus v1.35.0 (was v1.34.1) (go-modbus RELEASE.md, v1.35.0). The simulator's code is unchanged and its tests pass with the race detector. It builds its listen URL itself, `tcp://` or `tcp+tls://` (a scheme given in `--listen` is replaced), so the server framings v1.35.0 adds (`udp://`, `ascii://`, `rtuovertcp://`, `rtuoverudp://`, `asciiovertcp://`) and its changes to the `rtu://` server are not reachable from it.

---

## v1.6.10

**Date:** 2026-12-12
**Previous release:** v1.6.9

No feature is added or changed. Nothing changes on the wire.

### Changed

- Built on go-modbus v1.34.1 (was v1.32.0) (go-modbus RELEASE.md, v1.33.0..v1.34.1). The simulator's code is unchanged and its tests pass with the race detector. It listens on `tcp://` or `tcp+tls://` URLs it builds itself, so go-modbus's new `rtu://` server is not reachable from it; it sets no `TLSHandshakeTimeout`, so the 10-minute cap of v1.33.0 does not apply, and no metrics of the accept loop. With debug logging, the warning of a refused connection or a failed accept is written by a goroutine of its own, and the line that counts dropped log entries reads "N log entries of the accept loop … were not written" (v1.34.0).

---

## v1.6.9

**Date:** 2026-12-12
**Previous release:** v1.6.8

No feature is added or changed.

### Changed

- Built on go-serial v0.7.0 (was v0.5.0) (go-serial RELEASE.md, v0.6.0 and v0.7.0). This reaches the serial Modbus transports (RTU, ASCII), through go-modbus. Both go-serial releases are additive and go-modbus opens the port with go-serial's defaults (no flow control), so a serial link behaves as before. On Linux, opening the port also reads the driver's error counters once (`TIOCGICOUNT`), ignoring a port that keeps none.

---

## v1.6.8

**Date:** 2026-12-05
**Previous release:** v1.6.7

No feature is added or changed. Nothing changes on the wire.

### Changed

- Built on go-modbus v1.32.0 (was v1.31.0) (go-modbus RELEASE.md, v1.32.0). The simulator's code is unchanged and its tests pass with the race detector. It sets no `AllowClient`, `Authorizer`, `ConnectionAuthorizer` or `ConfigureTLS` (its TLS material is `TLSServerCert` and `TLSClientCAs`), so the bounded decision hooks and the refusal of a TLS `Rand` do not apply; it leaves `StopTimeout` at its default and shuts the server down from its own goroutine, not from a handler, so its shutdown bound is unchanged.

---

## v1.6.7

**Date:** 2026-12-05
**Previous release:** v1.6.6

No feature is added or changed. Nothing changes on the wire.

### Changed

- Built on go-modbus v1.31.0 (was v1.25.0) (go-modbus RELEASE.md, v1.26.0..v1.31.0). The simulator's code is unchanged and its tests pass with the race detector. Its shutdown gives the control API and the Modbus server 10 s in all and checks for `context.DeadlineExceeded`; the new default `ServerConfig.StopTimeout` (v1.31.0) is also 10 s, so its shutdown bound is unchanged. With debug logging, the server's log lines of the accept loop are written by a goroutine of the server after the connection was refused (v1.26.0), and those of a connection's reader before its request is served (v1.30.0).

---

## v1.6.6

**Date:** 2026-11-30
**Previous release:** v1.6.5

No feature is added or changed.

### Changed

- Built on go-modbus v1.25.0 (was v1.24.0) (go-modbus RELEASE.md, v1.24.1..v1.25.0). go-modbus v1.25.0 adds `ConnectionID` and `RequestSeq` to the request structs a handler receives, a cause on the handler's context (`ErrServerStopped`, `ErrConnectionClosed`, `ErrConnectionEnded`) and `DecisionEnded`; its fix concerns a connection closed with `Server.CloseConnection` before it was served. The simulator reads none of the new fields, still tests only `ctx.Err()` (which is `context.Canceled` in every case, as before) and does not call `CloseConnection`, so its answers, its trace and its shutdown are unchanged, and nothing changes on the wire.

---

## v1.6.5

**Date:** 2026-11-30
**Previous release:** v1.6.4

No feature is added or changed.

### Changed

- Built on go-modbus v1.24.0 (was v1.23.0) (go-modbus RELEASE.md, v1.23.1..v1.24.0). For the simulator this means: when `run` shuts down (signal, or the end of the run), a request that the server had already read from a connection but not yet passed to the device is no longer handled, so it is neither answered nor traced; up to v1.6.4 the next such request on a connection could still be handled and traced during shutdown. A request already being handled is finished and traced as before, within the shutdown timeout. A handler that ended its goroutine with `runtime.Goexit` would now have its connection closed and its `--max-clients` slot released; the simulator's handler does not do that. Request and connection authorizers, `Server.CloseConnection`, `ConfigureTLS` and the metrics extensions are opt-in and not used, and nothing changes on the wire.
- The Release workflow calls `go-binary-release.yml` of otfabric/.github v3.9.0 (was v3.8.0), which refuses release notes marked as a draft.

---

## v1.6.4

**Date:** 2026-11-23
**Previous release:** v1.6.3

No feature is added or changed.

### Changed

- Built on go-modbus v1.23.0 (was v1.17.0) (go-modbus RELEASE.md, v1.18.0..v1.23.0). For the simulator this means: a request whose length does not match its function code (for example an FC03 request with bytes after the quantity, or an FC16 request with more data than its byte count) is answered with exception 3 and the connection then closed, where it was closed without an answer; a request whose function code has the exception bit set (`0x80`..`0xFF`) is not answered and the connection kept, where it was answered with exception 1. Neither request reaches the device, so neither is traced, as before. FC43 is not affected: the simulator advertises conformity level 0x83 and `validate` already refuses duplicate object ids and values above 244 bytes. TLS client roles are not read, and the new connection limits, authorization (including v1.23.0's connection authorizer) and metrics are opt-in and not used. The RTU fix of v1.23.0 is on the client side and does not apply to this TCP server.

### Tests

- The chaos test's random PDU action expects a request with the exception bit set in its function code to go unanswered, with the connection kept: a read sent behind it on the same connection must get the first response. It expected an answer or a closed connection, and failed on the new library behaviour.

---

## v1.6.3

**Date:** 2026-11-17
**Previous release:** v1.6.2

No feature is added.

### Changed

- **The control API's request header limit is 16 KiB** (Go's `MaxHeaderBytes`, to which `net/http` adds 4 KiB); a larger header is answered with `431`. The limit was Go's default of 1 MiB. Test scripts send a few hundred bytes. Who notices: a client that sends more than 16 KiB of headers to the control API, for example a browser with many `localhost` cookies opening `/healthz`. Way back: none in the simulator; send a smaller header (a client that adds large cookies or tokens can leave them out, the API reads neither). Approved by the maintainer on 2026-11-16.

---

## v1.6.2

**Date:** 2026-11-16
**Previous release:** v1.6.1

No feature is added or changed.

### Changed

- Built on go-modbus v1.17.0 (was v1.16.2) (go-modbus RELEASE.md, v1.17.0).

### Tests

- `TestStress_ClientLimit` fills the client limit only once the server has freed the slot of the test harness's readiness client, which it frees on that connection's own goroutine. On a slow runner the slot could still count, and one of the two clients within the limit was turned away (3 of 200 runs under load here; 0 of 200 with the change).

---

## v1.6.1

**Date:** 2026-11-16
**Previous release:** v1.6.0

No feature is added or changed.

### Changed

- Built on go-modbus v1.16.2 (was v1.16.1) and go-serial v0.5.0 (was v0.4.1) (go-modbus RELEASE.md, v1.16.2; go-serial RELEASE.md, v0.5.0).

---

## v1.6.0

**Date:** 2026-11-15
**Previous release:** v1.5.6

The trace and `/healthz` report what the simulator does, files and settings that cannot be served as written are refused, and `run` stops within a bound.

### Breaking

- **Identity values longer than 244 bytes are refused.** `validate` and `run` exit with code `3` for a fixture whose `vendorName`, `productCode`, `majorMinorRevision` or an `objects[].value` is longer than 244 bytes in UTF-8, the most one FC43 response can carry. Such a fixture was accepted before, but an FC43 read that reached the value was answered with a *Server Device Failure* exception on the wire, and traced as `ok: true`. Way back: shorten the value to at most 244 bytes.
- **FC43: an individual read of an object id that is not configured is traced as an exception.** The client received `illegal_data_address` before as now; the trace said `ok: true` and now says `ok: false`, `exceptionCode: "illegal_data_address"`. Way back: an expectation that matched such a read with `response: {"ok": true}` matches it with `response: {"ok": false, "exceptionCode": "illegal_data_address"}`.
- **A `float32` codec value beyond the float32 range is refused** (exit `3`), instead of being served as an infinity. Values that round to the largest float32, such as `3.4028235e38`, are accepted. Way back: to serve an infinity, use raw register points that hold its bits (+Inf is `0x7F800000`) in the word order the client expects.
- **An environment variable that does not parse is a usage error** (exit `2`) naming the variable: `MODBUS_SIMULATOR_MAX_CLIENTS` (a decimal that fits the platform's `uint`), `MODBUS_SIMULATOR_TRACE_RAW` and `MODBUS_SIMULATOR_TRACE_DECODED` (`true`, `false`, `1`, `0` and the other forms of Go's `strconv.ParseBool`). Such a value was replaced by the default without a word before: `MODBUS_SIMULATOR_MAX_CLIENTS=1O` meant no client limit. Way back: unset the variable or give it a valid value; a flag on the command line takes precedence over the variable, as before.
- **An expectation matcher may only name fields of the trace.** A key in `request`, `response` or `stateChange` that the trace record does not have is a validation error (exit `3`) of `assert-trace`. Such a key never matched before, so `notContains` and `count` with `equals: 0` or `atMost` passed whatever the trace held. Way back: correct the key to the field meant; an assertion that relied on never matching can be removed, with the result it had.
- **`GET /healthz` answers `503`** with `{"ok": false, "error": "trace file not written: …"}` once a trace record could not be written; `run` also prints one warning line to stderr. It answered `200` until `run` ended with exit `4`. Requests are still served. Way back: a script that only needs to know that the simulator is up can accept `503` as well as `200`.
- **The control API refuses requests with an `Origin` header** (`403`), on every path. Browsers send that header with the requests of a web page; `curl` and test scripts do not. Way back: a client outside a browser that sets `Origin` itself leaves the header out. A web page can no longer drive the control API.
- **`run` stops within 10 s.** After SIGINT or SIGTERM it waits at most 10 s for the control API and the requests in progress; when they have not finished (for example a trace write that does not return), `run` exits with code `4` and leaves the trace file unclosed, where it used to wait without end. A second signal ends the process at once; it was ignored before. Records already written are in the file: each one is flushed as it is written. Way back: send one signal and wait for `run` to end.
- **A request held across a reload is answered from the new fixture.** A request that a `delay` rule held while `POST /reload` replaced the fixture was answered with the old fixture's rules and the new fixture's state; its unit, broadcast and exception rules now come from the new fixture, and `matchedRule` names a rule of the new fixture or none (REQUIREMENTS.md, Control API: a reload takes effect between two requests). A `timeout` or `connectionClose` fault that already acted is kept. Way back: none; to keep a delayed request on the old fixture, let it finish before the reload.

### Changed

- The control API closes keep-alive connections that are idle for 30 s (they were kept for as long as the client wanted). HTTP clients open a new connection for the next request.
- SECURITY.md lists the resource limits: clients, frames, idle and TLS handshake timeouts, per-connection state, fault delays, the trace file, the control API, shutdown and the files read.

### Tests

- The shutdown test with requests in flight waits until every request is in progress, by the handler's count, and checks that each one has its trace record.
- A goroutine leak check that compares goroutines by id runs after the tests of `internal/simulator` and `cmd` and after the stress, chaos and lifecycle tests (`internal/leakcheck`).
- `make fuzz` runs every fuzz target that `go test -list` finds, and fails when it finds none.
- CI regenerates the bundled codec examples and fails when they differ from the committed files (`make generate-check`).

---

## v1.5.6

**Date:** 2026-11-15
**Previous release:** v1.5.5

No change to the application's options or output.

### Changed

- Built on go-modbus v1.16.1 (was v1.16.0) and go-serial v0.4.1 (was v0.4.0): on Windows a serial write that times out returns an error together with the bytes written, where it returned a short count without one; on Linux, macOS and the BSDs a port path that is not a character device is refused when it is opened; reads wait correctly on OpenBSD (go-serial RELEASE.md, v0.4.1). This reaches a simulator served on a serial line.

---

## v1.5.5

**Date:** 2026-11-14
**Previous release:** v1.5.4

No change to the application's options or output.

### Changed

- Built on go-modbus v1.16.0 (was v1.15.3) (go-modbus RELEASE.md, v1.16.0). For the simulator this means: application code the server calls that does not return normally (a handler, a metrics hook, the logger) is logged with its stack and handled as an error of that request instead of ending the process, and a connection refused to keep within the client limit is counted by the library's new connection metrics hook.

---

## v1.5.4

**Date:** 2026-11-14
**Previous release:** v1.5.3

No change to the application.

### Changed

- Built on go-modbus v1.15.3 (was v1.15.2): after a failed `Accept` the server waits before it tries again, a metrics hook that does not return normally is contained, an RTU request longer than a frame is refused before it is sent, and a request whose context ends while the deadline is set is not sent (go-modbus RELEASE.md, v1.15.3). The previous release named go-modbus v1.15.2 for these changes; v1.15.2 was tagged without them (it holds go-serial v0.4.0 only), so they arrive with this release.

---

## v1.5.3

**Date:** 2026-11-14
**Previous release:** v1.5.2

No change to the application.

### Changed

- Built on go-modbus v1.15.2 (was v1.15.1): after a failed `Accept` the server waits before it tries again, a metrics hook that does not return normally is contained, an RTU request longer than a frame is refused before it is sent, and a request whose context ends while the deadline is set is not sent (go-modbus RELEASE.md, v1.15.2).

---

## v1.5.2

**Date:** 2026-11-14
**Previous release:** v1.5.1

No change to commands or output.

### Changed

- Built on go-modbus v1.15.1 (was v1.15.0). The go-modbus library code is the same in both releases.
- CI: otfabric/engineering policy 1.6, the shared workflows v3.8.0, and one pull request workflow with a single required check. otfabric-policy runs in a workflow of its own (`policy.yml`) on every pull request and push to `main`.

---

## v1.5.1

**Date:** 2026-11-13
**Previous release:** v1.5.0

### Changed

- Built on go-modbus v1.15.0 (was v1.14.5). With TLS (`--tls-cert`), a new connection at `--max-clients` replaces the oldest connection still in its TLS handshake instead of being refused; connections that completed the handshake are never replaced. A TLS handshake times out after 10 s (was 30 s).

---

## v1.5.0

**Date:** 2026-11-13
**Previous release:** v1.4.0

### Changed

- The JSON Schemas are published at `https://otfabric.io/schemas/modbus-simulator/<name>-v1.json` (`fixture-v1.json`, `trace-v1.json`, `expect-v1.json`), and their `$id`, the `$schema` examples in README.md and REQUIREMENTS.md and the test fixture use that address. The previous `https://otfabric.dev/schemas/modbus-simulator/...` addresses were never served. `$schema` stays advisory: validation uses the embedded schema selected by `schemaVersion`, and a fixture whose `$schema` names the old address still validates.
- Built on go-modbus v1.14.5 and go-serial v0.3.0, which rejects out-of-range serial parameters instead of truncating them.

---

## v1.4.0

**Date:** 2026-11-05
**Previous release:** v1.3.3

### Changed

- Go 1.26 or later is required to build from source (was 1.25).
- Built on go-modbus v1.11.0: the server closes a connection whose response cannot be written in time; RTU and ASCII links drain a late answer instead of returning it for the next request; RTU variable-length reads honour the deadline; UDP drops bytes left over from a previous datagram.

---

## v1.3.3

**Date:** 2026-11-03
**Previous release:** v1.3.2

### Changed

- Built on go-modbus v1.10.6, whose codec count checks compare the full length of a slice. No other change.

---

## v1.3.2

**Date:** 2026-11-01
**Previous release:** v1.3.1

### Changed

- Dependency update, no other change. Picks up the go-modbus fix for a response that arrives during `Client.Close`.
- Built on go-modbus v1.10.5, go-serial v0.2.1.

---

## v1.3.1

**Date:** 2026-10-31
**Previous release:** v1.3.0

### Changed

- Policy 1.2: build output in `bin/` and `release/`, a per-package coverage floor, and more tests and CI. No change in behaviour.
- Built on go-modbus v1.10.3, go-serial v0.2.1.

---

## v1.3.0

**Date:** 2026-10-30
**Previous release:** v1.2.1

### Dependencies

- `go-modbus` v1.7.2 → v1.10.0.

---

## v1.2.1

**Date:** 2026-10-29
**Previous release:** v1.2.0

### Summary

Dependency update for Modbus RTU over serial lines: go-serial v0.1.8 fixes two POSIX serial I/O bugs. No command or flag changes.

### Dependencies

- go-modbus v1.4.0 → v1.7.2, go-serial v0.1.6 → v0.1.8.

### Fixes (from go-serial v0.1.8)

- `Write` no longer loses data when the serial port's output buffer is
  full. It used to return a short count with a nil error (or `n == -1`
  with `EAGAIN`); it now blocks until every byte is written.
- `Read` works when the port's file descriptor is 1024 or higher. It used
  to return a spurious `io.EOF` at once.

### Other

- go-modbus v1.4.0 → v1.7.2 also brings the go-modbus fixes of v1.4.1–v1.7.2; see go-modbus's release notes.
- Documentation: security policy with security@otfabric.io.

---

## v1.2.0

**Date:** 2026-10-13  
**Previous release:** v1.1.0

### Summary

Two things in one release.

**Robustness.** A code review and new chaos, stress and fuzz test suites exposed defects in how the simulator behaves with concurrent clients, with clients that misbehave, and with requests outside the configured range. All of them are fixed; several fixes change behaviour a user can observe and are listed under **Behaviour changes**.

**Fewer limitations.** TLS, FC22 and FC23, broadcast, a control API to reset and reload a running simulator, per-connection state and PDU bytes in the trace: see **Added**. Existing fixtures and expectation files keep working.

### Added

- **TLS listener** — `run --tls-cert server.pem --tls-key server.key --tls-client-ca ca.pem` serves Modbus/TCP Security instead of plain TCP. All three are required: clients must present a certificate that chains to the client CA. The trace records `"transport": "tcp+tls"`.
- **FC22 (mask write register) and FC23 (read/write multiple registers)** on holding registers. FC23 makes the write first and then the read, as one step; when either is not allowed nothing is written. Rule matches accept `"fc": 22` and `23`; for FC23 an `address` matches when the read or the write covers it. The trace request has `andMask`/`orMask` for FC22 and `writeAddress`/`values` next to `address`/`quantity` for FC23. Two new example fixtures.
- **Broadcast** — a fixture with `"broadcast": true` treats unit `0` as the broadcast address: a write (FC 5, 6, 15, 16, 22) is executed by every device that can take it and **no response is sent**; any other request to unit 0 is ignored. The trace has one record with `"unitId": 0`, `"response": {"ok": true, "noResponse": true}` and a `unitId` on each state change. Off by default, where unit 0 stays an unknown unit.
- **Control API** — `run --control 127.0.0.1:5021` serves `POST /reset`, `POST /reset?unit=N`, `POST /reload` and `GET /healthz` over HTTP, so a test suite can start the simulator once and reset or reload it between cases. A fixture that is not valid is refused and the simulator carries on unchanged. No authentication: use a loopback address. These replace the deferred `resetViaControl` and `reloadFixture` state modes.
- **Real `timeout` and `connectionClose` faults** — see the behaviour changes.
- **PDU bytes in the trace** — `run --trace-raw` adds `"raw": {"request": "<hex>", "response": "<hex>"}` to each record. The PDUs are encoded from the decoded request and the returned response, not captured from the wire.

### Behaviour changes

- **`timeout` and `connectionClose` faults do what their names say.** A `timeout` rule leaves the request unanswered and keeps the connection open, so the client runs into its own timeout; a `connectionClose` rule closes the connection without a response. Both used to be answered with a *Server Device Failure* exception, which never exercised a client's timeout or reconnect handling. The trace is unchanged (`ok: false`, `fault`).
- **`stateMode: resetOnConnection` gives every connection a state of its own.** Each connection works on its own copy of the fixture values, discarded when it disconnects. It used to reset one shared state whenever a client sent its first request, which wiped the work of a client that was in the middle of a session, and a reconnect from the same address and port was taken for the old connection. A client now never sees another client's writes on such a device.

- **The trace is written in `seq` order, and that is the order in which requests took effect.** With concurrent clients, lines could appear in the file out of `seq` order, and neither order was guaranteed to match the order of the writes on the state. A state operation, its `seq` and its trace record are now one step, so `ordered` and `exact` assertions see the real history.
- **Every trace record is flushed as it is written.** The trace can be read while `run` is still serving, and survives an abrupt stop. Records used to stay in a buffer until shutdown.
- **A trace record that cannot be written is an error.** `run` exits with code `4` ("write trace file") when it stops; write errors used to be dropped silently.
- **`--max-clients 0` means no limit**, as documented. It was passed to go-modbus as is, where `0` selects the default of 10 clients, so the 11th client was disconnected.
- **An unknown `--format` is a usage error (exit `2`) for every command**, reported before any work is done. `validate` and `assert-trace` used to do the work first and then exit `10`.
- **The trace schema accepts `unitId` `0–255`** (was `1–247`). A request to a unit that no fixture can configure, such as 0 or 255, was answered correctly with `illegal_function`, but its trace record was rejected by the trace schema, so `assert-trace` refused the whole file. Fixtures still accept `1–247` only.
- **A read that runs past address 65535 is `illegal_data_address` under every `unknownAddress` policy.** With `zeroForReads` the store answered with zeroes. go-modbus already refuses such a request on the wire, so this was reachable only through the handler.

### Fixed

- **Client addresses were remembered forever** under `resetOnConnection`, one entry per connection ever made.
- **`uint64` codec values above 9223372036854775807 were rejected.** The full range up to 18446744073709551615 is accepted.
- **`make clean` deleted every `*.json` file in the repository root**, including fixtures and expectation files created by following the README.
- A missing `match` in an expectation evaluated through the Go API caused a nil dereference; it is now a failed assertion.

### Dependencies

- `github.com/otfabric/go-modbus` v1.1.0 → v1.4.0. v1.3.0 brings server fixes that apply here: a `delay` fault longer than the idle timeout no longer loses its response, and a handler is cancelled when its client disconnects. v1.4.0 adds `ErrNoResponse`, which broadcast needs.
- `github.com/santhosh-tekuri/jsonschema/v6` v6.0.2 → v6.0.3, `github.com/stretchr/testify` v1.11.1 → v1.12.1, `github.com/otfabric/go-serial` v0.1.3 → v0.1.6.
- `golang.org/x/text` v0.14.0 → v0.41.0, the newest release that builds with Go 1.25.

### Tests

- **Stress suite** (`stress_test.go`): parallel clients that check every answer against a model of their own registers while contending for a shared block, the handler called from many goroutines, connection churn, the client limit, and shutdown with requests in flight.
- **Chaos suite** (`chaos_test.go`): misbehaving raw TCP clients (garbage, truncated and oversized frames, random PDUs, illegal quantities, slow loris, pipelining, half-closed and abandoned connections) next to well-behaved ones, which must not notice.
- **Fuzz targets** (`fuzz_test.go`): fixtures, expectation files and arbitrary request sequences, including broadcasts.
- **Feature tests** (`features_test.go`): FC22 and FC23, broadcast in the handler and over TCP, isolation of `resetOnConnection` clients, `timeout` and `connectionClose` faults on the wire for every function code, the control API, a TLS round trip with certificates generated at run time, and the PDU encoding.
- After each run the trace must be valid against its schema, numbered `1, 2, 3, …` in file order, and replay as a sequential history of the fixture. **`make soak`** loops the chaos and stress suites (`SOAKTIME`, 2m by default) and **`make fuzz`** runs the fuzz targets (`FUZZTIME`, 30s each); a failing run logs its seed, and `MODBUS_SIMULATOR_TEST_SEED=<seed>` replays it.
- The command line (`cmd/`) is covered by tests for every command and exit code, and CI now runs them.

### Documentation

- README: badges corrected (the retired Go Report Card badge removed, Code Coverage and Go Reference added), install from release binaries, sections on state, reset and reload, broadcast, TLS and limitations, and the chaos, stress and fuzz tests.
- REQUIREMENTS.md: a table of the earlier decisions this release revises, the new features, the `codecs list` command and `--trace-decoded` flag, the `seq` ordering guarantee, `matchedRule` absent rather than `null`, and what `timeout` and `connectionClose` faults do on the wire.

### Install

```bash
go install github.com/otfabric/modbus-simulator@v1.2.0
```

Or download a pre-built binary from [GitHub Releases](https://github.com/otfabric/modbus-simulator/releases/tag/v1.2.0).

Requires Go 1.25+ when building from source.

### Breaking changes

None for fixtures, expectation files and traces: every v1.1.0 fixture and expectation file is valid, and so is a trace written by v1.1.0. What can affect an existing setup:

- A test that expected a *Server Device Failure* exception from a `timeout` or `connectionClose` rule: the client now gets no answer, or a closed connection.
- A test that relied on one client's connection resetting the state another client sees on a `resetOnConnection` device: see the first behaviour change.
- Scripts that relied on exit code `10` for an unknown `--format`, or on `--max-clients 0` limiting clients to 10.
- The trace schema types `raw` as an object (it was a string that was never written).

### Known limitations

- No RTU/serial server; the listener is TCP, plain or with TLS.
- Codec fields are register areas only (no coil/bit codecs). Trace `decoded[]` entries are omitted when a request only partially overlaps a multi-register codec field.
- `--trace-raw` PDUs are re-encoded rather than captured; the response of FC43 is not included.
- Control API actions are not written to the trace.

---

## v1.1.0

**Date:** 2026-07-06  
**Previous release:** v1.0.0

### Summary

Codec-aware fixtures: write typed values in JSON instead of hand-encoding Modbus registers. Still `modbus-simulator.fixture.v1` — raw uint16/bool points remain fully supported.

- **Codec register fields** — optional `codec` (go-modbus stable ID) and typed `value` on holding/input register points. Register span is derived from the codec; values are encoded to wire registers at load time.
- **Two-tier validation** — JSON Schema (`oneOf` raw vs codec point) plus semantic checks: codec registry lookup, value coercion, encode/decode round-trip, non-overlapping address spans.
- **`codecs list`** — discover available codec IDs and metadata (`--family`, `--format json`). Wraps `github.com/otfabric/go-modbus/codec`.
- **`run --trace-decoded`** — optional `decoded[]` overlay on trace records when codec fields are fully contained in the request window.
- **Examples** — nineteen fixtures in [`examples/`](./examples/): ten function-code fixtures plus nine codec **bundles** (one per go-modbus codec family: integer, float, text, bcd, bytes, decimal_limb, time, network, hardware_address). Together they cover every stable ID from `codecs list` (195 codecs) with non-overlapping addresses and round-trip-validated sample values. Regenerate bundles with `make generate-codec-examples` (`tools/generate-codec-examples`). TCP integration tests exercise each fixture; `TestExamples_AllCodecsHaveExample` guards full codec coverage.

### Fixture codec example

```json
{
  "schemaVersion": "modbus-simulator.fixture.v1",
  "devices": [{
    "unitId": 1,
    "state": {
      "holdingRegisters": [
        { "address": 10, "codec": "float32/layout:4321", "value": 230.5, "name": "voltage" }
      ]
    }
  }]
}
```

Run `modbus-simulator codecs list` for all stable IDs. See [go-modbus CODECS.md](https://github.com/otfabric/go-modbus/blob/main/CODECS.md) for layout and value-kind details.

### Example fixtures (v1.1.0)

| Fixture | Family | Codecs |
|---------|--------|--------|
| `codec-integers.json` | integer | 29 |
| `codec-floats.json` | float | 8 |
| `codec-text.json` | text | 60 |
| `codec-bcd.json` | bcd | 48 |
| `codec-bytes.json` | bytes | 26 |
| `codec-decimal-limb.json` | decimal_limb | 12 |
| `codec-datetime.json` | time | 8 |
| `codec-network.json` | network | 2 |
| `codec-hardware.json` | hardware_address | 2 |

Function-code fixtures (`fc01`–`fc43`, `all-function-codes.json`) are unchanged from v1.0.0.

### Install

```bash
go install github.com/otfabric/modbus-simulator@v1.1.0
```

Or download a pre-built binary from [GitHub Releases](https://github.com/otfabric/modbus-simulator/releases/tag/v1.1.0).

Requires Go 1.25+ when building from source. Depends on `github.com/otfabric/go-modbus` v1.1.0+ for the codec registry.

### Breaking changes

None. Existing v1 fixtures with raw integer register values validate and run unchanged.

### Known limitations

Unchanged from v1.0.0 unless noted:

- TCP only; RTU/serial server and TCP+TLS listen are deferred.
- `timeout` and `connectionClose` fault rules are recorded in traces but approximated on the wire.
- `resetViaControl` and `reloadFixture` state modes are deferred.
- Codec fields are register areas only (no coil/bit codecs). FC16 writes need not align to codec field boundaries; traces still emit per-register `stateChanges`.
- Trace `decoded[]` entries are omitted when a request only partially overlaps a multi-register codec field.

---

## v1.0.0

**Date:** 2026-07-05  
**Previous release:** none

### Summary

First release of the Modbus TCP device simulator for gateway integration and CI testing.

- **Fixture-driven simulation** — `modbus-simulator.fixture.v1` JSON defines one or more devices (coils, discrete inputs, holding/input registers, FC43 identity, exception/fault rules).
- **Stateful runtime** — writes persist in memory; optional `resetOnConnection` per device.
- **JSONL traces** — `run --trace` records `modbus-simulator.trace.v1` logs with deterministic `seq`, responses, and `stateChanges`.
- **CI assertions** — `assert-trace` evaluates `modbus-simulator.expect.v1` files (`contains`, `notContains`, `count`, `ordered`, `exact`).
- **CLI** — `validate`, `run`, `assert-trace`, `version`, and shell `completion`.
- **Schemas** — canonical JSON Schemas in [`schemas/`](./schemas/) (`fixture-v1.json`, `trace-v1.json`, `expect-v1.json`), embedded in the binary for offline validation.
- **Examples** — ten ready-to-run fixtures in [`examples/`](./examples/) (one per supported FC plus an all-in-one fixture), each covered by TCP integration tests.
- **License** — MIT ([LICENSE](./LICENSE)).

### Install

Download the binary for your platform from [GitHub Releases](https://github.com/otfabric/modbus-simulator/releases/tag/v1.0.0), or:

```bash
go install github.com/otfabric/modbus-simulator@v1.0.0
```

Requires Go 1.25+ when building from source.

Pre-built binaries are published for `linux/amd64`, `linux/arm64`, `linux/arm/v7`, `darwin/amd64`, `darwin/arm64`, `windows/amd64`, and `windows/arm64`.

### Breaking changes

None (initial release).

### Known limitations (v1)

- TCP only; RTU/serial server and TCP+TLS listen are deferred.
- `timeout` and `connectionClose` fault rules are recorded in traces but approximated on the wire (go-modbus handler constraints).
- `resetViaControl` and `reloadFixture` state modes are deferred.
- Register values in fixtures were raw unsigned integers only (no typed codecs — added in v1.1.0).
