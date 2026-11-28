# Quick Start

## Build

For the build and emulator launch, install Python 3.9+, cc65 and VICE, then run these commands from the project folder:

```sh
./build.sh
python3 scripts/run_vice.py
```

The output is `build/tycoon-tex.prg`. The game loads at `$1000` and enters at `$1800` (`SYS 6144`). Use the launcher, because the rebuilt PRG has no BASIC stub.

---

## PlatformIO and VS Code

Open this folder in VS Code, install the recommended PlatformIO extension and run the default build task. From a PlatformIO terminal:

```sh
pio run -e c16
pio run -e c16 -t upload
```

Use `pio run -e c16_debug` for the same game bytes with debug files. Both environments write their output to `build/platformio/<environment>/`.

---

## Controls and Checks

Press `K` on the title screen to select keyboard control. In the source, `Z`, `X`, `;`, `/` and Return mean left, right, up, down and fire/select. I still need to check the host-key mapping by hand.

```sh
make test
make verify
make run-original
```

See [Build and Run](docs/BUILD_AND_RUN.md) and [Testing](TESTING.md) for details.
