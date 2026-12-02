# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.2.8] - 2026-12-02

### Changed

- Updated the bundled `concurrently` dependency to 10.1.0. Without `--quiet`, a parallel stage now prints multi-byte characters (such as Japanese text or emoji) correctly even when their bytes arrive split across two output chunks.
- Maintenance: refreshed dev dependencies (fallow, oxfmt, oxlint, lefthook, syncpack, bun-types, `@types/node`).

## [1.2.7] - 2026-11-17

### Fixed

- A mode name that the config file does not define, but that every JavaScript object has (such as `constructor` or `toString`), now fails with the usual `Mode "<name>" is not defined` error. Before, it started the pipeline and failed with `stages is not iterable`.
- A failed parallel stage without `--quiet` now names the failed commands (`Parallel execution failed:` followed by one command per line), as quiet mode already did. Before, the summary was `Parallel execution failed: Unknown error`.

### Changed

- Updated the bundled `concurrently` dependency to 10.0.7, which flushes grouped output after a command fails to spawn.
- README: fail-through applies within a stage. After a failed stage, later stages do not run. The quiet-mode failure example now shows the summary block.
- Maintenance: refreshed dev dependencies (fallow, oxfmt, oxlint, lefthook, bun-types, `@types/node`).

## [1.2.6] - 2026-09-16

### Changed

- Updated the bundled `yaml` dependency to 2.9.1. The `parse()` API is unchanged.
- Maintenance: dropped ultracite in favor of oxfmt/oxlint defaults, and refreshed dev dependencies (fallow, oxfmt, oxlint, lefthook, bun-types, `@types/node`).

## [1.2.5] - 2026-08-26

### Changed

- Maintenance release with no runtime changes: refreshed dev dependencies (fallow, oxfmt, oxlint, `@types/node`).

## [1.2.4] - 2026-08-22

### Changed

- Updated the bundled `concurrently` dependency to 10.0.5, which corrects how non-ASCII text from parallel stages is printed on Windows.
- Maintenance: refreshed dev dependencies (bun-types, fallow, oxfmt, oxlint, ultracite). Runtime behavior is otherwise unchanged.

## [1.2.3] - 2026-08-10

### Changed

- Maintenance release with no runtime changes: refreshed dev dependencies (fallow, oxfmt, oxlint, ultracite, syncpack, `@types/node`).

## [1.2.2] - 2026-07-29

### Added

- Japanese README (`README.ja.md`), linked from the top of the English README.

### Changed

- Maintenance release with no runtime changes: refreshed dev dependencies (fallow, oxfmt, oxlint, `@types/node`).

## [1.2.1] - 2026-07-27

### Changed

- Updated the bundled `concurrently` dependency to 10.0.4, which avoids the exit delays its kill timeout could introduce when a parallel stage shuts down.

## [1.2.0] - 2026-07-22

### Added

- `--quiet` / `-q` prints only what failed. Command output is buffered, so a run where everything passes produces no output at all and the exit code carries the result. Intended for CI, where a passing-but-noisy analyzer would otherwise bury the log; it also lets you keep such a tool in the pipeline for free. Every command still runs to completion, so a single run surfaces every error at once. Available to the library API as `codesweep(mode, configPath, { quiet: true })`.

## [1.1.4] - 2026-07-14

### Fixed

- `npm install @tzwzx/codesweep` failed with `lefthook: command not found` since 1.1.2. The package's `postinstall` script (`lefthook install`) also ran for consumers, where lefthook — a devDependency — is not installed. Hook setup moved to the `prepare` script, which only runs during local development.

## [1.1.3] - 2026-07-14

### Fixed

- CLI silently exited without running any command when invoked through a symlinked bin shim on Node.js (e.g. `npx codesweep`, `package.json` scripts, or `node_modules/.bin/codesweep`). The entry-point detection introduced in 1.1.2 compared the symlink path in `process.argv[1]` against the resolved `import.meta.url`; it now resolves the real path before comparing.

## [1.1.2] - 2026-07-13

### Changed

- Maintenance release with no user-facing changes: replaced knip with fallow for unused-code analysis, added cspell and lefthook for spellcheck and pre-commit checks, and split CLI/config modules to satisfy complexity thresholds. Runtime behavior is unchanged.

## [1.1.1] - 2026-07-10

### Changed

- Maintenance release with no user-facing changes: refreshed dev dependencies (TypeScript 7, knip, oxlint, oxfmt, ultracite). Runtime behavior is unchanged.

## [1.1.0] - 2026-07-02

### Added

- `codesweep init` subcommand that generates a starter `codesweep.yml` in the current directory. `init` is a reserved subcommand and cannot be used as a mode name.

### Changed

- Improved README: added a "Why codesweep?" section, one-step usage via `npx` / `bunx`, and a slimmer library usage section.

## [1.0.1] - 2026-07-01

### Changed

- Maintenance release with no user-facing changes: refreshed dev dependencies and simplified the lint/format/knip ignore configuration. Runtime behavior is unchanged.

## [1.0.0] - 2026-07-01

### Added

- Initial release.
- `codesweep <mode>` CLI that runs the stages defined for a mode in `codesweep.yml`.
- Mode-based pipeline: each mode is an ordered list of `parallel` or `sequential` stages, run one stage after another with fail-through within a stage.
- `--config` / `-c` option to point at a custom config file, and `--help` / `-h`.
- Library API: `codesweep`, `loadConfig`, `runParallel`, `runSequential`, and the `isParallelStage` / `isSequentialStage` type guards.

[Unreleased]: https://github.com/tzwzx/codesweep/compare/v1.2.8...HEAD
[1.2.8]: https://github.com/tzwzx/codesweep/compare/v1.2.7...v1.2.8
[1.2.7]: https://github.com/tzwzx/codesweep/compare/v1.2.6...v1.2.7
[1.2.6]: https://github.com/tzwzx/codesweep/compare/v1.2.5...v1.2.6
[1.2.5]: https://github.com/tzwzx/codesweep/compare/v1.2.4...v1.2.5
[1.2.4]: https://github.com/tzwzx/codesweep/compare/v1.2.3...v1.2.4
[1.2.3]: https://github.com/tzwzx/codesweep/compare/v1.2.2...v1.2.3
[1.2.2]: https://github.com/tzwzx/codesweep/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/tzwzx/codesweep/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/tzwzx/codesweep/compare/v1.1.4...v1.2.0
[1.1.4]: https://github.com/tzwzx/codesweep/compare/v1.1.3...v1.1.4
[1.1.3]: https://github.com/tzwzx/codesweep/compare/v1.1.2...v1.1.3
[1.1.2]: https://github.com/tzwzx/codesweep/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/tzwzx/codesweep/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/tzwzx/codesweep/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/tzwzx/codesweep/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/tzwzx/codesweep/releases/tag/v1.0.0
