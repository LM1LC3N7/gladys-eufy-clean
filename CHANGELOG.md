# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.4] - 2026-12-08

### Changed

- Trademark notice for eufy and Anker completed (README, docs); no logo, the Anker terms of service name the logos

## [0.1.3] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.2] - 2026-11-24

### Changed

- **Clean** (start or resume a cleaning) now needs the new **Allow starting a
  cleaning** option, off by default: until it is ticked in the configuration,
  Clean is refused from Gladys and from the scenes, with a message naming the
  option, and the refusal is logged. **Pause** and **Return to dock** always
  work. Tick it to keep starting the robot from a scene or a voice assistant.
- A configuration saved while the integration was disconnected from Gladys
  (up to a minute after a restart of Gladys) is taken at the reconnection:
  the start option and the language at once, new credentials with a new
  sign-in. It was ignored until the next save or restart.
- Integration SDK 0.16.1 (no change for the devices).

### Fixed

- **Pause** decides on the live state of the robot (the cached reading could
  be two seconds old, or empty before the first report), is sent when the
  state is unknown, and the log no longer says "sent" when the robot was not
  cleaning.

## [0.1.1] - 2026-10-16

### Added

- eufy account (e-mail, password, country), through the eufy cloud of the
  eufy app: the verification code and the captcha answer eufy may ask for are
  typed in the configuration (the captcha image is written in the logs), the
  session is kept across restarts, and the integration signs in with its own
  identity so it does not sign out the eufy app nor the eufy Security
  integration. A refused sign-in waits for a configuration change; an
  unreachable cloud is retried after 1, 2, 4… up to 15 minutes; a session
  ended by eufy signs in again after the delay eufy asks.
- One device per eufy robot vacuum: state (stopped, running, paused, error,
  returning to dock, charging, docked), clean / pause (resumes a paused
  cleaning), return to dock, cleaning type (vacuum, mop, both) on mop robots,
  suction power (Quiet to Max Pro, as the robot offers), battery, charging,
  error and error code, life remaining of the side brush, rolling brush,
  filter, mop, sensors and cleaning tray, area and time of the last cleaning,
  "Find my robot".
- Real-time updates over eufy's secure MQTT, and an "unreachable" badge when
  eufy reports a robot offline.
- Scene triggers "Cleaning finished" (time and area) and "Robot error" (code
  and message).
- The older robots (G-series, L60, X8…) are read without commands, as the
  eufy SDK does.
- Cameras, doorbells, locks and HomeBases are ignored (eufy Security
  integration).
- "Test the connection" button with each robot's state and battery.
- Feature names, suction levels and error messages in French or English.

[Unreleased]: https://github.com/LM1LC3N7/gladys-eufy-clean/compare/v0.1.4...HEAD
[0.1.4]: https://github.com/LM1LC3N7/gladys-eufy-clean/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-eufy-clean/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-eufy-clean/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-eufy-clean/releases/tag/v0.1.1
