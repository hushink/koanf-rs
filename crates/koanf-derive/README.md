# koanf-derive

[![Crates.io](https://img.shields.io/crates/v/koanf-derive.svg)](https://crates.io/crates/koanf-derive)
[![docs.rs](https://docs.rs/koanf-derive/badge.svg)](https://docs.rs/koanf-derive)
[![CI](https://github.com/hushink/koanf-rs/actions/workflows/ci.yml/badge.svg)](https://github.com/hushink/koanf-rs/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](https://github.com/hushink/koanf-rs/blob/main/LICENSE)

Derive macro for typed [koanf-rs](https://crates.io/crates/koanf-rs)
configuration schemas.

`KoanfSchema` generates a `Schema` implementation for a serde-deserializable
struct. The implementation records the schema name and discovers nested secret
paths declared on fields.

Most users get the macro through the `koanf-rs` facade with its default
`derive` feature. Depend on `koanf-derive` directly only when you want the macro
without the facade.

```toml
[dependencies]
koanf-derive = "0.1"
koanf-core = "0.1"
serde = { version = "1", features = ["derive"] }
```

## Example

```rust
use koanf_derive::KoanfSchema;
use serde::Deserialize;

#[derive(Deserialize, KoanfSchema)]
struct App {
    port: u16,
    #[koanf(secret)]
    token: String,
    #[koanf(nested)]
    database: Database,
}

#[derive(Deserialize, KoanfSchema)]
struct Database {
    host: String,
    #[koanf(secret)]
    password: String,
}
```

The generated implementation reports `token` and `database.password` as secret
paths. With `koanf-rs`, those paths feed `redact_schema` and `validate_schema`:

```rust
use koanf_rs::prelude::*;

let config = Config::builder()
    .source(koanf_rs::file::File::new("config.toml"))
    .redact_schema::<App>()
    .validate_schema::<App>()
    .build()?;

let app: App = config.schema()?;
```

## Attributes

| Attribute | Effect |
|---|---|
| `#[koanf(secret)]` | Marks the field as sensitive for debug redaction |
| `#[koanf(nested)]` | Merges secret paths from a nested `Schema` field |
| `#[koanf(rename = "...")]` | Replaces the schema path segment for this field |

`rename` affects only schema paths and secret-path collection. When the serde
wire name also differs, add `#[serde(rename = "...")]` to the field.

Fields without `#[koanf(nested)]` are treated as ordinary serialized values.
Nested schemas must implement `Schema`; deriving `KoanfSchema` on the nested
type provides it.

## Documentation

- [API documentation](https://docs.rs/koanf-derive)
- [koanf-rs documentation](https://docs.rs/koanf-rs)
- [Repository README](https://github.com/hushink/koanf-rs#readme)

MSRV: Rust 1.92 (edition 2024).
