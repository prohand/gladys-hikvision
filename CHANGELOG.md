# Changelog

All notable changes to this integration are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[semantic versioning](https://semver.org/), bumped by the Release workflow.

## [Unreleased]

## [0.1.4] - 2026-12-22

- Maintenance release, no functional change.

## [0.1.3] - 2026-11-16

- Maintenance release, no functional change.

## [0.1.2] - 2026-11-16

- Update `@gladysassistant/integration-sdk` to 0.16.1 (security update).

## [0.1.1] - 2026-11-16

- Maintenance release, no functional change.

## [0.1.0] - 2026-10-25

### Added

- "Enabled in Gladys" switch on every camera: turned off, Gladys gets no image and no detection from that camera, and the choice survives a restart. Devices already created get it with the **Update** button of the Discover tab.
- Search keywords in the store catalog (ISAPI, NVR, DVR, AcuSense, ColorVu…).

### Changed

- Gladys 5.3.0 or later is now required (manifest `keywords`).
- `@gladysassistant/integration-sdk` 0.16.
- The release workflow runs the store admission checks once the image is published; pull requests skip the image check.

## [0.0.2] - 2026-10-23

- Maintenance release, no functional change.

## [0.0.1] - 2026-10-14

### Added

- Hikvision cameras and recorders (NVR / DVR) over their local ISAPI, with Digest authentication, HTTP or HTTPS, several devices at once.
- One Gladys device per camera: image, motion, line crossing, intrusion and tampering detections, switches to arm or disarm each detection on the camera, PTZ moves and presets.
- One "alarm I/O" device per camera or recorder with dry contacts: alarm inputs and alarm outputs (relays, sirens).
- Real-time detections from the device's event stream, one scene event per detection.
- Camera images pushed periodically and captured on demand, always under the 150 KB Gladys accepts.
- Scene triggers: a camera detects something (filters: camera, event, person / vehicle), a camera goes offline, a camera is back online.
- Scene actions: take a snapshot, arm or disarm a detection, move a PTZ camera to a preset.
- "Hikvision" dashboard widget: cameras online, detections of the last 24 hours, live image, last detection per camera, Snapshot / Disarm / Arm buttons.
- "Test the connection" button explaining what each device gives Gladys, or what to fix.
- Local transport badge per device, degraded when the event stream is down.
- English, French, German and Spanish for the configuration screen, the messages, the widget and the documentation.

### Security

- A refused password is never retried automatically, so the integration cannot lock the account on the device.

[Unreleased]: https://github.com/prohand/gladys-hikvision/compare/v0.1.4...HEAD
[0.1.4]: https://github.com/prohand/gladys-hikvision/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/prohand/gladys-hikvision/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/prohand/gladys-hikvision/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/prohand/gladys-hikvision/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/prohand/gladys-hikvision/compare/v0.0.2...v0.1.0
[0.0.2]: https://github.com/prohand/gladys-hikvision/compare/v0.0.1...v0.0.2
[0.0.1]: https://github.com/prohand/gladys-hikvision/releases/tag/v0.0.1
