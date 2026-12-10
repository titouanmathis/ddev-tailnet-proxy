# Changelog

All notable changes to this project are documented in this file. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## 0.1.8 - 2026-12-10

### Fixed

- Expose the extra router ports of each project, such as a Vite dev server (`web_extra_exposed_ports`) and Mailpit, on their own stable ports. URLs with these ports are rewritten to the matching public port, instead of to `node:port:5173` ([#4])
- Rewrite `text/javascript` responses, translate CORS origins, and pass WebSocket upgrades, so Vite modules and HMR work through the proxy ([#4])

[#4]: https://github.com/titouanmathis/ddev-tailnet-proxy/pull/4

## 0.1.7 - 2026-12-10

### Added

- `CHANGELOG.md`, built from `.changelog/` fragments at each release ([#3])

[#3]: https://github.com/titouanmathis/ddev-tailnet-proxy/pull/3

## 0.1.6 - 2026-12-10

### Fixed

- `status` shows only the running projects that are exposed, not every project that ever had a port ([#1])

[#1]: https://github.com/titouanmathis/ddev-tailnet-proxy/pull/1

## 0.1.5 - 2026-08-25

### Fixed

- Raise the Nginx proxy buffers, so responses with large headers no longer fail with a 502 error

## 0.1.4 - 2026-08-24

### Changed

- `status` shows only the node name and the projects, without the systemd state

## 0.1.3 - 2026-08-24

### Added

- `status` shows the URL of each project

## 0.1.2 - 2026-08-24

### Changed

- Write proxy logs to standard error

## 0.1.1 - 2026-08-24

### Changed

- `status` no longer requires root: it reads a public summary written by the service

## 0.1.0 - 2026-08-24

### Added

- First release: expose running DDEV projects on stable HTTPS ports of a Tailscale node
