# koanf-rs

[![Crates.io](https://img.shields.io/crates/v/koanf-rs.svg)](https://crates.io/crates/koanf-rs)
[![docs.rs](https://docs.rs/koanf-rs/badge.svg)](https://docs.rs/koanf-rs)
[![CI](https://github.com/hushink/koanf-rs/actions/workflows/ci.yml/badge.svg)](https://github.com/hushink/koanf-rs/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](https://github.com/hushink/koanf-rs/blob/main/LICENSE)

**Layered configuration for Rust: many sources, many formats, typed access, and
reload-on-change.** Inspired by Go's [koanf](https://github.com/knadh/koanf);
an independent Rust implementation built around serde.

[简体中文](README.zh-CN.md)

- Sources: memory, typed defaults, files, directories, globs, environment
  variables, CLI arguments, inline bytes, HTTP(S), Consul KV, and Vault KV.
- Formats: JSON, TOML, and YAML, plus optional JSON5, HCL, dotenv, INI, and RON.
- Immutable `Arc` snapshots, deep merge, runtime overrides, and layer removal.
- Typed access with `deserialize::<T>()`, `get::<T>(path)`, and `Section` views.
- Schemas with secret-path discovery, validation, and debug redaction.
- Callback, channel, and runtime-agnostic async watch streams.
- Rendering and atomic saves, plus a `no_std` core and WebAssembly builds.
- Extension traits for custom sources, formats, and watch backends.

## Install

```toml
[dependencies]
koanf-rs = "0.1"
serde = { version = "1", features = ["derive"] }
```

Minimal build without built-in formats or local sources:

```bash
cargo add koanf-rs --no-default-features
```

## Quick start

```rust
use koanf_rs::memory::Memory;
use koanf_rs::prelude::*;
use serde::Deserialize;

#[derive(Debug, Deserialize)]
struct App {
    server: Server,
}

#[derive(Debug, Deserialize)]
struct Server {
    host: String,
    port: u16,
}

fn main() -> Result<()> {
    let config = Config::builder()
        .source(Memory::from_iter([
            ("server.host", Value::from("localhost")),
            ("server.port", Value::from(8080)),
        ])?)
        .build()?;

    let app: App = config.deserialize()?;
    assert_eq!(app.server.port, 8080);
    Ok(())
}
```

## Layered sources

Sources are merged in registration order; later sources win:

```rust
use koanf_rs::args::Args;
use koanf_rs::env::Env;
use koanf_rs::file::File;
use koanf_rs::prelude::*;
use koanf_rs::structs::Structs;
use serde::{Deserialize, Serialize};

#[derive(Debug, Serialize, Deserialize)]
struct Defaults {
    server: Server,
}

#[derive(Debug, Serialize, Deserialize)]
struct Server {
    host: String,
    port: u16,
}

fn main() -> Result<()> {
    let config = Config::builder()
        .source(Structs::new(Defaults {
            server: Server {
                host: "localhost".to_owned(),
                port: 8080,
            },
        })?)
        .source(File::new("config.toml").optional())
        .source(Env::prefixed("APP_"))
        .source(Args::new())
        .build()?;

    // APP_SERVER__PORT=9090 wins over the file and defaults.
    let port: u16 = config.get("server.port")?;
    println!("port = {port}");
    Ok(())
}
```

`Dir` merges files in lexicographic relative-path order and can recurse with
`.recursive()`. `Glob` matches paths under a root with `*` (single segment) and
`**` (recursive). Runtime overrides set with `set`/`delete` apply last and
survive `reload`.

## Typed access and schemas

```rust
let app: App = config.deserialize()?;
let port: u16 = config.get("server.port")?;
let optional = config.get_opt::<String>("missing")?; // None
let fallback: u16 = config.get_or("server.port", 8080)?;
```

`Section` provides a relative view for sub-configurations. Missing paths and
explicit `null` values are distinct: `get_opt` returns `None` only for a missing
path, while an explicit null deserializes normally into `Option<T>`.

The `derive` feature re-exports `KoanfSchema`. It generates a typed `Schema`
implementation and discovers secret paths:

```rust
use koanf_rs::file::File;
use koanf_rs::prelude::*;
use serde::Deserialize;

#[derive(Deserialize, koanf_rs::KoanfSchema)]
struct App {
    port: u16,
    #[koanf(secret)]
    token: String,
    #[koanf(nested)]
    database: Database,
}

#[derive(Deserialize, koanf_rs::KoanfSchema)]
struct Database {
    host: String,
    #[koanf(secret)]
    password: String,
}

let config = Config::builder()
    .source(File::new("config.toml"))
    .redact_schema::<App>()
    .validate_schema::<App>()
    .build()?;

let app: App = config.schema()?;
```

`#[koanf(secret)]` redacts a field in `Debug` output; `#[koanf(nested)]` merges
paths from a nested schema; `#[koanf(rename = "...")]` changes a schema path
segment. Add `#[serde(rename = "...")]` when the wire name differs.

## Watch

```rust
use koanf_rs::file::File;
use koanf_rs::prelude::*;

fn main() -> Result<()> {
    let config = Config::builder()
        .watched(File::new("config.toml"))
        .build()?;

    let (guard, events) = config.watch_channel()?;
    for event in events {
        match event {
            WatchEvent::Changed { snapshot, changes } => {
                println!(
                    "host = {:?}, {} change(s)",
                    snapshot.get::<String>("server.host"),
                    changes.len()
                );
            }
            WatchEvent::Error { error } => {
                eprintln!("watch error (keeping last good snapshot): {error}");
            }
        }
    }

    drop(guard);
    Ok(())
}
```

A change re-reads all sources and rebuilds the merged snapshot. Failures keep the
last good snapshot and emit `WatchEvent::Error`. Enable `async` for a
runtime-agnostic `WatchStream`:

```rust
let (guard, mut events) = config.watch_stream()?;
while let Some(event) = events.recv().await {
    match event {
        WatchEvent::Changed { snapshot, changes } => { /* ... */ }
        WatchEvent::Error { error } => eprintln!("watch error: {error}"),
    }
}
```

`AsyncSource` layers are read once and become static; use a synchronous or
`Watchable` source for ongoing refresh.

## Sources

| Source | Feature | Description |
|---|---|---|
| `memory::Memory` / `confmap::ConfMap` | always | In-memory object |
| `structs::Structs` | always | Typed defaults from any `serde::Serialize` value |
| `bytes::Bytes` | always | Inline bytes with an explicit format |
| `file::File` | `file` | Single file; format from extension or explicit |
| `dir::Dir` | `file` | Directory merged in relative-path order; optional recursive |
| `glob::Glob` | `glob` | Glob matches under a root; recursive watch |
| `env::Env` | `env` | Prefixed environment variables with `__` paths |
| `args::Args` | `args` | `--key=value`, `--key value`, and `--flag` |
| `http::Http` | `http` | HTTP(S); conditional GETs, compression, polling watch |
| `consul::Consul` | `consul` | Consul KV prefix; nested keys, token, polling watch |
| `vault::Vault` | `vault` | Vault KV v1/v2; token/namespace, polling watch |

## Formats

| Format | Feature | Notes |
|---|---|---|
| `format::Json` | `json` | Strict JSON; object order preserved |
| `format::Json5` | `json5` | Comments, unquoted keys, single quotes, trailing commas, hex numbers |
| `format::Toml` | `toml` | TOML datetimes become strings |
| `format::Hcl` | `hcl` | HCL attributes and blocks; expressions become interpolation strings |
| `format::Yaml` | `yaml` | Standard scalars/sequences/mappings; custom tags are not first-class |
| `format::Dotenv` | `dotenv` | Flat string map; parse-only |
| `format::Ini` | `ini` | Global keys at the root; sections nest under their names; parse-only |
| `format::Ron` | `ron` | Rusty Object Notation; render and parse |

All formats parse into one ordered `Value` tree; every source must have an
object root.

## Feature flags

`derive`, `json`, `toml`, `yaml`, `file`, `env`, `args`, and `watch` are enabled
by default. Optional features: `json5`, `hcl`, `dotenv`, `ini`, `ron`, `glob`,
`async`, `tracing`, `atomic-save`, `http`, `consul`, and `vault`.

```toml
[dependencies]
koanf-rs = { version = "0.1", features = ["json5", "hcl", "async", "http"] }
```

`memory`, `confmap`, `structs`, and `bytes` are always available.

## `no_std` and WebAssembly

`koanf-rs` targets `std` and builds for `wasm32-unknown-unknown`. For `no_std`,
use the `koanf-core` crate directly:

```toml
[dependencies]
koanf-core = { version = "0.1", default-features = false }
```

In `no_std` builds, watching, saving, and `tracing` are unavailable, and `Map`
uses a deterministic FNV-1a hasher; use `Map::default()` instead of `Map::new()`.

## Documentation

- [API documentation](https://docs.rs/koanf-rs)
- [Repository README](https://github.com/hushink/koanf-rs#readme)
- [Examples](https://github.com/hushink/koanf-rs/tree/main/crates/koanf-rs/examples)

MSRV: Rust 1.95 (edition 2024).
