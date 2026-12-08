# Fasyslog: A fast syslog client written in Rust

> [!WARNING]
>
> Fasyslog is deprecated and is being archived. Development has moved to [`logforth-syslog`](https://docs.rs/logforth-syslog/0.1.0/logforth_syslog/) (part of [`fast/logforth`](https://github.com/fast/logforth)), which is the maintained standalone successor. Fasyslog 1.0.2 is the final planned release.

[![Crates.io][crates-badge]][crates-url]
[![Documentation][docs-badge]][docs-url]
[![MSRV 1.75][msrv-badge]](https://www.whatrustisit.com)
[![Apache 2.0 licensed][license-badge]][license-url]
[![Build Status][actions-badge]][actions-url]

[crates-badge]: https://img.shields.io/crates/v/fasyslog.svg
[crates-url]: https://crates.io/crates/fasyslog
[docs-badge]: https://docs.rs/fasyslog/badge.svg
[msrv-badge]: https://img.shields.io/badge/MSRV-1.75-green?logo=rust
[docs-url]: https://docs.rs/fasyslog
[license-badge]: https://img.shields.io/crates/l/fasyslog
[license-url]: LICENSE
[actions-badge]: https://github.com/fast/fasyslog/workflows/CI/badge.svg
[actions-url]:https://github.com/fast/fasyslog/actions?query=workflow%3ACI

## Description

Client library written in Rust to send messages to a Syslog server. Support implementations:

* RFC-3164 Formatter: [The BSD syslog Protocol](https://datatracker.ietf.org/doc/html/rfc3164)
* RFC-5424 Formatter: [The Syslog Protocol](https://datatracker.ietf.org/doc/html/rfc5424)
* `UdpSender`: [RFC 5426 - Transmission of Syslog Messages over UDP](https://datatracker.ietf.org/doc/html/rfc5426)
* `TcpSender`: [RFC 6587 - Transmission of Syslog Messages over TCP](https://datatracker.ietf.org/doc/html/rfc6587)
* `NativeTlsSender`: [RFC 5425 - Transport Layer Security (TLS) Transport Mapping for Syslog](https://datatracker.ietf.org/doc/html/rfc5425)
  * This implementation is based on [`native-tls`](https://crates.io/crates/native-tls) and requires features `native-tls` turned on.
* `RustlsSender`: [RFC 5425 - Transport Layer Security (TLS) Transport Mapping for Syslog](https://datatracker.ietf.org/doc/html/rfc5425)
    * This implementation is based on [`rustls`](https://crates.io/crates/rustls) and requires features `rustls` turned on.
* (unix only) Unix domain socket sender (datagram or stream)

## Migration

Replace `fasyslog` with [`logforth-syslog`](https://docs.rs/logforth-syslog/0.1.0/logforth_syslog/), which has no dependency on `logforth-core` and can be adopted directly by any Rust project:

```shell
cargo add logforth-syslog
```

Key differences when migrating from `fasyslog` to `logforth-syslog`:

* **Formatting is decoupled from transport**: construct a [`SyslogContext`](https://docs.rs/logforth-syslog/0.1.0/logforth_syslog/struct.SyslogContext.html) and format into a reusable `&mut Vec<u8>` buffer with [`format_rfc3164`](https://docs.rs/logforth-syslog/0.1.0/logforth_syslog/fn.format_rfc3164.html) or [`format_rfc5424`](https://docs.rs/logforth-syslog/0.1.0/logforth_syslog/fn.format_rfc5424.html) (taking an explicit `SystemTime`), then send via `UdpSender`, `TcpSender`, `TcpTlsSender`, `UnixDatagramSender`, `UnixStreamSender`, or `Sender`.
* **Caller-supplied TLS handshake**: the `rustls` and `native-tls` Cargo features are replaced by `TcpTlsSender::connect(addr, handshake)`, where your closure wraps each connected `std::net::TcpStream` with your TLS library of choice (defaulting to RFC 5425 `Framing::OctetCounting` with lazy reconnect).
* **POSIX syslog, constructors, and toolchain**: `logforth-syslog` adds a Unix `posix` module (`openlog`, `syslog`, `closelog`) via `libc`, drops the `*_well_known` and `BroadcastSender` convenience wrappers in favor of explicit endpoints and sockets, upgrades `jiff` to `1.0`, and raises the MSRV to Rust `1.91.0`.

If you want syslog integration with `log` or a structured logging pipeline, use [`logforth`](https://docs.rs/logforth/0.31.0/logforth/) with the `append-syslog` feature (or depend on [`logforth-append-syslog`](https://docs.rs/logforth-append-syslog/0.5.0/logforth_append_syslog/) directly) and configure `SocketSyslogBuilder` or `PosixSyslogBuilder`:

```shell
cargo add logforth --features append-syslog
```

See the [`logforth-syslog` documentation](https://docs.rs/logforth-syslog/0.1.0/logforth_syslog/) and [`logforth-append-syslog` documentation](https://docs.rs/logforth-append-syslog/0.5.0/logforth_append_syslog/) for runnable examples.

## Example

Check the [examples](examples) directory for more examples.

## Documentation

Read the online documents at https://docs.rs/fasyslog.

## Minimum Supported Rust Version (MSRV)

This crate is built against the latest stable release, and its minimum supported rustc version is 1.75.0.

The policy is that the minimum Rust version required to use this crate can be increased in minor version updates. For example, if Fasyslog 1.0 requires Rust 1.20.0, then Fasyslog 1.0.z for all values of z will also require Rust 1.20.0 or newer. However, Fasyslog 1.y for y > 0 may require a newer minimum version of Rust.

## License

This project is licensed under [Apache License, Version 2.0](LICENSE).
