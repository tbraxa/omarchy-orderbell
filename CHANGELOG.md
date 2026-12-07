# Changelog

All notable changes to OrderBell are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.5] - 2026-12-07

### Fixed

- Qualify Omarchy theme color lookups as `Commons.Color.*` via `import qs.Commons as Commons` in `BarWidget.qml` and `Panel.qml` for Qt 6.12 / Omarchy 4.5+ compatibility, resolving the marketplace `qt612-unqualified-color` compatibility check.
- Adjust `BarWidget.qml` unread badge margins using `root.vertical` for vertical bar layouts.
- Classify Shopify CLI 5.x structured JSON error responses written to `stdout` while ignoring NDJSON `progress` events on `stderr`, preventing random operation UUID digits (such as `429` or `5xx`) from misclassifying authentication or CLI failures, and use non-digit boundary matching for numeric HTTP status codes.
- Update tested Shopify CLI setup documentation to `5.2.1` while retaining Shopify CLI `>=4.0` compatibility.

### Tests

- Added regression coverage for Shopify CLI 5.x structured JSON errors combined with `stderr` progress events containing HTTP-like digits in UUIDs, verifying accurate error codes, retryability, and secret/UUID redaction.

## [0.1.4] - 2026-09-20

### Fixed

- Recognize mise's unavailable `shopify` shim as `dependency_missing`, with a sanitized actionable message that distinguishes local runtime setup from store authentication. The checkpoint is preserved for recovery.
- Document a separate, explicitly versioned mise npm-tool installation of official Shopify CLI, preventing its loss when switching Node installations. Existing global npm installations require this one-time manual migration; the plugin does not install or repair dependencies automatically.
- Add regression coverage for missing-shim redaction, checkpoint preservation, resumed order detection and no duplicate notification after dependency restoration.

## [0.1.3] - 2026-09-09

### Fixed

- Fixed a persistent `search_filter_violation` when Shopify returns an order on the whole-second lower boundary of a fractional polling window. Search variables, strict response validation, and durable checkpoints now share the same whole-second UTC window. The lower bound is rounded down to preserve coverage and the upper bound is rounded down to avoid checkpointing unqueried time.
- Existing fractional checkpoints recover automatically without deleting state, re-authenticating, or establishing a new quiet baseline. Identity deduplication and all out-of-window, pagination, timeout, and state-write protections remain enabled.

### Tests

- Added synthetic regressions for fractional baseline, normal polling, catch-up and backward-clock windows; exact boundary acceptance; rejection one microsecond outside either bound; recovery from an existing failed checkpoint; deferred fractional-second coverage; and no duplicate notification on re-poll.

## [0.1.2] - 2026-09-02

### Security

- Hardened durable state saves against directory and target time-of-check/time-of-use changes. The writer now holds and verifies a no-follow state-directory descriptor, creates an exclusive no-follow owner-only temporary entry, performs replacement and cleanup relative to that descriptor, verifies the temporary and installed inode bindings, and syncs both file and directory before accepting the save.
- Removed the automatically discovered `AGENTS.md` instruction surface from the distributable repository. Contributor guidance now points to the ordinary normative security, privacy, architecture, and test documents, and CI rejects any tracked case-insensitive `AGENTS.md` at any path.

### Changed

- Pinned the worker CI runtime to Python 3.11 through an immutable `actions/setup-python` revision so the documented minimum Python version is exercised directly.
- Removed a PID-publication race from the SIGTERM/reaping regression test and guaranteed cleanup on an early assertion failure, preventing a test-only child process leak.

## [0.1.1] - 2026-09-02

### Security

- Replaced the dynamic regular expression in the redundant Admin order URL boundary with an exact canonical-origin comparison and a static numeric-ID validator. Store input was already restricted to canonical `myshopify.com` hosts, but the literal comparison removes an incomplete-sanitization warning and remains fail closed if that grammar ever changes.

## [0.1.0] - 2026-09-02

### Added

- Read-only, local Shopify order polling through official Shopify CLI authentication.
- Native Omarchy bar status, panel, and desktop notifications.
- Quiet first-run baseline, durable per-store deduplication, bounded recent-order state, and retry handling.
- Privacy-first notifications, test-order filtering, and multi-store configuration.
- Inclusive, bounded catch-up queries with six-hour checkpoint steps, a five-minute replay overlap, a 59-day recovery horizon, and a fail-closed 20 × 100 pagination ceiling.
- Bounded notification delivery with count-only burst summaries, a 64-entry durable queue, and per-run/per-entry retry ceilings.
- Durable configuration cleanup that clears disabled notification work and removes retained test rows, queued test alerts, and their tracked unread contribution before network access.
- Hardened QML process lifecycle with bounded arbitrary-chunk parsing, ASCII-safe JSON transport, explicit startup/abnormal-exit handling, PID-zero signal prevention, and policy-consistent cancellation.
- Exact multi-store unread accounting with display-only count abbreviation and explicit catch-up health in the bar and panel.
- GraphQL Admin API `2026-07` query with explicit version pinning.
- Security policy, privacy notice, threat model, data map, test plan, and release checklist.

### Changed

- Simplified the configured panel toolbar to contextual actions and made first-run setup directly keyboard reachable with explicit validation.
- Added accessible names, roles, descriptions, focus handling, disabled states, and readable semantic secondary text across stock Omarchy themes.
- Made pending notification delivery visible in the bar and distinguished empty, checking, catch-up, authentication, and error states.
- Set the requested lifetime of normal OrderBell toasts to 30 seconds while preserving DND behavior, bounded delivery, history, and the durable unread badge.
- Gave durable restart backlog a bounded delivery chance before Shopify access, sharing the same five-command budget with newly discovered orders.
- Added a headless behavioral load test for the production panel with minimal Omarchy component mocks.
- Added a strictly sanitized Shopify shop display name to the worker protocol, durable state, panel, recent-order rows, and notifications; the canonical domain remains visible and is still the only identity used for commands and Admin URLs.

### Security

- Prevented flag-like remote shop labels from occupying Omarchy's optional notification-description slot.
- Escaped remote markup at Omarchy's styled notification-body boundary while keeping the panel plain text.
- Classified malformed local timestamps, outbox types, deeply nested or oversized-number JSON, and timestamp overflow at their correct fail-closed trust boundaries.
- Guaranteed child termination and reaping if selector setup fails after a subprocess starts.
- Updated CI actions to reviewed Node 24 revisions pinned by full commit SHA.

[Unreleased]: https://github.com/tbraxa/omarchy-orderbell/compare/v0.1.2...HEAD
[0.1.2]: https://github.com/tbraxa/omarchy-orderbell/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/tbraxa/omarchy-orderbell/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/tbraxa/omarchy-orderbell/releases/tag/v0.1.0
