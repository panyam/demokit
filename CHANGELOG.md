# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/) and the project uses SemVer
(pre-1.0: minor-looking features ship under `v0.0.x` patch tags). Releases
before v0.0.31 were tag-only; this file starts at v0.0.31.

## [v0.0.36] - 2026-12-09

A dependency-only release that picks up new versions of its dependencies.

Dependencies
- github.com/panyam/gocurrent v0.1.4 -> v0.1.5
- github.com/panyam/servicekit v0.2.9 -> v0.2.10
- github.com/panyam/templar v0.1.5 -> v0.1.7

Full notes: [docs/releases/v0.0.36.md](docs/releases/v0.0.36.md)

## [v0.0.35] - 2026-12-06

This release only moves dependencies.

### Dependencies

- github.com/panyam/goutils v0.1.16 -> v0.1.17
- github.com/panyam/servicekit v0.2.7 -> v0.2.9
- github.com/panyam/templar v0.1.4 -> v0.1.5

Full notes: [docs/releases/v0.0.35.md](docs/releases/v0.0.35.md)

## [v0.0.34] - 2026-11-29

This release moves demokit onto newer versions of its panyam dependencies. demokit's own code has not changed since v0.0.33. The only commit since then refreshes `go.work.sum` for the workspace.

### Dependencies

- github.com/panyam/servicekit goes from v0.2.0 to v0.2.7.
- github.com/panyam/templar goes from v0.1.0 to v0.1.4.
- github.com/panyam/gocurrent goes from v0.1.1 to v0.1.4.
- github.com/panyam/goutils goes from v0.1.13 to v0.1.16. It is an indirect dependency.
- `go.work.sum` gains checksums for the updated module graph (8dd38fd).

Full notes: [docs/releases/v0.0.34.md](docs/releases/v0.0.34.md)

## v0.0.33 - 2026-10-24

Dependency bump to servicekit v0.2.0. No demokit API changes. Full notes:
[docs/releases/v0.0.33.md](docs/releases/v0.0.33.md).

### Changed

- servicekit v0.1.1 to v0.2.0; `web` updated for the `ConnId` to `ConnID` rename. grpc, genproto and protobuf drop out of the dependency graph. Consumers that import servicekit directly need the same rename. (PR 76)

## v0.0.32 - 2026-09-18

Generated-markdown punctuation. The "What you'll learn" teaser list separates
title from note with a spaced hyphen instead of an em-dash. Full notes:
[docs/releases/v0.0.32.md](docs/releases/v0.0.32.md).

### Changed

- `Demo.Markdown()` renders the teaser list as `- **Title** - note` instead of `- **Title** — note`. No API change; regenerating a walkthrough changes one character per step.

## v0.0.31 - 2026-06-29

Markdown-native authoring: content lives in a sidecar `demo.md`, behavior stays
in Go, and a new CLI scaffolds and migrates walkthroughs. Additive — existing
inline demos are unaffected. Full notes: [docs/releases/v0.0.31.md](docs/releases/v0.0.31.md).

### Added

- Verbatim blocks in sidecar markdown via `verbatim="..."` fence attributes, single and multi-variant. (PR 72)
- `harness` package: `harness.Run(demo)` / `harness.SetupRenderer(demo)` wire the renderer/mode and `--doc bundle`/`--serve` in one call. (PR 73)
- `harness.WireRecipe` / `harness.SplitLines` authoring helpers. (PR 73)
- `--doc sidecar` renderer (`Demo.Sidecar()`): emit a demo's content as sidecar markdown, the inverse of `FromMarkdown`. (PR 74)
- `demokit` CLI: `init` and `new` scaffolding (`--kind=narrated|live|branching`) and `extract` for migrating Go walkthroughs. (PR 74)

### Changed

- `FilterArgs` strips demokit's complete flag set (`--record`, `--replay`, `--out`, `--serve`, `--input-timeout` added), drift-guarded against `RegisterFlags`. Explicit `BoolFlag("--serve")` still wins, so existing usage is unaffected. (PR 73)
- `examples/graph` and `examples/dungeon` use `harness.Run` (and gain `BorderHorizontalOnly` output). (PR 73)
