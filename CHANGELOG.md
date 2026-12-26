# Changelog

All notable changes to Usage Monitor for Codex are documented here. The project follows [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-12-26

Brings over the changes of Usage Monitor for Claude 1.28.1 that apply to Codex.

### Fixed

- On Windows, closing the detail popup while it is refreshing no longer leaves the spinning refresh icon running in the hidden window, where it kept the graphics card busy until you opened the popup again.
- "Test event commands" now sends 100% as the usage before the reset, so a reset command that only runs when the limit was reached can be tested from the menu.

## [0.2.0] - 2026-12-22

Brings over the changes of Usage Monitor for Claude 1.23.0 to 1.28.0 that apply to Codex.

### Added

- **Refresh now** button in the detail popup and entry in the tray menu.
- [Forecast chart](docs/configuration.md#forecast-chart) (`forecast_chart`): shows your usage so far and where your pace leads by the reset, based on the hours in which you usually use Codex.
- [Work-hour pacing](docs/configuration.md#work-hour-pacing) (`active_schedule`): the time marker, warning color, and time-aware alerts count only your working hours.
- [MCP server](docs/mcp-server.md) (`mcp_server`): Codex can check your remaining quota before it starts expensive work.
- `popup_fields` accepts exclusions such as `"-one_hour_code_review"`.
- `build.py` can code sign the executable when a certificate is configured.

### Changed

- The tray tooltip no longer shows reset times, which stay in the detail popup. A quota that is not available gives its place in the tooltip and the tray icon to the next quota of the popup.
- During a rate limit the tray icon keeps the last numbers, and the app waits as long as the server asks, up to one hour.
- A pinned popup no longer keeps the normal polling cadence while nobody is at the computer.
- On KDE Plasma, a left-click on the tray icon opens the detail popup.

### Fixed

- A used-up additional bucket that covers only one model or surface no longer turns the tray icon into "✕" as if all of Codex were blocked, and no longer holds back the "quota reset" notification of your other quotas.
- On Windows, keystrokes in other apps no longer go missing while the detail popup is open.
- On Windows, the detail popup opens again after the app has been running for a long time, and is no longer cut off when the text size is above 100%.
- On Windows, notifications show the app logo instead of the live tray icon, and a long tooltip no longer stops all updates.
- On Linux, the detail popup opens above a bottom panel, is no longer cut off at fractional scales, and no longer leaves about 200 MB behind each time it opens.

## [0.1.0] - 2026-09-07

### Added

- Initial Codex-focused fork of Usage Monitor for Claude.
- Credential-free integration with `codex app-server --stdio`.
- ChatGPT account and plan discovery through `account/read`.
- Primary, secondary, and named rate-limit bucket support through `account/rateLimits/read`.
- Short retries for transient Codex usage-service failures and user-safe error messages.
- Distinct terminal-prompt tray, application, and notification icons.
- Windows executable packaging and Linux source launcher.
- Automated tests, Windows/Linux CI, and tagged Windows release builds.

### Security

- The monitor never reads or stores Codex access tokens, refresh tokens, credential files, or browser cookies.

## Upstream history

This project derives from [Usage Monitor for Claude](https://github.com/jens-duttke/usage-monitor-for-claude). Its earlier history remains available in Git and its copyright notice remains in the MIT license.

[Unreleased]: https://github.com/hybrid2102/usage-monitor-for-codex/compare/v0.2.1...HEAD
[0.2.1]: https://github.com/hybrid2102/usage-monitor-for-codex/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/hybrid2102/usage-monitor-for-codex/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/hybrid2102/usage-monitor-for-codex/releases/tag/v0.1.0
