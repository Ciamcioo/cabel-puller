# Cabel Puller

Firmware for a cable puller built around a Raspberry Pi Pico and an FS90R continuous-rotation servo. Three buttons control direction (clockwise / counter-clockwise) and stop; PWM drives the servo at 50 Hz.

## What It Does

The firmware reads three pull-down buttons and sets the servo PWM accordingly:

| Button | GPIO | Action |
|--------|------|--------|
| Clockwise (CW) | 13 | Rotate cable forward |
| Counter-clockwise (CCW) | 12 | Rotate cable backward |
| Stop | 11 | Hold servo at stop position (overrides CW/CCW) |

The servo signal is output on **GPIO 15**. Stop/CW/CCW PWM levels are calibrated values in `main.c` (4637 / 4000 / 5000).

Debug output is sent over **USB serial** (`stdio` over USB is enabled in `CMakeLists.txt`).

## Hardware

- **Microcontroller:** Raspberry Pi Pico (RP2040)
- **Servo:** FS90R continuous-rotation servo (or compatible)
- **Buttons:** Three momentary switches, one side to GPIO, other to 3.3 V (internal pull-down enabled in firmware)
- **Power:** Use an external 5 V supply for the servo; share ground with the Pico. USB alone is not enough for servo stall current.

## Project Contents

```
cabel-puller/
├── CMakeLists.txt       # CMake project definition
├── pico_sdk_import.cmake # Locates or fetches the Pico SDK
├── main.c               # Application source
├── docs/                # PWM calculation notes
├── build/               # Build output (gitignored; created by you)
└── LICENSE
```

Build artifacts (after a successful build):

| File | Purpose |
|------|---------|
| `build/cabel_puller.uf2` | Drag-and-drop firmware for BOOTSEL mode |
| `build/cabel_puller.elf` | ELF binary (used by picotool, gdb) |
| `build/cabel_puller.hex` | Intel HEX |
| `build/cabel_puller.bin` | Raw binary |

## Prerequisites

- **CMake** ≥ 3.13
- **GNU Make**
- **ARM GCC toolchain:** `arm-none-eabi-gcc` (and related tools)
- **Raspberry Pi Pico SDK** — either:
  - Set `PICO_SDK_PATH` to your SDK install (e.g. `/usr/share/pico-sdk`), or
  - Let CMake fetch it: `export PICO_SDK_FETCH_FROM_GIT=1`

Optional for flashing without drag-and-drop:

- **picotool**

On Arch Linux, typical packages:

```bash
sudo pacman -S cmake make arm-none-eabi-gcc arm-none-eabi-newlib pico-sdk picotool
```

Adjust package names for your distribution if they differ.

## Build

From the project root:

```bash
# If the SDK is not in a default location:
export PICO_SDK_PATH=/path/to/pico-sdk

# Or fetch the SDK automatically on first configure:
# export PICO_SDK_FETCH_FROM_GIT=1

mkdir -p build
cd build
cmake ..
make -j"$(nproc)"
```

To rebuild after code changes, run `make` again from `build/`.

To reconfigure from scratch:

```bash
rm -rf build
mkdir build && cd build && cmake .. && make -j"$(nproc)"
```

## Flash and Run

### Option 1: UF2 (BOOTSEL)

1. Hold **BOOTSEL** on the Pico and connect USB (or reset into BOOTSEL).
2. Copy `build/cabel_puller.uf2` onto the mounted RPI-RP2 drive.
3. The board reboots and runs the firmware.

### Option 2: picotool

With the Pico connected over USB:

```bash
picotool load build/cabel_puller.uf2 -f
picotool reboot
```

### Serial monitor

After flashing, open a USB serial terminal (115200 baud is typical for Pico stdio):

```bash
picotool stdio
# or, for example:
# minicom -D /dev/ttyACM0 -b 115200
```

You should see messages when the PWM channel level changes.

## Usage

1. Power the Pico (USB) and the servo (external 5 V, common ground).
2. Wait ~2 seconds after boot (startup delay in `main.c`).
3. Press **CW** or **CCW** to pull the cable in that direction.
4. Press **Stop** to hold the servo at the stop position.

## Further Reading

- `docs/calculation.txt` — PWM duty-cycle notes
- `tmp/HOW_DOES_IT_WORK.md` — detailed PWM/servo math (pin numbers there may differ from current `main.c`)
- [Pico C/C++ SDK documentation](https://raspberrypi.github.io/pico-sdk-doxygen/)

## License

See [LICENSE](LICENSE).
