# OrderBell 0.1.5: Qt 6.12 color qualification and Shopify CLI 5.x error handling

## Scope

Qt 6.12 in Omarchy 4.5 / 4.6+ introduces a built-in `QtQuick.Color` value type that shadows bare `Color.*` lookups, causing the Omarchy Plugin Marketplace compatibility check to flag `qt612-unqualified-color`. Additionally, Shopify CLI 5.x writes structured JSON error payloads (`{"error": {...}}`) to `stdout` while emitting NDJSON `progress` events containing operation UUIDs and timestamps to `stderr`, whose arbitrary digits could falsely match numeric HTTP status checks.

Version 0.1.5:

- Adds `import qs.Commons as Commons` beside `import qs.Commons` in `BarWidget.qml` and `Panel.qml` and qualifies every theme color lookup as `Commons.Color.*`.
- Adjusts `BarWidget.qml` unread badge margins using `root.vertical` for vertical bar layouts.
- Updates `classify_cli_failure()` in `bin/orderbell-worker` to extract bounded diagnostic fields from Shopify CLI 5.x JSON `{"error": {...}}` payloads on `stdout`, ignore `type: "progress"` NDJSON lines on `stderr`, and match numeric HTTP status codes (`401`, `403`, `429`, `5xx`) on non-digit boundaries.
- Updates the documented tested Shopify CLI version in `README.md` to `5.2.1` while preserving compatibility with Shopify CLI `>=4.0`.

No runtime installer, fallback executable, new network destination, scope, field, state schema, checkpoint algorithm, or notification policy change is introduced. Raw CLI stdout and stderr remain private and redacted. The standard manual-setup marketplace classification must remain.

## Local validation on 2026-12-07

- Python 3.14.10 (`python3 -m compileall -q bin tests` and `python3 -m unittest discover -s tests -p 'test_worker*.py'`): 72 worker tests passed.
- Node 26.14.0 (`node --test tests/model.test.mjs`): 25 model tests passed.
- Qt (`tests/run-qml` and `/usr/lib/qt6/bin/qmlformat`): 41 QML tests passed, none skipped; all QML files parsed cleanly.
- Added regression coverage for Shopify CLI 5.x structured JSON error responses combined with `stderr` NDJSON progress events containing `429` and `503` digits in operation UUIDs, verifying accurate error classification (`authentication_required`, `throttled`, `shopify_unavailable`, `offline`, `shopify_cli`) and secret/UUID redaction.
- `omarchy plugin validate` passed on Omarchy `4.6.0-1`.
- Marketplace static compatibility checker (`compat-check.js`) reported zero manifest issues and zero QML compatibility issues (resolving `qt612-unqualified-color` and `bar-widget-no-vertical-support`).
- `omarchy agent look plugin` rendered the widget cleanly on the bar strip with zero QML errors.
- Host validation with mise-managed Shopify CLI `5.2.1` on Node `26.14.0`: live read-only poll returned `status: ok` with `failureCount: 0`, and isolated unauthenticated store probe returned `authentication_required` (`retryable: false`). No production order was created or mutated.

## Evidence boundary

Exact-commit GitHub Actions CI (including Python 3.11 minimum runtime and gitleaks secret scan), marketplace update verification, and release publication are recorded after push and review. Full new multi-theme visual/scaling, physical suspend/DND, or independent security audit is not claimed for this compatibility patch. Runtime compatibility with arbitrary future Shopify CLI releases is not guaranteed; review CLI upgrades separately and verify a real read-only poll.

## Recovery

Keep existing store credentials and durable state. After updating the plugin, restart the shell immediately (`omarchy restart shell`). Rolling back to `0.1.4` preserves state and credentials, but restores bare `Color.*` references and omits Shopify CLI 5.x structured error classification.
