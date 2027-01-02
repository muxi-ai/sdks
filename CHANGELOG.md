# Changelog

All notable changes to the MUXI SDKs will be documented in this file.
Changes apply to all 12 SDKs (Go, Python, TypeScript, Ruby, PHP, C#, Java, Kotlin, Swift, Dart, Rust, C++) unless noted otherwise.

## [1.20270102.0] - 2027-01-02

Released for Java and Kotlin only.

### Changed
- Java SDK only: the license is now Apache 2.0. The package declared MIT by mistake.

### Security
- Java and Kotlin SDKs: updated OkHttp to 4.12.1 (Java) and 5.5.1 (Kotlin). These versions reject the compromised intermediate certificates from CVE-2026-111943.

## [1.20261227.0] - 2026-12-27

Released for Python, TypeScript, Go, C#, Kotlin, Dart, PHP, Ruby, Rust and Swift. Java and C++ are not part of this release.

### Changed
- The license is now Apache 2.0. The packages declared MIT by mistake.
- Kotlin SDK only: OkHttp 5.5.0 and Kotlin 2.4.20.
- Rust SDK only: `reqwest` 0.12, with rustls instead of native-tls, so OpenSSL is no longer needed.

### Security
- Rust SDK only: the lockfile no longer has known vulnerable packages. This includes `h2` 0.3, which came in through `reqwest` 0.11.
- Updated the GitHub Actions and test tools used to build and publish the SDKs.

## [1.20260713.0] - 2026-07-13

### Added
- UI widget support (Response Envelope UI) across all 12 SDKs: chat streams now surface the `event: ui` frame delivered before `event: done`. Go exposes typed `UIWidget`/`UIOption` on `ChatChunk.UI` and TypeScript exports `UIWidget`/`UIOption` interfaces (chunks yield `{ type: "ui", ui: [...] }`); the frame-based SDKs (Python, Ruby, PHP, C#, Java, Kotlin, Swift, Dart, Rust, C++) add an idiomatic `parse_ui_widgets`/`parseUiWidgets` helper that extracts the widgets array from a ui frame and returns empty for other or malformed frames. Unknown widget types pass through untouched (progressive enhancement).
- Envelope `request.idempotency_key` echo is now surfaced on unwrapped responses as `idempotency_key` across all 12 SDKs (Go already exposed it via `RequestInfo.IdempotencyKey`).

### Changed
- All 12 SDK version sources reset to `1.0.0` to start the 1.x release train (release CI derives the next ScalVer from the current major).

## [0.20260408.0] - 2026-04-08

## [0.20260514.0] - 2026-05-14

### Fixed
- Go SDK only: moved the Go module root from `go/src` to `go/` so `go get github.com/muxi-ai/muxi-go@latest` and `import "github.com/muxi-ai/muxi-go"` work with standard Go module layout.
- Go SDK only: updated Go CI, RC, and release workflows to use the repository root for `go.sum`, `.version`, unit tests, and integration tests.

### Fixed
- Made chat and audio-chat SSE parsing heartbeat-aware across all SDKs so `: keepalive` comments no longer cause false idle failures.
- Updated SSE handling to parse full event blocks, including multi-line `data:` payloads and event-only frames such as `event: done`.
- Surfaced route-level `event: error` frames as SDK errors instead of dropping them silently.
- Improved runtime chunk compatibility by preserving non-text chat stream event types such as `progress`, `thinking`, `planning`, and `tool_call`.
- Added SDK-specific regression tests covering keepalives, completion handling, route-level errors, and tolerant parsing of new chunk shapes.

## [0.20260324.0] - 2026-03-24

### Added
- `updateSchedulerJob` — update a scheduled job's message, schedule, or title (PUT `/scheduler/jobs/{job_id}`)
- `pauseSchedulerJob` — pause an active scheduled job (POST `/scheduler/jobs/{job_id}/pause`)
- `resumeSchedulerJob` — resume a paused scheduled job (POST `/scheduler/jobs/{job_id}/resume`)
