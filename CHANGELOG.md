# Changelog

All notable changes to this project will be documented in this file.

## [1.4.2](https://github.com/ocx-sh/setup-ocx/releases/tag/v1.4.2) — 2026-12-23

### Documentation

- Fix the README examples that fail with current ocx by @michael-herwig ([e7a0f62](https://github.com/ocx-sh/setup-ocx/commit/e7a0f62c016d8d8585941e36f2a0ac441be51b79))

### Fixed

- Export OCX_LOG_LEVEL instead of removed OCX_LOG in debug mode by @michael-herwig ([cdab633](https://github.com/ocx-sh/setup-ocx/commit/cdab6330e677f7604d536cfa289d7a4309a1600b))
## [1.4.1](https://github.com/ocx-sh/setup-ocx/releases/tag/v1.4.1) — 2026-11-15

### Fixed

- Windows downloads the gnullvm archive and falls back to msvc by @michael-herwig ([ba0ef2a](https://github.com/ocx-sh/setup-ocx/commit/ba0ef2a4827273b1f0f345968fb8c02790ce6761))

### Release

- V1.4.1 by @michael-herwig ([eaeb678](https://github.com/ocx-sh/setup-ocx/commit/eaeb6788da6191868a1310cc2bba93233b586369))
## [1.4.0](https://github.com/ocx-sh/setup-ocx/releases/tag/v1.4.0) — 2026-08-07

### Added

- Adopt/refresh the [managed] config tier via ocx config setup by @michael-herwig ([2a7cdc6](https://github.com/ocx-sh/setup-ocx/commit/2a7cdc67d456768c8ef181e97445b0e9dfbc2e7a))

### Documentation

- Document the managed-config input and adoption behavior by @michael-herwig ([10ba6d8](https://github.com/ocx-sh/setup-ocx/commit/10ba6d836b1dd8d462848a38878714d382e57d8b))

### Release

- V1.4.0 by @michael-herwig ([25fa771](https://github.com/ocx-sh/setup-ocx/commit/25fa771f8572572dc64528db89560de68a163a0e))
## [1.3.0](https://github.com/ocx-sh/setup-ocx/releases/tag/v1.3.0) — 2026-07-11

### Added

- Support tar.gz archives with tar.xz fallback by @michael-herwig ([ae06166](https://github.com/ocx-sh/setup-ocx/commit/ae06166db67732f6633e63b28dd96d26a82def10))

### Release

- V1.3.0 by @michael-herwig ([dbb4743](https://github.com/ocx-sh/setup-ocx/commit/dbb4743307c8c867e5e34d9a8658f08dfdeb962b))
## [1.2.2](https://github.com/ocx-sh/setup-ocx/releases/tag/v1.2.2) — 2026-06-04

### Fixed

- **windows:** Run process_title guard before @actions/* module eval by @michael-herwig ([5660453](https://github.com/ocx-sh/setup-ocx/commit/5660453ed4c89de0a85c558eadc7f0694b93d494))

### Release

- V1.2.2 by @michael-herwig ([8cd2f38](https://github.com/ocx-sh/setup-ocx/commit/8cd2f38eed07c9b79aaed22e61f9ba6b36e967a3))
## [1.2.1](https://github.com/ocx-sh/setup-ocx/releases/tag/v1.2.1) — 2026-06-04

### Fixed

- **windows:** Preempt libuv process_title abort on affected runtimes by @michael-herwig ([85921df](https://github.com/ocx-sh/setup-ocx/commit/85921df63b8aa8ed392cf3410c5fcbee2259525e))

### Release

- V1.2.1 by @michael-herwig ([9449e63](https://github.com/ocx-sh/setup-ocx/commit/9449e638272bad5400c4f8f70c2a1ff6b14573b8))
## [1.2.0](https://github.com/ocx-sh/setup-ocx/releases/tag/v1.2.0) — 2026-06-02

### Added

- Adopt ocx env --ci=github for project activation by @michael-herwig ([e50c641](https://github.com/ocx-sh/setup-ocx/commit/e50c641bc36de3822131bbe44da051283e16af32))

### Release

- V1.2.0 by @michael-herwig ([3b557ac](https://github.com/ocx-sh/setup-ocx/commit/3b557acf1399507e6b6a8db15055715c3e214515))
## [1.1.0](https://github.com/ocx-sh/setup-ocx/releases/tag/v1.1.0) — 2026-05-28

### Added

- Activate project toolchain from ocx.toml and add cross-run cache (**BREAKING**) by @michael-herwig ([02c95b4](https://github.com/ocx-sh/setup-ocx/commit/02c95b48f85416c35298fae4e1bac4580d9dd15a))
- Bootstrap TypeScript / testing / resilience rules + Codecov coverage by @michael-herwig ([c40e0b0](https://github.com/ocx-sh/setup-ocx/commit/c40e0b08cf13576f1180680fff097b3721fe3cfd))
- Rename `toolchain` input/outputs to `project` to match OCX vocabulary (**BREAKING**) by @michael-herwig ([42b1d0c](https://github.com/ocx-sh/setup-ocx/commit/42b1d0ca2df7c4f08b8be4a5dad33a952f796cf8))

### Fixed

- **ci:** Re-resolve nodejs digest from remote and use `ocx version` subcommand by @michael-herwig ([aa2128c](https://github.com/ocx-sh/setup-ocx/commit/aa2128c6b8e7032855c8cd05097bf1652675a307))
- **cache:** Include @actions/tool-cache completion marker in binary cache by @michael-herwig ([5061b91](https://github.com/ocx-sh/setup-ocx/commit/5061b91e3dff3059b0dca067eb095f7771d4b391))

### Release

- V1.1.0 by @michael-herwig ([0a39e58](https://github.com/ocx-sh/setup-ocx/commit/0a39e58f272e7b4e2e46cfa89cdbad2a3578d2cc))
## [1.0.0](https://github.com/ocx-sh/setup-ocx/releases/tag/v1.0.0) — 2026-03-18

### Added

- Initial commit by @michael-herwig ([0abba5d](https://github.com/ocx-sh/setup-ocx/commit/0abba5d24354e6b483484ba1e6ddb26603324d62))

### Release

- V1.0.0 by @michael-herwig ([3bb0f27](https://github.com/ocx-sh/setup-ocx/commit/3bb0f275e1926460a32538851651db7ca098136d))
