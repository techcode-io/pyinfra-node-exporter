# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.0] - 2026-12-02

First public release.

### Added

- `install()`: an idempotent pyinfra deploy function creating the system user/group, the
  `node_exporter` binary and the systemd unit, then enabling and starting the service.
- `service_args` to pass flags to `node_exporter`, defaulting to `DEFAULT_SERVICE_ARGS`.
- `NodeExporterVersion`, a pyinfra fact reading the installed version, so `install()` skips the
  download when it already matches.
- `uninstall()`: stops and disables the service, then removes the unit file, binary, user and
  group.
- Support for Python 3.12 to 3.15, managing `linux-amd64` hosts.

[Unreleased]: https://github.com/techcode-io/pyinfra-node-exporter/compare/0.1.0...HEAD
[0.1.0]: https://github.com/techcode-io/pyinfra-node-exporter/releases/tag/0.1.0
