# Fuzzing Wickra Pico

The firmware takes no input: its feed is compiled in. What is worth fuzzing is
the one function that would see foreign prices if you replaced the feed with a
sensor or a serial line, `SignalEngine::on_tick`.

## Setup

```bash
cargo install cargo-fuzz
rustup toolchain install nightly-2026-07-01
```

[cargo-fuzz](https://rust-fuzz.github.io/book/cargo-fuzz.html) needs a nightly
compiler; this date is the one `ci.yml` installs.

## Targets

| Target | What it exercises |
| --- | --- |
| `on_tick` | The signal kernel: an arbitrary tick stream -- any f64, including NaN, the infinities and subnormals -- through `on_tick` must never panic, and the same stream through a second engine must yield the same signals: the determinism the firmware and the host golden rely on. |

## Run

```bash
# From the repository root, until it finds something or you stop it:
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu on_tick

# What CI runs, 30 seconds:
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu on_tick -- -max_total_time=30
```

A panic on the RP2040 stops the blinking for good, so there is no error to
return here: for every stream of numbers `on_tick` answers with a signal or with
`None`.
