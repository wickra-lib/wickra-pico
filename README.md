<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Pico — Wickra's O(1) indicator core running bare-metal on a $5 Raspberry Pi Pico" width="100%"></a>
</p>

[![Built on Wickra](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-pico/built-on.svg)](https://github.com/wickra-lib/wickra)
[![Status](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-pico/status.svg)](https://github.com/wickra-lib/wickra-pico)
[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-pico/ci.svg)](https://github.com/wickra-lib/wickra-pico/actions/workflows/ci.yml)
[![CodeQL](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-pico/codeql.svg)](https://github.com/wickra-lib/wickra-pico/actions/workflows/codeql.yml)
[![GitHub release](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-pico/release.svg)](https://github.com/wickra-lib/wickra-pico/releases/latest)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-pico/license.svg)](#license)
[![OpenSSF Scorecard](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-pico/scorecard.svg)](https://scorecard.dev/viewer/?uri=github.com/wickra-lib/wickra-pico)
[![OpenSSF Best Practices](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-pico/best-practices.svg)](https://www.bestpractices.dev/projects/18854)
[![Build provenance](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-pico/provenance.svg)](https://github.com/wickra-lib/wickra-pico/attestations)
[![Docs](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-pico/docs.svg)](https://pico.wickra.org)
[![Firmware](https://github.com/wickra-lib/wickra-pico/actions/workflows/firmware.yml/badge.svg)](https://github.com/wickra-lib/wickra-pico/actions/workflows/firmware.yml)
[![Cross-target deterministic](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-pico/cross-target.svg)](docs/DETERMINISM.md)

---

**Wickra's O(1) indicator core running bare-metal on a $5 Raspberry Pi Pico — the LED blinks on the EMA cross.**

The whole firmware loop and the flashing steps are on **[pico.wickra.org](https://pico.wickra.org)**; what an EMA is and how it warms up is on [docs.wickra.org](https://docs.wickra.org/Indicators/Indicator-Ema). The indicator code is that of [wickra-embed](https://github.com/wickra-lib/wickra-embed): no operating system, no allocator, no heap.

<!-- DEMO GIF: LED blinks on the EMA(9)/EMA(21) cross (added in P-PICO-9). -->

Wickra Pico is a hardware showcase, not a library. An embedded replay feed
streams tick-by-tick through the `no_std` Wickra signal kernel (an EMA(9)/EMA(21)
cross); on a signal, a **GPIO LED toggles**. The signal sequence is pinned
**byte for byte** by a golden file that the host tool recomputes from the same
engine and the same feed the firmware compiles in.

The `no_std` indicator kernel comes from
[`wickra-embed-core`](https://github.com/wickra-lib/wickra-embed) (allocation-free,
`#![no_std]`, `forbid(unsafe_code)`), from crates.io.

```bash
# Verify the golden signal sequence on the host, then build the firmware:
cargo run -p wickra-pico-host -- check
( cd firmware/rp-pico && cargo build --target thumbv6m-none-eabi --release )
```

## Status

**0.1.4 — the current release.** The firmware image, the host-side tests and the
golden corpus are in place and green in CI. [ROADMAP.md](ROADMAP.md) has what is
done, what is open and what is not planned.

## Documentation

The reference documentation lives at **[pico.wickra.org](https://pico.wickra.org)**.
What stays beside the code is in [`docs/`](docs/README.md): the signal, the
determinism argument, wiring and flashing.

## How it works

An embedded `const` feed of 128 price ticks streams tick-by-tick through the
`no_std` `SignalEngine` — an EMA(9)/EMA(21) cross. On a **golden cross** the LED
turns on; on a **death cross** it turns off. The engine is O(1) per tick,
allocation-free, and links the same code on the host and on the device. The
firmware is nothing but HAL glue around it.

```rust
let mut engine = SignalEngine::new();
for &price in embedded_data::FEED.iter() {
    match engine.on_tick(f64::from(price)) {
        Some(Signal::GoldenCross) => led.set_high().unwrap(),
        Some(Signal::DeathCross)  => led.set_low().unwrap(),
        None => {}
    }
    delay.delay_ms(60);
}
```

The full pipeline is in [docs/SIGNAL.md](docs/SIGNAL.md).

## Determinism & parity

The RP2040 has to produce the signal sequence of the `std` host reference, byte
for byte — determinism across *targets*. It holds by construction: the engine is
the same `f64` code on both, allocation-free, with no platform-specific math in
the signal path. Capturing the sequence from the chip itself is still open
([ROADMAP.md](ROADMAP.md)). `wickra-pico-host check` recomputes the sequence and asserts it
matches the committed golden byte-for-byte; a drift guard pins the compiled-in
feed to the formula. See [docs/DETERMINISM.md](docs/DETERMINISM.md).

## The 30-second video

The demo is meant to be filmed: the on-board LED blinking on the EMA cross, no
wiring, no screen. The shot list and captions are in
[docs/VIDEO_SCRIPT.md](docs/VIDEO_SCRIPT.md).

## Hardware

- **Raspberry Pi Pico** (RP2040, `thumbv6m-none-eabi`) — the primary target. The
  demo uses the **on-board LED (GPIO25)**, so it needs no wiring at all.
- **ESP32** (Xtensa) — a roadmap target (needs the `espup` toolchain); see
  [ROADMAP.md](ROADMAP.md).

## Flash it yourself

Grab the `.uf2` from a release (or build it), hold **BOOTSEL**, plug the Pico in,
and drag the file onto the `RPI-RP2` drive. The full instructions — including the
`probe-rs` route — are in [docs/FLASHING.md](docs/FLASHING.md); wiring options
(none needed, plus an external-LED variant) are in
[docs/WIRING.md](docs/WIRING.md).

## Project layout

```
crates/wickra-pico-signal   no_std signal kernel over wickra-embed-core's EMA cross
crates/wickra-pico-host     std golden-reference generator + parity checker
embedded-data/              the generated const replay feed
firmware/rp-pico            RP2040 firmware (workspace-excluded: own target)
golden/                     the cross-target reference corpus
```

## Building everything from source

```bash
# Host workspace members (signal kernel, host reference, feed):
cargo build --workspace
cargo test --workspace --all-features
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo run -p wickra-pico-host -- check   # verify the golden sequence

# The kernel for the Cortex-M0+, allocation-free, std off:
cargo build -p wickra-pico-signal --no-default-features --target thumbv6m-none-eabi

# RP2040 firmware (its own excluded crate):
( cd firmware/rp-pico && cargo build --target thumbv6m-none-eabi --release )
```

The firmware is excluded from the host workspace — it builds for a bare-metal
target with its own linker script and `panic = "abort"` profile; see
[ARCHITECTURE.md](ARCHITECTURE.md).

## Testing

Run the suites with the commands in
[Building everything from source](#building-everything-from-source).

- **`wickra-pico-signal`** — unit and property tests over the EMA cross: a flat
  price never signals, golden and death crosses alternate, two engines on one
  path agree. That the EMA equals `wickra-core`'s bit for bit is tested where it
  is written, in wickra-embed.
- **`wickra-pico-host`** — recomputes the signal sequence over the golden
  series and asserts it equals `golden/expected/ema_cross.txt` byte-for-byte,
  the host half of the cross-target guarantee.
- **The firmware** — `firmware.yml` cross-compiles it for `thumbv6m-none-eabi`
  on every push. No CI job runs it on a chip or a simulator yet.
- **Bench** — `cargo bench -p wickra-pico-signal` times `on_tick` on the host;
  see [BENCHMARKS.md](BENCHMARKS.md).

## Requirements

- **Rust 1.86+** — the workspace MSRV.
- The **`thumbv6m-none-eabi`** target for the RP2040 firmware
  (`rustup target add thumbv6m-none-eabi`), and `elf2uf2-rs` to turn the ELF
  into a drag-and-drop `.uf2`.
- A **Raspberry Pi Pico** (RP2040) to run it; the host suite needs no hardware.

## Benchmarks

On the host (Ryzen 9 9950X) one `on_tick` takes about 6 ns, and replaying 4096
ticks from a reset about 17 µs. The RP2040 column in cycles is not measured yet:
its Cortex-M0+ computes `f64` in software. Method and table are in
[BENCHMARKS.md](BENCHMARKS.md); reproduce the host row with
`cargo bench -p wickra-pico-signal`.

## Ecosystem

Two other Wickra repositories stand behind the blinking LED:

- [**wickra-embed**](https://github.com/wickra-lib/wickra-embed) — `wickra-embed-core`,
  the one indicator dependency of this repository, pinned to an exact release in
  `Cargo.toml`. SMA, RSI, ATR and ROC are in the same crate, should the LED
  follow something other than an EMA cross.
- [**wickra**](https://github.com/wickra-lib/wickra) — the `std` original,
  `wickra-core`, that wickra-embed is tested against. It needs an operating
  system and does not run on the Pico.

The remaining Wickra products run on ordinary computers and in the browser; they
are listed at [github.com/wickra-lib](https://github.com/wickra-lib).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Security

See [SECURITY.md](SECURITY.md) and [THREAT_MODEL.md](THREAT_MODEL.md). The signal
kernel is a fast, non-cryptographic streaming calculator; it handles no keys and
no network.

## License

Licensed under either of

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE) or
  <http://www.apache.org/licenses/LICENSE-2.0>)
- MIT license ([LICENSE-MIT](LICENSE-MIT) or <http://opensource.org/licenses/MIT>)

at your option. Use it, fork it, modify it, redistribute it — commercially or
not — file issues, send pull requests; all welcome.

### Contribution

Unless you explicitly state otherwise, any contribution intentionally submitted
for inclusion in the work by you, as defined in the Apache-2.0 license, shall be
dual licensed as above, without any additional terms or conditions.

## Disclaimer

Wickra Pico is a hardware demonstration, provided "as is" without warranty of
any kind. The signal it blinks is an EMA cross over an embedded replay feed;
nothing here is financial advice, and trading carries risk of loss.

---

<p align="center">
  <a href="https://github.com/wickra-lib/wickra-pico">
    <img alt="GitHub stars" src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-pico/stars.svg">
  </a>
  <a href="https://github.com/wickra-lib/wickra-pico/network/members">
    <img alt="GitHub forks" src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-pico/forks.svg">
  </a>
  <a href="https://github.com/wickra-lib/wickra-pico/issues">
    <img alt="GitHub issues" src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-pico/issues.svg">
  </a>
</p>

<p align="center">
  Built on <a href="https://github.com/wickra-lib/wickra">Wickra</a>. If it saved you time, the cheapest way to say thanks is to ⭐ the repo.
</p>

<p align="center">
  <img alt="wickra-pico star history" width="640"
       src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-pico/star-history.svg">
</p>
