# Roadmap

Wickra Pico is a hardware showcase for Wickra's `no_std` claim.

## Shipped

- **Signal kernel + host reference** — the EMA(9)/EMA(21) cross over `wickra-embed-core`,
  with a `std` golden generator.
- **Embedded feed** — a `const` replay array.
- **RP2040 firmware** — it streams the feed and toggles the on-board LED on a cross;
  the `.uf2` is attached to every release.

## Open, roughly in order

- **On-device confirmation** — run the firmware in QEMU/Renode and on real hardware,
  and compare the sequence it emits with the golden one.
- **UART feed** — live input in place of the replay array.
- **ESP32 firmware** — second target to GA.
- **More indicators** — expose the rest of `wickra-embed-core` (RSI, ATR) on-device.
- **`wickra-embed` facade** — extract a dedicated, documented `no_std` facade
  crate over `wickra-embed-core` for downstream reuse.
- **Demo video + write-up** — the 30-second "LED blinks on the cross" clip.
