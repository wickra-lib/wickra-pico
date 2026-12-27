# Threat Model

This document inventories what `wickra-pico` protects, where its trust boundaries
lie, and what is deliberately out of scope. It complements [SECURITY.md](SECURITY.md)
(how to report) and [ARCHITECTURE.md](ARCHITECTURE.md) (how it is built).

## What this is

Firmware for a Raspberry Pi Pico and the `no_std` signal code inside it. The board
replays 128 prices that were compiled in, runs them through an EMA(9)/EMA(21) cross
and switches its LED. There is no operating system, no allocator, no network, no
filesystem and no secret. There is little to steal; what counts is that the board
does what the source says.

## Assets

1. **The firmware image.** What is flashed has to be what this repository built.
2. **Availability.** On a microcontroller a panic is a halt. The signal code must not
   panic and must not loop without a bound, whatever price it is given.
3. **The signal sequence.** It must be the golden one, on the host and on the device.
   A silent difference is the second thing a bug could do to somebody who builds on
   this code.

## Trust boundaries

```
   release page ── wickra-pico-rp2040.uf2
                     │
        ┌────────────▼────────────┐   ← BOUNDARY 1: the download
        │   the board             │      check the attestation before flashing
        └────────────┬────────────┘
                     │  a feed compiled into the image
        ┌────────────▼────────────┐   ← BOUNDARY 2: `SignalEngine::on_tick`
        │   wickra-pico-signal    │      safe Rust, no allocator
        └─────────────────────────┘
```

- **Boundary 1 — the download.** The release workflow builds the `.uf2` and signs a
  provenance attestation for it. Everything up to the check is untrusted.
- **Boundary 2 — `on_tick`.** In the demo its input is the compiled-in feed and
  therefore trusted. Whoever feeds it live prices makes them untrusted input, so the
  function has to stand any `f64`: no panic, no unbounded loop.

## In scope

- A price that makes the signal code panic or hang.
- A signal sequence that differs from the golden one, on the host or on the device.
- A way to get a changed image through the release workflow.
- An advisory in a dependency that reaches the firmware or the signal code.

## Out of scope

- The indicator arithmetic: it is `wickra-embed-core`'s, and so are its reports.
- Physical access to the board (fault injection, probing, reflashing it).
- What a trading system does with a signal. This is a demo.
- Compromise of the Rust toolchain or of crates.io itself.

## Mitigations in place

- The workspace sets `unsafe_code = "forbid"`. Only the firmware crate allows it, for
  the hardware access; it holds no signal logic.
- The signal code takes no allocator and returns an `Option` instead of panicking.
- The host tool recomputes the golden sequence in CI, a property test pins the cross
  detection, and a fuzz target drives `on_tick` with arbitrary input.
- `cargo-deny` and `osv-scanner` (VEX in `osv-scanner.toml`) gate advisories and
  licences; CI actions are SHA-pinned; CodeQL scans the tree.
