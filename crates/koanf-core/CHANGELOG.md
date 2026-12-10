# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.2](https://github.com/hushink/koanf-rs/compare/koanf-core-v0.1.1...koanf-core-v0.1.2) - 2026-12-10

### Other

- *(msrv)* raise MSRV to Rust 1.95
- *(readme)* refresh project and crate documentation

## [0.1.1](https://github.com/hushink/koanf-rs/compare/koanf-core-v0.1.0...koanf-core-v0.1.1) - 2026-11-20

### Other

- *(watch)* remove temporary watcher tracing
- *(watch)* timestamp watcher delivery
- *(watch)* trace channel delivery
- *(watch)* trace reload dispatch

## [0.1.0](https://github.com/hushink/koanf-rs/releases/tag/koanf-core-v0.1.0) - 2026-11-21

### Added

- layered configuration engine with immutable snapshots and atomic rebuilds
- ordered `Value`/`Map`, dotted paths, merge options, and change sets
- typed serde access, sections, and type-directed scalar coercion
- numeric array-index reads and `Error::InvalidIndex`
- runtime overrides, watch callbacks/channels, and a runtime-agnostic async
  watch stream
- runtime source inspection and removal, stopping removed layers' watchers
- snapshot validation hooks with `Error::Validation`
- the `Schema` trait with `redact_schema`, `validate_schema`, and typed schema access
- path-based debug redaction for config, snapshot, section, change set, and watch output
- optional `tracing` instrumentation
- async source loading with `AsyncSource`, `build_async`, and `load_async`
- optional atomic save helpers via the `atomic-save` feature
- snapshot and section rendering through the `Format` trait, including save
  helpers
- `no_std` support with `alloc` when default features are disabled; watch,
  save, and tracing remain `std`-only, and `Map` uses a deterministic FNV-1a
  hasher without `std`

### Fixed

- harden value equality and watch subscription races

### Other

- clarify override and watch contracts
