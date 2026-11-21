# koanf-rs

[![CI](https://github.com/hushink/koanf-rs/actions/workflows/ci.yml/badge.svg)](https://github.com/hushink/koanf-rs/actions/workflows/ci.yml)
[![Crates.io](https://img.shields.io/crates/v/koanf-rs.svg)](https://crates.io/crates/koanf-rs)
[![docs.rs](https://docs.rs/koanf-rs/badge.svg)](https://docs.rs/koanf-rs)
[![MSRV](https://img.shields.io/badge/MSRV-1.92-blue.svg)](#msrv)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

**Layered configuration for Rust: many sources, many formats, typed access, and
reload-on-change.** Inspired by Go's [koanf](https://github.com/knadh/koanf),
but built around Rust's type system and serde. This is an independent
implementation, not an official port.

[简体中文](README.zh-CN.md)

## Why koanf-rs?

- **Layers are the API.** Append sources in priority order. Objects merge
  deeply, later layers win, and runtime overrides survive `reload`.
- **Typed at the edge.** Deserialize the whole configuration into a struct or
  read individual paths with `get::<T>(...)` and `Section` views.
- **Watch without callback spaghetti.** Register a callback, a channel, or a
  runtime-agnostic async stream. Every rebuild produces a `ChangeSet`.
- **Fail safe.** Watched reloads keep the last good snapshot. Invalid snapshots
  can be rejected by validators before they become visible.
- **Extensible by design.** Implement `Source`, `Format`, or `Watchable` in your
  own crate; the facade's built-ins use the same public traits.
- **Portable and safe.** `koanf-core` works on `no_std + alloc` targets, the
  facade builds for WebAssembly, and the library crates forbid `unsafe`.

## Contents

- [Quick start](#quick-start)
- [Layered sources](#layered-sources)
- [Sources](#sources)
- [Formats](#formats)
- [Semantics](#semantics)
- [Typed access](#typed-access)
- [Schemas, validation, and redaction](#schemas-validation-and-redaction)
- [Watching](#watching)
- [Rendering and saving](#rendering-and-saving)
- [Remote sources](#remote-sources)
- [Feature flags](#feature-flags)
- [`no_std` and WebAssembly](#no_std-and-webassembly)
- [Workspace and examples](#workspace-and-examples)
- [Limitations](#limitations)

## Quick start

```toml
[dependencies]
koanf-rs = "0.1"
serde = { version = "1", features = ["derive"] }
```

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

Install just the facade, or start from a minimal build:

```bash
cargo add koanf-rs
cargo add koanf-rs --no-default-features   # no built-in formats or local sources
```

## Layered sources

Sources are merged in registration order. A typical setup puts typed defaults
first, then an optional file, environment variables, and CLI arguments:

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

    // APP_SERVER__PORT=9090 wins over the file and the defaults.
    let port: u16 = config.get("server.port")?;
    println!("port = {port}");
    Ok(())
}
```

> [!NOTE]
> Runtime overrides set with `set`/`delete` always apply last and survive
> `reload`. `source_names` and `remove_source` inspect or remove registered
> layers; removing a watched layer also stops its watcher.

`Memory` is the in-memory map source and is also exported as
`confmap::ConfMap` for koanf familiarity.

## Sources

| Source | Feature | Description |
|---|---|---|
| `memory::Memory` / `confmap::ConfMap` | always | In-memory object |
| `structs::Structs` | always | Serializes any `serde::Serialize` value; ideal for typed defaults |
| `bytes::Bytes` | always | Inline bytes with an explicit format |
| `file::File` | `file` | Single file; format inferred from extension or set explicitly |
| `dir::Dir` | `file` | Directory merged in relative-path order; optional recursive |
| `glob::Glob` | `glob` | Glob-pattern matches under a root directory; recursive watch |
| `env::Env` | `env` | Prefixed environment variables with `__`-separated paths |
| `args::Args` | `args` | `--key=value`, `--key value`, and `--flag` forms |
| `http::Http` | `http` | HTTP(S); conditional GETs, compression, polling watch |
| `consul::Consul` | `consul` | Consul KV prefix; nested keys, token/auth, polling watch |
| `vault::Vault` | `vault` | Vault KV v1/v2 secret; token/namespace, polling watch |

`Dir` and `Glob` merge files lexicographically, so names such as
`10-base.toml` and `20-overrides.toml` give deterministic intra-directory
layering. `*` does not cross `/`; use `**` for recursive globs.

## Formats

| Format | Feature | Notes |
|---|---|---|
| `format::Json` | `json` | Strict JSON; object order preserved |
| `format::Json5` | `json5` | Comments, unquoted keys, single quotes, trailing commas, hex numbers |
| `format::Toml` | `toml` | TOML datetimes become strings |
| `format::Hcl` | `hcl` | HCL attributes and blocks; expressions become interpolation strings |
| `format::Yaml` | `yaml` | Standard scalars/sequences/mappings; custom tags are not first-class |
| `format::Dotenv` | `dotenv` | Flat string map; quoting and `${VAR}` substitution; parse-only |
| `format::Ini` | `ini` | Global keys at the root; sections nest under their names; parse-only |
| `format::Ron` | `ron` | Rusty Object Notation; render and parse |

Every format parses into the same ordered `Value` tree, and every source must
produce an object root. Dotenv and INI values are strings; lenient coercion
applies when a numeric or boolean target is requested.

## Semantics

- **Precedence**: sources merge in registration order; later sources win.
  Runtime overrides apply last and survive `reload`.
- **Merge**: objects merge deeply; scalars replace; arrays replace by default.
  `MergeOptions` can append or prepend arrays and delete or ignore nulls.
- **Coercion**: strings convert to numeric or boolean targets when requested.
  `Coercion::Strict` disables this; string fields never receive converted values.
- **Snapshots**: reads use immutable `Arc` snapshots. `Config`, `Snapshot`, and
  `Section` are `Send + Sync`, and clones of a `Config` share state.
- **Errors**: one non-exhaustive `Error` type with source, format, path,
  coercion, watch, and serialization context. User input does not panic.

## Typed access

```rust
let app: App = config.deserialize()?;
let port: u16 = config.get("server.port")?;
let optional = config.get_opt::<String>("missing")?; // None
let fallback: u16 = config.get_or("server.port", 8080)?;

let database = config.section("database")?;
let url: String = database.get("url")?;
```

Missing paths and explicit `null` values are distinct: `get` reports
`PathNotFound`; `get_opt` returns `None` only for a missing path; `get_or` uses
its default only for a missing path. An explicit null deserializes normally, so
`Option<T>` accepts it.

Numeric segments index arrays when traversal reaches one
(`servers.0.host`). Object keys such as `"0"` remain ordinary keys, and array
overrides replace the whole array. Use `Path::key("a.b")` for a literal dotted
key.

## Schemas, validation, and redaction

The `derive` feature re-exports `KoanfSchema`. It generates a typed `Schema`
implementation and collects secret paths from annotated fields:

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

- `#[koanf(secret)]` marks a field for debug redaction.
- `#[koanf(nested)]` merges secret paths from a nested schema.
- `#[koanf(rename = "...")]` changes the schema path segment; combine it with
  `#[serde(rename = "...")]` when the wire name differs.

Validators can also be plain closures and run on every new snapshot:

```rust
use koanf_rs::file::File;
use koanf_rs::prelude::*;

let config = Config::builder()
    .source(File::new("config.toml"))
    .validate(|snapshot| {
        let port: u16 = snapshot.get("server.port")?;
        if port == 0 {
            return Err(Error::validation("server.port must be non-zero"));
        }
        Ok(())
    })
    .build()?;
```

Rejected snapshots are never committed. During watching, the last good snapshot
stays visible and the failure is delivered as `WatchEvent::Error`.

Redaction applies to `Debug` output for `Config`, `Snapshot`, `Section`,
`ChangeSet`, and `WatchEvent`. Reads, rendering, saving, and direct iteration
over `Change` values still return the originals.

## Watching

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

A change to any watched source re-reads **all** sources, rebuilds the merged
snapshot, and emits a change set only when the result differs.

Enable the `async` feature for a runtime-agnostic stream:

```rust
let (guard, mut events) = config.watch_stream()?;
while let Some(event) = events.recv().await {
    match event {
        WatchEvent::Changed { snapshot, changes } => { /* ... */ }
        WatchEvent::Error { error } => eprintln!("watch error: {error}"),
    }
}
```

`WatchStream` implements `futures_core::Stream`; `recv` is an inherent async
method, so any executor works.

> [!IMPORTANT]
> `AsyncSource` layers are read once and become static. `reload` and watch
> rebuilds do not re-run them. Use a synchronous or `Watchable` source when
> ongoing refresh is required.

## Rendering and saving

JSON, JSON5, TOML, HCL, YAML, and RON can render complete configurations and
sections:

```rust
use koanf_rs::format::{Json, Yaml};

let json = config.render(&Json)?;
let server_yaml = config.section("server")?.render(&Yaml)?;
```

Formats reject values they cannot represent; for example, TOML has no null type,
so rendering `Value::Null` returns `Error::Render`. `Config::save`,
`Snapshot::save`, and `Section::save` render before touching the target, so a
format error leaves the existing file unchanged.

With the `atomic-save` feature, `save_atomic` writes a temporary file in the
target directory and renames it over the destination, preserving existing
permissions. Readers and file watchers never observe a partially written file.

## Remote sources

The `http`, `consul`, and `vault` features add network-backed sources with
polling watch support:

```rust
use koanf_rs::http::Http;
use koanf_rs::prelude::*;
use std::time::Duration;

let source = Http::new("https://example.com/config.json")?
    .header("X-Api-Key", "secret")?
    .timeout(Duration::from_secs(10))
    .poll_interval(Duration::from_secs(30));

let config = Config::builder().watched(source).build()?;
```

`Http` uses `If-None-Match`/`If-Modified-Since` and a SHA-256 content hash
fallback. `Consul` reads a KV prefix and decodes base64 values into nested
objects. `Vault` reads KV v1 or v2 secrets; use `.optional()` when a missing
secret should be an empty layer.

## Feature flags

| Feature | Default | Enables |
|---|---|---|
| `derive` | yes | `KoanfSchema` derive macro |
| `json` | yes | `format::Json` |
| `json5` | no | `format::Json5` and `.json5` detection |
| `toml` | yes | `format::Toml` |
| `hcl` | no | `format::Hcl` and `.hcl` detection |
| `yaml` | yes | `format::Yaml` |
| `dotenv` | no | `format::Dotenv`; also detects `.env` file names |
| `ini` | no | `format::Ini` and `.ini` detection |
| `ron` | no | `format::Ron` and `.ron` detection |
| `file` | yes | `file::File` and `dir::Dir` |
| `glob` | no | `glob::Glob`; implies `file` |
| `env` | yes | `env::Env` |
| `args` | yes | `args::Args` |
| `watch` | yes | File and directory watching via `notify`; implies `file` |
| `async` | no | `Config::watch_stream` / `WatchStream` |
| `tracing` | no | `tracing` debug/warn instrumentation in `koanf-core` |
| `atomic-save` | no | `save_atomic` helpers using a same-directory temp file |
| `http` | no | `http::Http`, reqwest + rustls |
| `consul` | no | `consul::Consul`, reqwest + base64 |
| `vault` | no | `vault::Vault`, KV v1/v2 |

`memory`, `confmap`, `structs`, and `bytes` are always available.

## `no_std` and WebAssembly

`koanf-core` supports `no_std` targets with `alloc`:

```toml
[dependencies]
koanf-core = { version = "0.1", default-features = false }
```

The value/path model, merging, diffing, snapshots, typed serde access, runtime
overrides, and synchronous configuration engine work without `std`. Watching,
saving, and `tracing` require the default `std` feature.

> [!TIP]
> Without `std`, `Map` uses a deterministic FNV-1a hasher. Create empty maps
> with `Map::default()` instead of `Map::new()`.

The `koanf-rs` facade targets `std` and builds for WebAssembly:

```bash
cargo check -p koanf-rs --target wasm32-unknown-unknown
```

In browser builds, enable only the sources and formats that make sense at
runtime; filesystem, environment, CLI, and native HTTP sources are unavailable.

## Workspace and examples

| Crate | Role |
|---|---|
| `koanf-core` | Value/path model, merge and diff, serde extraction, snapshots, watch engine |
| `koanf-derive` | `KoanfSchema` derive macro |
| `koanf-rs` | User-facing facade with built-in sources and formats |

Extension authors can depend on `koanf-core` directly and implement `Source`,
`Format`, or `Watchable`.

Runnable examples live in the repository:

```bash
cargo run -p koanf-rs --example basic
cargo run -p koanf-rs --example typed --features file,env,args,toml
cargo run -p koanf-rs --example layered --features file,env,args,toml
cargo run -p koanf-rs --example watch --features watch,toml
```

See the [API documentation](https://docs.rs/koanf-rs) for the full surface and
crate-level extension details.

## Limitations

- The `koanf-rs` facade and its built-in local/network sources require `std`.
  Use `koanf-core` directly for `no_std` targets.
- `AsyncSource` layers are read once; async source watching is not implemented.
- HTTP, Consul, and Vault refresh by polling, not push notifications.
- S3 and etcd sources are not included.

## MSRV

Rust 1.92 (edition 2024).
