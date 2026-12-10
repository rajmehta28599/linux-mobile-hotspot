# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[semantic versioning](https://semver.org/).

## [1.2.0] - 2026-12-10

### Changed
- Faster `start`: the fixed one- and two-second waits are replaced by short polls for the actual condition
  (NetworkManager has released the AP interface; hostapd is beaconing), capped at the old durations or longer.
- Faster `stop`: it only waits while a Wi-Fi Direct group interface is being removed.
- The Wi-Fi Direct group owner is detected every 0.1 s instead of every 0.5 s.
- On 5 GHz, the access point now uses the same channel width as the Wi-Fi connection (40 or 80 MHz) instead of
  20 MHz, with short guard intervals where the card supports them. If hostapd rejects the wider configuration,
  `start` retries at 20 MHz and prints hostapd's reason.
- The desktop app shows the hotspot's channel width.

## [1.1.0] - 2026-12-10

### Added
- Wi-Fi Direct fallback: when the Wi-Fi channel forbids an access point (for example 5 GHz `no IR` channels on
  `iwlwifi`), the hotspot runs as a Wi-Fi Direct group owner on an allowed channel.
- `install.sh` adds a sudoers rule so start and stop need no password; `--ask-password` keeps the prompt.

### Changed
- The privileged part runs as `wifi-hotspot _priv start|stop` and receives validated settings on stdin.
- Runtime files moved to the root-owned `/run/wifi-hotspot`.
- A hotspot whose DHCP server has stopped is reported as interrupted.

### Fixed
- `stop` works with an invalid settings file.

## [1.0.0] - 2026-10-06

Initial release: command-line tool, GTK 4 desktop app and GNOME Shell Quick Settings toggle.

[1.2.0]: https://github.com/rajmehta28599/linux-mobile-hotspot/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/rajmehta28599/linux-mobile-hotspot/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/rajmehta28599/linux-mobile-hotspot/releases/tag/v1.0.0
