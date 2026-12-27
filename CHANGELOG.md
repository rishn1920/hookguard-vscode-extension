# Changelog

All notable changes to the **HookGuard Webhook Monitor** extension are documented in this file.

## [1.0.1] - 2026-12-27

### Changed
- Updated Marketplace `description` in `package.json` to accurately reflect verified functionality and remove unimplemented alert claims.
- Updated `hookguard.apiEndpoint`, `hookguard.apiKey`, and `hookguard.pollInterval` setting descriptions in `package.json` to clarify that they are not yet wired into the webview in v1.0.1.
- Rewrote `README.md` to:
  - Remove outdated "coming soon" installation wording and add live VS Code Marketplace install instructions.
  - Fix the VSIX install command flag (`code --install-extension`).
  - Document actual command behavior, sidebar panel features, and the 60-second auto-refresh interval.
  - Document backend requirements and the current placeholder API endpoints (`https://api.example.com`).
  - Clearly document demo/mock mode fallback data and current limitations.
  - Align the VS Code version requirement with `package.json` (`1.150.0` or higher).

### Added
- Added this `CHANGELOG.md` file.

## [1.0.0] - 2026-12-22

### Added
- Initial release of HookGuard Webhook Monitor (`RishabhNegi.hookguard-webhook-monitor`).
- Activity Bar container (`hookguard`) and sidebar webview panel (`hookguardWebhookPanel`).
- Commands `hookguard.checkWebhooks` (`HookGuard: Check Webhook Health`) and `hookguard.replayWebhook` (`HookGuard: Replay Failed Webhook`).
- Status summary badge, failed/disabled webhook list, refresh button, replay button UI, and hard-coded demo/mock fallback data.
- Declared configuration schema for `hookguard.apiEndpoint`, `hookguard.apiKey`, and `hookguard.pollInterval`.
