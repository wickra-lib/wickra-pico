# Documentation

Five pages on one LED, each tied to code or hardware in this repository:

| Page | Read it for |
|------|-------------|
| [SIGNAL.md](SIGNAL.md) | How a tick becomes a golden or a death cross in `SignalEngine::on_tick` |
| [DETERMINISM.md](DETERMINISM.md) | Why host and RP2040 produce the same bits, and the checks that enforce it |
| [FLASHING.md](FLASHING.md) | From a release `.uf2` or your own build to a running board |
| [WIRING.md](WIRING.md) | The on-board LED (GPIO25), and an external one if you want it |
| [VIDEO_SCRIPT.md](VIDEO_SCRIPT.md) | The shot list for filming the demo |

`SIGNAL.md` and `DETERMINISM.md` describe what `golden/expected/ema_cross.txt`
pins, so an engine change updates them in the same pull request.

## Editing the docs

[pico.wickra.org](https://pico.wickra.org) is built from
[wickra-pico-site](https://github.com/wickra-lib/wickra-pico-site), a VitePress
repository of its own. Its home page, about page and benchmark page are changed
there, the five pages above here.
