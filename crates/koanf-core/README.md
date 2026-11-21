# koanf-core

[![Crates.io](https://img.shields.io/crates/v/koanf-core.svg)](https://crates.io/crates/koanf-core)
[![docs.rs](https://docs.rs/koanf-core/badge.svg)](https://docs.rs/koanf-core)
[![CI](https://github.com/hushink/koanf-rs/actions/workflows/ci.yml/badge.svg)](https://github.com/hushink/koanf-rs/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](https://github.com/hushink/koanf-rs/blob/main/LICENSE)

The engine behind [koanf-rs](https://crates.io/crates/koanf-rs): values, paths,
layered merging, typed serde extraction, immutable snapshots, runtime overrides,
and the extension traits used by sources, formats, and watchers.

Most applications should use the `koanf-rs` facade, which re-exports this crate
and adds built-in sources and formats. Depend on `koanf-core` directly when you
are writing an integration, a custom source, or a `no_std` application.

## What is included

- Ordered `Value`/`Map` model and dotted `Path` handling.
- Deep merge with configurable array and null behavior.
- Snapshot diffing with redacted `ChangeSet` debug output.
- Typed access through `deserialize`, `get`, `get_opt`, `get_or`, and `Section`.
- `Schema`, validation hooks, and path-based debug redaction.
- Runtime overrides that survive `reload`.
- Immutable `Arc` snapshots shared across `Config` clones.
- Watch dispatch, callbacks, channels, and async watch streams (`std`).
- Rendering, plus save helpers on `std`.
- `Source`, `Format`, `Watchable`, and `AsyncSource` extension traits.

## Install

```toml
[dependencies]
koanf-core = "0.1"
serde = { version = "1", features = ["derive"] }
```

## Example

```rust
use koanf_core::{Config, Map, Result, Source, Value};
use serde::Deserialize;

struct Memory(Map);

impl Source for Memory {
    fn name(&self) -> &str {
        "memory"
    }

    fn read(&self) -> Result<Map> {
        Ok(self.0.clone())
    }
}

#[derive(Debug, Deserialize)]
struct Server {
    host: String,
    port: u16,
}

fn main() -> Result<()> {
    let map: Map = [
        ("host".to_owned(), Value::from("localhost")),
        ("port".to_owned(), Value::from(8080)),
    ]
    .into_iter()
    .collect();

    let config = Config::builder().source(Memory(map)).build()?;
    let server: Server = config.deserialize()?;
    assert_eq!(server.port, 8080);
    Ok(())
}
```

## `no_std`

The crate supports `no_std` targets with `alloc`:

```toml
[dependencies]
koanf-core = { version = "0.1", default-features = false }
```

The value model, paths, merging, diffing, snapshots, typed serde access, runtime
overrides, and the synchronous configuration engine work without `std`.
Watching, saving, and `tracing` require the default `std` feature.

> [!TIP]
> Without `std`, `Map` uses a deterministic FNV-1a hasher. Create empty maps
> with `Map::default()` instead of `Map::new()`.

## Extension traits

Implement `Source` to provide configuration data, `Format` to parse and render
bytes, or `Watchable` to receive source-change notifications. `AsyncSource`
adds a one-shot async read for build-time or runtime loading.

The facade's built-in sources and formats use these same traits, so integrations
can stay independent of the facade.

## Documentation

- [API documentation](https://docs.rs/koanf-core)
- [Repository README](https://github.com/hushink/koanf-rs#readme)
- [koanf-rs facade](https://crates.io/crates/koanf-rs)

MSRV: Rust 1.92 (edition 2024).
