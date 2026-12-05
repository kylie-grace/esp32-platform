# Source and build map

The catalog records original upstream baselines, qualified code and publication
branches. GitHub mirror URLs remain empty until actual publication is verified.
Use the intended fork's branch when available, not upstream main by assumption.
Do not fetch every private ref or reuse somebody else's device backup.

## Tools and layout

Keep related checkouts as siblings. Native Stream Deck requires a sibling named
arduino-websockets at exact commit 17fcda87117fe65abb1b5b1315fed80ee125dfdb;
its preflight rejects another HEAD or a dirty dependency. Publication adds a
notice-only descendant, but does not change this qualified dependency pin.

Use explicit source, tools, cache, temporary and output locations on a suitable
development volume. On the maintained Windows workstation, all project writes
belong on its approved non-system volume. An external developer can choose their
own locations; the workstation-specific wrapper is not a portable installer.
Record actual compiler/SDK/dependency pins before changing them.

| Component | Recorded build recipe |
| --- | --- |
| Launcher | PlatformIO pioarduino 55.03.39, env freenove-fnk0104s; existing custom keyboot SDK archive pinned in platformio.ini |
| Native client | Same platform/SDK family, env freenove-fnk0104s, sibling WebSockets exact pin above; platformio.ini pins graphics/touch/JSON/JPEG |
| FM1 Buddy | Matched v0.1.44 branch; pioarduino 55.03.312, env cyd-s3-4; managed flags/version below |
| Outrigger | Arduino CLI 1.5.1, ESP32 core 3.3.12, LVGL 9.6.0, Arduino_GFX 1.6.9, vendored EspUsbHost 2.10.1; freenove_40 board |
| CYD MIDI | Arduino CLI 1.5.1, ESP32 core 3.3.12 / IDF 5.5.5 / TinyUSB 0.21 / NimBLE; freenove-build.json is authoritative |
| DeckBridge | Use the chosen development or v0.24.2-based branch's locked JS/Rust sources and exact native ABI; do not mix native binaries from another revision |

Launcher and native builds use `pio run -e freenove-fnk0104s` from their respective
clean roots. The generated standalone partition table is build metadata, not an
installation input for a working multiboot platform.

FM1 requires `FM1BUDDY_LAUNCHER_RETURN=1` and version string
`v0.1.44-launcher.2` in the managed cyd-s3-4 build. Preserve the quoting expected
by PlatformIO/compiler flags; LAUNCHER_INTEGRATION.md documents the change.
The maintained coordinator sets both flags before compiling. A plain upstream
standalone build is not the same managed artifact.

Outrigger's `docs/WINDOWS_BUILD.md` and `tools/windows/Build-Freenove.ps1` describe
the recorded recipe. The Windows wrapper deliberately checks its maintainer's
paths. Reproduce the generated board/config headers and command on another host;
do not treat changing a path as a completed external-machine test. The existing
upstream build supports the board selection described in its board documentation.

## CYD recipe details

Keep the exact case-sensitive sketch folder and file name CYD-MIDI-Controller.
The source checkout may use a different directory name, so the maintained recipe
stages the root .ino/.h/.cpp files and build-only partitions.csv in a snapshot.

Read freenove-build.json for FQBN, maximum image size, definitions and library
commits. The reviewed FQBN is:

```text
esp32:esp32:esp32s3:USBMode=hwcdc,CDCOnBoot=cdc,FlashMode=qio,FlashSize=16M,PSRAM=opi
```

Generate a forced-include header containing exactly that profile's defines.
Pass it through compiler.cpp.extra_flags and compiler.c.extra_flags, preserving
the FQBN's normal USB/PSRAM flags. Pass the profile's linker flags through
compiler.c.elf.extra_flags: both app-only safety wraps must be present.
Provide explicit pinned TFT_eSPI and SensorLib library directories. The source's
scripts/check_dependencies.py verifies the SDK files and clean library pins.

Do not use Launcher's lightweight no-Bluetooth SDK for CYD. It failed the initial
compile; the already installed full 3.3.12 SDK supplies NimBLE and TinyUSB host.
platformio.ini in this app stages libraries only and is not a firmware build target.
FREENOVE.md describes transport, memory, nonpersistent BLE sessions and return.

## Artifacts and reproducibility

For every build retain source SHA, dependency/tool versions, flags, raw application
bytes/SHA-256, ELF/map and a command/config manifest. Validate ESP32-S3 target,
checksum and appended image hash. Generic SDK-builder metadata can appear in the
application descriptor; it is not sufficient to identify the application source.

Only the raw app is a Launcher install input. Never use generated bootloader,
partition, boot_app0 or merged images as a managed app update. Back up the live
device, inspect actual table/data ownership, install with native dynamic allocation
and independently read back the result before calling it installed.

The recorded builds succeeded on the maintained workstation. Clean external
machine reproduction, public binary contents and complete dependency/relinking
materials remain separate qualification work. Documentation-only publication
commits do not imply a fresh firmware build or another hardware pass.
