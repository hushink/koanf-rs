# koanf-rs

[![Crates.io](https://img.shields.io/crates/v/koanf-rs.svg)](https://crates.io/crates/koanf-rs)
[![docs.rs](https://docs.rs/koanf-rs/badge.svg)](https://docs.rs/koanf-rs)
[![CI](https://github.com/hushink/koanf-rs/actions/workflows/ci.yml/badge.svg)](https://github.com/hushink/koanf-rs/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](https://github.com/hushink/koanf-rs/blob/main/LICENSE)

**为 Rust 打造的分层配置库：多源、多格式、类型安全、变更即重载。** 受 Go 语言
[koanf](https://github.com/knadh/koanf) 启发，但围绕 serde 与 Rust 类型系统
重新设计。

[English](README.md)

- 配置源：内存、类型化默认值、文件、目录、glob、环境变量、命令行、内联字节、
  HTTP(S)、Consul KV、Vault KV。
- 格式：JSON、TOML、YAML，可选 JSON5、HCL、dotenv、INI、RON。
- 不可变 `Arc` 快照、深度合并、运行时覆盖与层删除。
- `deserialize::<T>()`、`get::<T>(path)` 与 `Section` 类型化读取。
- 类型化 schema、敏感路径发现、验证与 Debug 脱敏。
- 回调、channel 与运行时无关的 async watch stream。
- 渲染、原子保存、`no_std` 核心与 WebAssembly 构建。
- 可扩展的 `Source` / `Format` / `Watchable` trait。

## 安装

```toml
[dependencies]
koanf-rs = "0.1"
serde = { version = "1", features = ["derive"] }
```

最小构建（不含内置格式与本地源）：

```bash
cargo add koanf-rs --no-default-features
```

## 快速开始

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

## 分层配置源

配置源按注册顺序合并，后者覆盖前者：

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

    // APP_SERVER__PORT=9090 覆盖文件与默认值。
    let port: u16 = config.get("server.port")?;
    println!("port = {port}");
    Ok(())
}
```

`Dir` 按相对路径字典序合并文件，并可用 `.recursive()` 递归。`Glob` 在根目录下
按 `*`（单段）与 `**`（递归）匹配。`set`/`delete` 设置的运行时覆盖最后应用，
并在 `reload` 后保留。

## 类型化读取与 Schema

```rust
let app: App = config.deserialize()?;
let port: u16 = config.get("server.port")?;
let optional = config.get_opt::<String>("missing")?; // None
let fallback: u16 = config.get_or("server.port", 8080)?;
```

`Section` 提供相对子配置视图。“缺失”与“显式 null”严格区分：`get_opt` 仅在
路径缺失时返回 `None`，显式 null 会正常反序列化为 `Option<T>`。

`derive` feature 重新导出 `KoanfSchema`，生成类型化 `Schema` 实现并发现敏感
路径：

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

`#[koanf(secret)]` 在 Debug 输出中隐藏字段；`#[koanf(nested)]` 合并嵌套 schema
的敏感路径；`#[koanf(rename = "...")]` 修改 schema 路径段。字段名不同时同时
使用 `#[serde(rename = "...")]`。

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

任一源变化都会重新读取全部源并重建快照；失败时保留最后一个可用快照并推送
`WatchEvent::Error`。启用 `async` 后可使用运行时无关的 `WatchStream`：

```rust
let (guard, mut events) = config.watch_stream()?;
while let Some(event) = events.recv().await {
    match event {
        WatchEvent::Changed { snapshot, changes } => { /* ... */ }
        WatchEvent::Error { error } => eprintln!("watch error: {error}"),
    }
}
```

`AsyncSource` 层只读取一次并成为静态层；需要持续刷新时请使用同步源或
`Watchable` 源。

## 配置源

| 源 | Feature | 说明 |
|---|---|---|
| `memory::Memory` / `confmap::ConfMap` | 始终可用 | 内存对象 |
| `structs::Structs` | 始终可用 | 任意 `serde::Serialize` 值作为类型化默认值 |
| `bytes::Bytes` | 始终可用 | 内联字节 + 显式格式 |
| `file::File` | `file` | 单文件；按扩展名推断或显式指定格式 |
| `dir::Dir` | `file` | 目录内文件按相对路径字典序合并；可选递归 |
| `glob::Glob` | `glob` | 根目录下的 glob 匹配；递归 watch |
| `env::Env` | `env` | 带前缀环境变量，`__` 分隔嵌套路径 |
| `args::Args` | `args` | `--key=value`、`--key value`、`--flag` |
| `http::Http` | `http` | HTTP(S)；条件请求、压缩、轮询 watch |
| `consul::Consul` | `consul` | Consul KV 前缀；嵌套键、token、轮询 watch |
| `vault::Vault` | `vault` | Vault KV v1/v2；token/namespace、轮询 watch |

## 格式

| 格式 | Feature | 说明 |
|---|---|---|
| `format::Json` | `json` | 严格 JSON；保留对象顺序 |
| `format::Json5` | `json5` | 注释、无引号键、单引号、尾随逗号、十六进制数字 |
| `format::Toml` | `toml` | TOML datetime 转为字符串 |
| `format::Hcl` | `hcl` | HCL attribute 与 block；表达式保留为插值字符串 |
| `format::Yaml` | `yaml` | 标准标量/序列/映射；自定义 tag 非一等支持 |
| `format::Dotenv` | `dotenv` | 扁平字符串 map；仅解析 |
| `format::Ini` | `ini` | 全局键位于根；section 嵌套；仅解析 |
| `format::Ron` | `ron` | Rusty Object Notation；可解析和渲染 |

所有格式统一解析为有序 `Value` 树；每个源必须有对象根。

## Feature flags

默认启用：`derive`、`json`、`toml`、`yaml`、`file`、`env`、`args`、`watch`。
可选：`json5`、`hcl`、`dotenv`、`ini`、`ron`、`glob`、`async`、`tracing`、
`atomic-save`、`http`、`consul`、`vault`。

```toml
[dependencies]
koanf-rs = { version = "0.1", features = ["json5", "hcl", "async", "http"] }
```

`memory`、`confmap`、`structs`、`bytes` 始终可用。

## `no_std` 与 WebAssembly

`koanf-rs` 面向 `std`，可构建到 `wasm32-unknown-unknown`。`no_std` 请直接使用
`koanf-core`：

```toml
[dependencies]
koanf-core = { version = "0.1", default-features = false }
```

`no_std` 下 watch、保存与 `tracing` 不可用；`Map` 使用确定性的 FNV-1a hasher，
请用 `Map::default()` 而不是 `Map::new()`。

## 文档

- [API 文档](https://docs.rs/koanf-rs)
- [仓库 README](https://github.com/hushink/koanf-rs#readme)
- [示例](https://github.com/hushink/koanf-rs/tree/main/crates/koanf-rs/examples)

MSRV：Rust 1.95（edition 2024）。
