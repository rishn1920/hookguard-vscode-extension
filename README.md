# HookGuard Webhook Monitor

View WooCommerce webhook health status and failed or disabled webhook entries inside a dedicated VS Code sidebar panel.

> **Current Status (v1.0.1):** This release includes a working sidebar webview panel with **demo/mock data fallback**. Live API integration requires a compatible HookGuard backend (not bundled), and the VS Code configuration settings below are declared for upcoming wiring rather than actively read by the webview yet.

## Features

Based on the current extension implementation (`src/extension.ts`):

- **Sidebar Panel (`HookGuard` → `Webhook Monitor`):** Adds an Activity Bar view showing overall webhook status and a list of failed/disabled webhook entries.
- **Status Summary Badge:** Displays `Checking...`, `⚠️ Issues`, or `✅ All OK` along with counts of active versus failed/disabled webhooks.
- **Failure Details:** Lists each failed or disabled webhook with its URL, topic, HTTP status code, and attempt count.
- **Manual & Automatic Refresh:** Includes a **Refresh** button and automatically reloads data every 60 seconds while the panel is open.
- **Replay Button UI:** Each listed failure includes a **Replay** button that sends a `POST` request with `{ webhookId }` to the replay endpoint and updates its button state (`Sending...`, `Replayed ✓`, `Failed`, or `Error`).
- **Demo / Mock Data Fallback:** Automatically displays three sample webhook entries if the API request fails or is unreachable.

## Installation

Install directly from the **VS Code Marketplace**:

- Marketplace page: [HookGuard Webhook Monitor](https://marketplace.visualstudio.com/items?itemName=RishabhNegi.hookguard-webhook-monitor)
- In VS Code: open the **Extensions** view (`Ctrl+Shift+X` / `Cmd+Shift+X`), search for `RishabhNegi.hookguard-webhook-monitor` (or `HookGuard Webhook Monitor`), and click **Install**.
- From the command line:

```bash
code --install-extension RishabhNegi.hookguard-webhook-monitor
```

To install from a local `.vsix` file instead:

```bash
code --install-extension hookguard-webhook-monitor-1.0.1.vsix
```

## Commands

| Command | ID | Actual Behavior |
|---------|----|-----------------|
| `HookGuard: Check Webhook Health` | `hookguard.checkWebhooks` | Opens and focuses the HookGuard sidebar panel (`workbench.view.extension.hookguard`). |
| `HookGuard: Replay Failed Webhook` | `hookguard.replayWebhook` | Displays an information notification directing you to use the replay button in the sidebar panel. |

Both commands also appear as icons in the **Webhook Monitor** panel title bar.

## Configuration & Backend Requirements

The extension declares the following VS Code settings in `package.json`:

| Setting | Description | Default |
|---------|-------------|---------|
| `hookguard.apiEndpoint` | Reserved for your HookGuard API URL | `""` |
| `hookguard.apiKey` | Reserved for API authentication | `""` |
| `hookguard.pollInterval` | Reserved poll interval in seconds (minimum `60`) | `300` |

### Important Backend & Wiring Notes (v1.0.1)

- **Backend required for live data:** Live monitoring and webhook replay require a compatible HookGuard HTTP backend providing `GET /webhooks` and `POST /replay` endpoints (not included with this extension).
- **Settings not yet wired:** In v1.0.1, the webview does **not** yet read `hookguard.apiEndpoint`, `hookguard.apiKey`, or `hookguard.pollInterval` from VS Code settings. Instead, it currently requests placeholder URLs (`https://api.example.com/webhooks` and `https://api.example.com/replay`) with a bearer token read from `localStorage.getItem('hookguard_api_key')`, and polls every **60 seconds**.

## Demo / Mock Mode & Known Limitations

When the API fetch fails (which is expected without a live backend wired in), the panel automatically loads **3 hard-coded sample webhooks** so you can preview the UI:

| ID | URL | Topic | HTTP Status | Status | Attempts |
|----|-----|-------|-------------|--------|----------|
| `wh_001` | `https://api.merchant.com/webhooks/orders` | `order.created` | `502` | `failed` | `3` |
| `wh_002` | `https://erp.client.com/hooks/inventory` | `order.updated` | `200` | `active` | `1` |
| `wh_003` | `https://crm.agency.com/hooks/customer` | `customer.created` | `429` | `disabled` | `6` |

Current limitations in v1.0.1:

- **Replay in demo mode:** Clicking **Replay** sends a `POST` request to `https://api.example.com/replay` and will display `Failed` or `Error` when no live backend is available.
- **No idempotency key headers or payload inspection:** The replay request body contains only `{ "webhookId": "<id>" }`.
- **No silent-webhook alerting or push notifications:** Status updates are shown only inside the sidebar panel.
- **No automatic 4xx vs 5xx classification labels:** The UI displays the raw HTTP status code (e.g., `HTTP 502`, `HTTP 429`).
- **Command palette replay:** Running `HookGuard: Replay Failed Webhook` shows an info message rather than triggering a replay directly.

## Requirements

- **VS Code:** `1.150.0` or higher (matches `engines.vscode` in `package.json`).
- **Backend (optional):** A HookGuard-compatible API backend is required for real webhook data; otherwise the extension runs in demo/mock mode.

## Release Notes

See the Marketplace **Changelog** tab (or `CHANGELOG.md` in the extension package) for full release history.

### 1.0.1

- Updated Marketplace listing description, `README.md`, and configuration descriptions to accurately reflect verified source behavior.
- Removed outdated "coming soon" installation wording and added live VS Code Marketplace install instructions.
- Documented demo/mock mode, placeholder API endpoints, backend requirements, and current limitations.
- Added `CHANGELOG.md`.

### 1.0.0

- Initial release with the HookGuard sidebar panel, status summary badge, failure list, replay button UI, and mock data fallback.

---

**Built with ❤️ by Mark / Axiom**

**Companion products:**
- HookGuard for WooCommerce (WordPress plugin)
- HookGuard Chrome Extension
