# Changelog

All notable changes to this integration are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/spec/v2.0.0.html). Each release is also on the
GitHub releases page with the same notes.

## [Unreleased]

### Added

- Weekly Dependabot updates for the GitHub Actions the workflows use.

### Fixed

- The test workflow installs the dependency versions that its Home Assistant release requires, so a new upstream release no longer breaks the tests.

## [0.1.2] - 2026-11-13

### Fixed

- A management packet shorter than the length it declares is now rejected as malformed,
  instead of being ignored silently. Short packets that are not PTP management messages
  (Sync, Announce and the rest) are still ignored, as before.

## [0.1.1] - 2026-11-10

### Fixed

- An unhandled exception when a malformed PTP packet with a short declared length arrives
  on UDP 320. Such packets are now rejected.

## [0.1.0] - 2026-11-07

First release.

### Added

- NTP offsets of your servers against a reference server.
- Auto-discovered PTP (IEEE 1588) clocks.
- Sensors, plus problem alerts for drift, lost sync and split PTP segments (see "What it
  does" in the README).

[Unreleased]: https://github.com/pete-jorgensen/ha-time-alignment/compare/v0.1.2...HEAD
[0.1.2]: https://github.com/pete-jorgensen/ha-time-alignment/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/pete-jorgensen/ha-time-alignment/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/pete-jorgensen/ha-time-alignment/releases/tag/v0.1.0
