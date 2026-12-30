# Changelog

All notable changes to `run-script-webpack-plugin` are documented in this file.

This changelog was reconstructed from the repository's release tags and commit history, as suggested in issue #7. Versions are listed newest first; commit hashes link to the underlying commits so every entry can be checked against the history.

## [Unreleased]

### Added

- Basic tests implemented ([edcd169](https://github.com/atassis/run-script-webpack-plugin/commit/edcd169a)).

### Changed

- CI: Node.js bumped to the latest maintained versions ([74e30da](https://github.com/atassis/run-script-webpack-plugin/commit/74e30daf)); Dependabot configured ([5dff6be](https://github.com/atassis/run-script-webpack-plugin/commit/5dff6bed)); CI workflow updated ([e2a71c2](https://github.com/atassis/run-script-webpack-plugin/commit/e2a71c21)).
- Dependencies: package versions bumped and the eslint stack updated ([440c586](https://github.com/atassis/run-script-webpack-plugin/commit/440c5865)), plus 83 routine Dependabot bumps — no plugin behavior changes so far.

## [0.2.3] - 2025-04-06

### Fixed

- Auto-restart logic corrected (#35 by @sergiupris, [f18612e](https://github.com/atassis/run-script-webpack-plugin/commit/f18612eb)).

## [0.2.2] - 2025-02-23

### Fixed

- No longer null-checks `signal` when restarting, since it is an optional setting (#32 by @mertmit, [9ac34d0](https://github.com/atassis/run-script-webpack-plugin/commit/9ac34d0e)).

## [0.2.1] - 2025-02-02

### Changed

- `process.kill` calls extracted into a dedicated `stopServer` method (#30 by @felixmosh, [f82b36c](https://github.com/atassis/run-script-webpack-plugin/commit/f82b36c4)).

### Dependencies

- Dev-dependency updates via Dependabot: webpack 5.76.0 → 5.94.0, braces 3.0.2 → 3.0.3, word-wrap 1.2.3 → 1.2.4.

## [0.2.0] - 2023-04-28

### Added

- Support for passing environment variables to the run script (#25 by @tarik02, [2133ef2](https://github.com/atassis/run-script-webpack-plugin/commit/2133ef2e)).

### Fixed

- Removed an unnecessary `undefined` passed for an optional parameter ([d2d0dc8](https://github.com/atassis/run-script-webpack-plugin/commit/d2d0dc89)).

### Documentation

- Documented the `autoRestart` flag, specifically that it should be set to `false` when using HMR (#20 by @shahmirn, [24fa0b9](https://github.com/atassis/run-script-webpack-plugin/commit/24fa0b9e)).

## [0.1.1] - 2022-06-22

### Fixed

- `signal` is now passed in the restart-server function (#19 by @hungtcs, [1d770a5](https://github.com/atassis/run-script-webpack-plugin/commit/1d770a59)).

## [0.1.0] - 2022-06-16

### Added

- New option to automatically restart the script when compiled files change (`autoRestart`) (#6 by @AlexGeb, [d4bba04](https://github.com/atassis/run-script-webpack-plugin/commit/d4bba04c)).

### Build

- Minimum Node version and dependencies updated ([dd638f0](https://github.com/atassis/run-script-webpack-plugin/commit/dd638f02)); CI cache keys fixed ([466d7fe](https://github.com/atassis/run-script-webpack-plugin/commit/466d7fe0)); non-LTS Node versions dropped from test matrix ([02edd92](https://github.com/atassis/run-script-webpack-plugin/commit/02edd925)).

## [0.0.14] - 2022-05-24

### Fixed

- The 0.0.12 return-after-kill fix restored without breaking the behavior that led to the 0.0.13 revert ([ad3c70a](https://github.com/atassis/run-script-webpack-plugin/commit/ad3c70a7)).

## [0.0.13] - 2022-05-24

### Changed

- Reverted the 0.0.12 "not returning after process being killed" fix ([02fe9b1](https://github.com/atassis/run-script-webpack-plugin/commit/02fe9b13)).

## [0.0.12] - 2022-05-10

### Fixed

- Plugin no longer returns after the managed process is killed ([1e9ba4b](https://github.com/atassis/run-script-webpack-plugin/commit/1e9ba4b2)).

### Dependencies

- Dependencies updated ([e552f41](https://github.com/atassis/run-script-webpack-plugin/commit/e552f41d)).

## [0.0.11] - 2021-03-16

### Fixed

- Child `nodeArgs` are passed explicitly (#4 by @GTSTogy, [8e702f2](https://github.com/atassis/run-script-webpack-plugin/commit/8e702f28)).

## [0.0.10] - 2021-03-09

### Housekeeping

- `.github` directory added to `.gitignore` ([68f5901](https://github.com/atassis/run-script-webpack-plugin/commit/68f59011)).

## [0.0.9] - 2021-03-09

### Added

- `cwd` option for the child process, with README documentation (#3 by @treylon, [fb90c38](https://github.com/atassis/run-script-webpack-plugin/commit/fb90c38f)).

## [0.0.8] - 2021-02-13

### Fixed

- Type declarations corrected ([feec83a](https://github.com/atassis/run-script-webpack-plugin/commit/feec83a4)).

### Build

- Basic test workflow added ([b8d8092](https://github.com/atassis/run-script-webpack-plugin/commit/b8d80921)).

## [0.0.7] - 2021-02-13

### Fixed

- Type declarations corrected ([0f6508a](https://github.com/atassis/run-script-webpack-plugin/commit/0f6508a3)); release workflow trigger changed to `push` ([252d950](https://github.com/atassis/run-script-webpack-plugin/commit/252d950c)).

## [0.0.6] - 2021-02-13

### Changed

- Child process now uses `fork` instead of `cluster` (#1 by @bkniffler, [59ea8bd](https://github.com/atassis/run-script-webpack-plugin/commit/59ea8bd4)).

### Build

- GitHub Actions workflow created ([345658f](https://github.com/atassis/run-script-webpack-plugin/commit/345658fc)); builds target Node 12 or higher ([b22aa5f](https://github.com/atassis/run-script-webpack-plugin/commit/b22aa5fe)); `parseInt` called with an explicit radix ([c722807](https://github.com/atassis/run-script-webpack-plugin/commit/c7228076)).
