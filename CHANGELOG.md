# Changelog

## [0.4.3] - 2026-12-28

- Bug fixes and stability improvements.

## [0.4.2] - 2026-12-22

- Bug fixes and stability improvements.

## [0.4.1] - 2026-12-21

- Attribution listeners also receive organic installs (`matched = false`).
- Attribution fixes for apps that initialize the SDK after their first screen opens.

## [0.4.0] - 2026-12-21

- `Colada.setUser` accepts optional `name`, `email` and `phoneNumber`.
- `CompleteRegistration` accepts optional `userMetadata`.
- With `debug = true`, a log line when an event is sent.
- Attribution improvements.
- Don't downgrade below 0.4.0 after shipping it.

## [0.3.0] - 2026-11-24

- Optional `eventId` on `Colada.track()`.
- Don't downgrade below 0.3.0 after shipping it.

## [0.2.2] - 2026-09-28

- Maintenance release.

## [0.1.1] - 2026-08-15

- First public release on Maven Central: `io.coladaapp:colada-android` and
  `io.coladaapp:colada-core`. See [COMPATIBILITY.md](COMPATIBILITY.md) for supported versions.
