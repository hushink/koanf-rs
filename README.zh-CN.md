# koanf-rs

[![CI](https://github.com/hushink/koanf-rs/actions/workflows/ci.yml/badge.svg)](https://github.com/hushink/koanf-rs/actions/workflows/ci.yml)
[![Crates.io](https://img.shields.io/crates/v/koanf-rs.svg)](https://crates.io/crates/koanf-rs)
[![docs.rs](https://docs.rs/koanf-rs/badge.svg)](https://docs.rs/koanf-rs)
[![MSRV](https://img.shields.io/badge/MSRV-1.92-blue.svg)](#msrv)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

**为 Rust 打造的分层配置库：多源、多格式、类型安全、变更即重载。** 受 Go 语言
[koanf](https://github.com/knadh/koanf) 启发，但围绕 Rust 的类型系统与 serde
重新设计。这是独立的 Rust 实现，不是官方移植版本。

[English](README.md)

## 为什么选择 koanf-rs？

- **分层就是 API。** 按优先级追加配置源；对象深度合并，后者覆盖前者，运行时
  覆盖在 `reload` 后仍然保留。
- **在边界处完成类型化。** 既可以把整份配置反序列化为 struct，也可以用
  `get::<T>(...)` 或 `Section` 读取单个路径。
- **Watch 不需要回调地狱。** 支持回调、channel 与运行时无关的 async stream；
  每次重建都会生成 `ChangeSet`。
- **失败时保持可用。** watch 重载失败会保留最后一个可用快照；验证器可以在
  非法快照对外可见之前拒绝它。
- **可扩展。** 在自己的 crate 中实现 `Source`、`Format` 或 `Watchable`；
  facade 的内置实现使用同一套公开 trait。
- **可移植且安全。** `koanf-core` 支持 `no_std + alloc`，facade 可构建到
  WebAssembly，库 crate 全部禁止 `unsafe`。

## 目录

- [快速开始](#快速开始)
- [分层配置源](#分层配置源)
- [配置源](#配置源)
- [格式](#格式)
- [语义](#语义)
- [类型化读取](#类型化读取)
- [Schema、验证与脱敏](#schema验证与脱敏)
- [Watch](#watch)
- [渲染与保存](#渲染与保存)
- [远程源](#远程源)
- [Feature flags](#feature-flags)
- [`no_std` 与 WebAssembly](#no_std-与-webassembly)
- [工作区与示例](#工作区与示例)
- [限制](#限制)

## 快速开始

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

安装完整 facade，或者从最小构建开始：

```bash
cargo add koanf-rs
cargo add koanf-rs --no-default-features   # 不含内置格式与本地源
```

## 分层配置源

配置源按注册顺序合并。典型顺序是：类型化默认值 → 可选文件 → 环境变量 →
命令行参数。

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

> [!NOTE]
> `set`/`delete` 设置的运行时覆盖永远最后应用，并在 `reload` 后保留。
> `source_names` 与 `remove_source` 可以查看或删除已注册的层；删除被监听层时
> 其 watcher 也会停止。

`Memory` 是内存 map 源，同时以 `confmap::ConfMap` 名称导出，方便熟悉 koanf
的用户迁移。

## 配置源

| 源 | Feature | 说明 |
|---|---|---|
| `memory::Memory` / `confmap::ConfMap` | 始终可用 | 内存对象 |
| `structs::Structs` | 始终可用 | 序列化任意 `serde::Serialize` 值；适合类型化默认值 |
| `bytes::Bytes` | 始终可用 | 内联字节 + 显式格式 |
| `file::File` | `file` | 单文件；按扩展名推断格式或显式指定 |
| `dir::Dir` | `file` | 目录内文件按相对路径字典序合并；可选递归 |
| `glob::Glob` | `glob` | 根目录下的 glob 匹配；递归 watch |
| `env::Env` | `env` | 带前缀的环境变量，`__` 分隔嵌套路径 |
| `args::Args` | `args` | `--key=value`、`--key value`、`--flag` |
| `http::Http` | `http` | HTTP(S)；条件请求、压缩、轮询 watch |
| `consul::Consul` | `consul` | Consul KV 前缀；嵌套键、token、轮询 watch |
| `vault::Vault` | `vault` | Vault KV v1/v2 secret；token/namespace、轮询 watch |

`Dir` 与 `Glob` 按字典序合并文件，因此 `10-base.toml` / `20-overrides.toml`
这样的命名可以提供确定的目录内分层。`*` 不跨 `/`；递归匹配使用 `**`。

## 格式

| 格式 | Feature | 说明 |
|---|---|---|
| `format::Json` | `json` | 严格 JSON；保留对象顺序 |
| `format::Json5` | `json5` | 注释、无引号键、单引号、尾随逗号、十六进制数字 |
| `format::Toml` | `toml` | TOML datetime 转为字符串 |
| `format::Hcl` | `hcl` | HCL attribute 与 block；表达式保留为插值字符串 |
| `format::Yaml` | `yaml` | 标准标量/序列/映射；自定义 tag 非一等支持 |
| `format::Dotenv` | `dotenv` | 扁平字符串 map；支持引号与 `${VAR}` 替换；仅解析 |
| `format::Ini` | `ini` | 全局键位于根；section 嵌套在名称下；仅解析 |
| `format::Ron` | `ron` | Rusty Object Notation；可解析和渲染 |

所有格式统一解析为有序 `Value` 树，每个源必须产生对象根。Dotenv 与 INI 的值
都是字符串；读取数值或布尔目标时会应用宽松转换。

## 语义

- **优先级**：按注册顺序合并，后者覆盖前者。运行时覆盖最后应用，并在
  `reload` 后保留。
- **合并**：对象深度合并；标量覆盖；数组默认整体替换。`MergeOptions` 可以
  配置数组追加/前插，以及 null 删除/忽略。
- **类型转换**：目标类型要求数值或布尔时，字符串会转换；`Coercion::Strict`
  可以关闭该行为。字符串字段永远不会收到转换后的值。
- **快照**：读取使用不可变 `Arc` 快照；`Config`、`Snapshot`、`Section` 均为
  `Send + Sync`，clone `Config` 共享同一状态。
- **错误**：单一、`#[non_exhaustive]` 的 `Error` 类型，携带源、格式、路径、
  转换、watch 与序列化上下文。用户输入不会导致 panic。

## 类型化读取

```rust
let app: App = config.deserialize()?;
let port: u16 = config.get("server.port")?;
let optional = config.get_opt::<String>("missing")?; // None
let fallback: u16 = config.get_or("server.port", 8080)?;

let database = config.section("database")?;
let url: String = database.get("url")?;
```

“缺失”与“显式 null”严格区分：`get` 在路径缺失时返回 `PathNotFound`；
`get_opt` 仅在路径缺失时返回 `None`；`get_or` 仅在路径缺失时使用默认值。
显式 null 会正常反序列化，因此 `Option<T>` 可以接收它。

遍历到数组时，数字段会作为索引（如 `servers.0.host`）；对象中的 `"0"` 仍是
普通键。数组覆盖必须替换整个数组。含点键使用 `Path::key("a.b")`。

## Schema、验证与脱敏

`derive` feature 重新导出 `KoanfSchema`。它会生成类型化 `Schema` 实现，并收集
字段上声明的敏感路径：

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

- `#[koanf(secret)]`：在 Debug 输出中隐藏该字段。
- `#[koanf(nested)]`：合并嵌套 schema 的敏感路径。
- `#[koanf(rename = "...")]`：修改 schema 路径段；字段名不同时同时使用
  `#[serde(rename = "...")]`。

验证器也可以是普通闭包，并在每次生成新快照时运行：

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

被拒绝的快照不会提交；watch 期间的验证失败会保留最后一个可用快照，并通过
`WatchEvent::Error` 推送。

脱敏作用于 `Config`、`Snapshot`、`Section`、`ChangeSet` 与 `WatchEvent` 的
`Debug` 输出。读取、渲染、保存，以及直接遍历 `Change` 仍会得到原值。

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

任一被监视源变化时，库会重新读取**全部**源、重建合并快照，并且只在结果确实
变化时推送变更集。

启用 `async` feature 后可以使用运行时无关的 stream：

```rust
let (guard, mut events) = config.watch_stream()?;
while let Some(event) = events.recv().await {
    match event {
        WatchEvent::Changed { snapshot, changes } => { /* ... */ }
        WatchEvent::Error { error } => eprintln!("watch error: {error}"),
    }
}
```

`WatchStream` 实现 `futures_core::Stream`；`recv` 是自带 async 方法，可配合任意
executor 使用。

> [!IMPORTANT]
> `AsyncSource` 层只读取一次，之后成为静态层；`reload` 与 watch 重建不会重新
> 执行异步读取。需要持续刷新时请使用同步源或 `Watchable` 源。

## 渲染与保存

JSON、JSON5、TOML、HCL、YAML 与 RON 可以把完整配置或 `Section` 渲染回字节：

```rust
use koanf_rs::format::{Json, Yaml};

let json = config.render(&Json)?;
let server_yaml = config.section("server")?.render(&Yaml)?;
```

无法表示的值会返回错误；例如 TOML 没有 null 类型，渲染 `Value::Null` 会返回
`Error::Render`。`Config::save`、`Snapshot::save` 与 `Section::save` 会在触碰
目标文件前完成渲染，因此格式错误不会改变已有文件。

启用 `atomic-save` 后，`save_atomic` 会先写入目标目录内的临时文件，再重命名
覆盖目标，并保留已有权限。读者与文件 watcher 不会看到写入一半的文件。

## 远程源

`http`、`consul` 与 `vault` feature 提供网络源，并支持轮询 watch：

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

`Http` 使用 `If-None-Match`/`If-Modified-Since`，并以 SHA-256 内容哈希作为
兜底。`Consul` 读取 KV 前缀并把 base64 值解码为嵌套对象。`Vault` 读取 KV v1
或 v2 secret；缺失 secret 可以用 `.optional()` 视为空层。

## Feature flags

| Feature | 默认 | 内容 |
|---|---|---|
| `derive` | 是 | `KoanfSchema` derive macro |
| `json` | 是 | `format::Json` |
| `json5` | 否 | `format::Json5` 与 `.json5` 识别 |
| `toml` | 是 | `format::Toml` |
| `hcl` | 否 | `format::Hcl` 与 `.hcl` 识别 |
| `yaml` | 是 | `format::Yaml` |
| `dotenv` | 否 | `format::Dotenv`；也会识别 `.env` 文件名 |
| `ini` | 否 | `format::Ini` 与 `.ini` 识别 |
| `ron` | 否 | `format::Ron` 与 `.ron` 识别 |
| `file` | 是 | `file::File` 与 `dir::Dir` |
| `glob` | 否 | `glob::Glob`；隐含 `file` |
| `env` | 是 | `env::Env` |
| `args` | 是 | `args::Args` |
| `watch` | 是 | 通过 `notify` 监听文件与目录；隐含 `file` |
| `async` | 否 | `Config::watch_stream` / `WatchStream` |
| `tracing` | 否 | `koanf-core` 中的 `tracing` debug/warn 埋点 |
| `atomic-save` | 否 | 基于同目录临时文件的 `save_atomic` |
| `http` | 否 | `http::Http`，reqwest + rustls |
| `consul` | 否 | `consul::Consul`，reqwest + base64 |
| `vault` | 否 | `vault::Vault`，KV v1/v2 |

`memory`、`confmap`、`structs`、`bytes` 始终可用。

## `no_std` 与 WebAssembly

`koanf-core` 支持带 `alloc` 的 `no_std` 目标：

```toml
[dependencies]
koanf-core = { version = "0.1", default-features = false }
```

该模式下可用：Value/Path 模型、合并、diff、快照、serde 类型化读取、运行时
覆盖与同步配置引擎。watch、保存与 `tracing` 需要默认的 `std` feature。

> [!TIP]
> 无 `std` 时 `Map` 使用确定性的 FNV-1a hasher。请用 `Map::default()` 创建
> 空 map，而不是 `Map::new()`。

`koanf-rs` facade 面向 `std`，可直接构建到 WebAssembly：

```bash
cargo check -p koanf-rs --target wasm32-unknown-unknown
```

浏览器环境请只启用运行时确实可用的源与格式；文件系统、环境变量、命令行和
原生 HTTP 源在浏览器里不可用。

## 工作区与示例

| Crate | 职责 |
|---|---|
| `koanf-core` | Value/Path 模型、合并与 diff、serde 提取、快照、watch 引擎 |
| `koanf-derive` | `KoanfSchema` derive macro |
| `koanf-rs` | 面向用户的 facade，包含内置源与格式 |

扩展作者可以依赖 `koanf-core`，实现 `Source`、`Format` 或 `Watchable`。

可运行示例位于仓库中：

```bash
cargo run -p koanf-rs --example basic
cargo run -p koanf-rs --example typed --features file,env,args,toml
cargo run -p koanf-rs --example layered --features file,env,args,toml
cargo run -p koanf-rs --example watch --features watch,toml
```

完整 API 见 [docs.rs](https://docs.rs/koanf-rs)。

## 限制

- `koanf-rs` facade 及其内置的本地/网络源都需要 `std`；`no_std` 目标请直接使用
  `koanf-core`。
- `AsyncSource` 层只读取一次；目前不支持 async 源 watch。
- HTTP、Consul 与 Vault 通过轮询刷新，不是服务端推送。
- 未包含 S3 与 etcd 源。

## MSRV

Rust 1.92（edition 2024）。
