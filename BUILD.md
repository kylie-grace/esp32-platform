# Building the maintained sources

These recipes come from checked-in component configurations and the commands
used on the maintained workstation. They do not require its private Gitea,
backups or environment scripts. **Fresh external-machine reproduction is still
incomplete.** The Arduino examples transcribe recorded build plans; they are
not additional successful builds.

Read [components.json](components.json) first. `publication.public_branch` is the
intended public branch; `development_branch` records an engineering ref that may
not exist on GitHub. A null `github_url` means publication has not been verified.
The destinations below are prepared names, not a claim they already exist:

| Repository under kylie-grace | Public branch | Build system |
| --- | --- | --- |
| launcher | freenove | PlatformIO 6.2.0, pioarduino 55.03.39 |
| fm1buddy | freenove | PlatformIO 6.2.0, pioarduino 55.03.312 |
| streamdeck-client | main | PlatformIO 6.2.0, pioarduino 55.03.39 |
| arduino-websockets | freenove | Native client's separately pinned dependency |
| outrigger | freenove | Arduino CLI 1.5.1, ESP32 core 3.3.12 |
| cyd-midi-controller | freenove | Arduino CLI 1.5.1, ESP32 core 3.3.12 |
| deckbridge | freenove | Release-based Mac bridge source |
| deckbridge | mini-development | Earlier bridge / Windows build recipe |

Once the catalog verifies the matching GitHub URLs, clone the components you
need as siblings. For example:

```sh
git clone --branch freenove https://github.com/kylie-grace/launcher.git launcher
git clone --branch main https://github.com/kylie-grace/streamdeck-client.git streamdeck-client
git clone --branch freenove https://github.com/kylie-grace/arduino-websockets.git arduino-websockets
git -C arduino-websockets checkout --detach 17fcda87117fe65abb1b5b1315fed80ee125dfdb
```

Use full history, not a shallow clone: qualified commits are retained ancestors.
The WebSockets publication tip adds a notice, but the native preflight requires
the **exact clean 17fcda8 checkout**, not that newer tip.

For an installed-code reproduction, detach each component at the catalog's
`qualified_code_sha` before initializing dependencies. Documentation commits can
change generated versions/timestamps. Record your actual HEAD and output hashes;
these instructions do not promise byte-identical binaries.

## Workspace and PlatformIO

Use Git and Python 3 with venv support. Choose a workspace with enough toolchain
space. Examples use **Bash** and paths without spaces. Windows users can use
equivalent PowerShell environment assignments and `.venv/Scripts/python.exe`.
The maintainer's guarded workstation wrappers are not portable installers.

From the common workspace root:

```sh
mkdir -p .tools/tmp .tools/pio .tools/pip-cache .tools/pio-build-cache
export TMPDIR="$PWD/.tools/tmp" TEMP="$PWD/.tools/tmp" TMP="$PWD/.tools/tmp"
export PIP_CACHE_DIR="$PWD/.tools/pip-cache"
export PLATFORMIO_CORE_DIR="$PWD/.tools/pio"
export PLATFORMIO_BUILD_CACHE_DIR="$PWD/.tools/pio-build-cache"
python3 -m venv .venv
. .venv/bin/activate
python -m pip install 'platformio==6.2.0'
```

Also choose explicit Arduino, Rust, Node and package-manager cache locations
when using them. Launcher declares per-checkout `.pio` directories, so keep the
checkouts themselves on the development volume. Initial downloads are large.
Launcher/native pin this public custom SDK in `platformio.ini`:

```text
https://github.com/bmorcelli/myLibBuilder/releases/download/builds/launcher_keyboot_esp32-arduino-libs-20260910-173758.tar.gz
SHA256 80518609d62fe24c9cd430c5d0e4a0c92cb9f9bc2c6a8acba9b8e60f4ab6b06a
```

Do not substitute it into CYD: that lightweight SDK lacks needed Bluetooth.

## Launcher, native client and FM1 Buddy

Initialize Launcher's public Git submodules at their recorded commits:

```sh
git -C launcher submodule update --init --recursive
(cd launcher && SOURCE_DATE_EPOCH="$(git show -s --format=%ct HEAD)" \
  python -m platformio run -e freenove-fnk0104s)
(cd streamdeck-client && SOURCE_DATE_EPOCH="$(git show -s --format=%ct HEAD)" \
  python -m platformio run -e freenove-fnk0104s)
```

Their raw apps are `.pio/build/freenove-fnk0104s/firmware.bin` within the respective
checkouts. Native's `platformio.ini` pins DisplayDrivers `79d2dc7`, Arduino_GFX
`2ef1b8f`, SensorLib `19a338e`, ArduinoJson tag `869d440`, JPEGDEC `bb221e8`, plus
the exact sibling WebSockets commit. Keep the full hashes in the configuration;
these abbreviated names identify them, not replacement pins.

Clone FM1 Buddy's `freenove` branch into `fm1buddy`. It retains matched v0.1.44.
The existing `cyd-s3-4` target is FNK0104S; its default target is a different
screen. The managed build adds the exact recorded flags:

```sh
(cd fm1buddy && SOURCE_DATE_EPOCH="$(git show -s --format=%ct HEAD)" \
  PLATFORMIO_BUILD_FLAGS='-DFM1BUDDY_VERSION=\"v0.1.44-launcher.2\" -DFM1BUDDY_LAUNCHER_RETURN=1' \
  python -m platformio run -e cyd-s3-4)
```

In PowerShell, assign the same single-quoted value to
`$env:PLATFORMIO_BUILD_FLAGS` for this build, then restore its previous value.
Retain inherited board flags. The raw result is
`.pio/build/cyd-s3-4/firmware.bin`. Dependencies include LVGL 9.2.2, ArduinoJson
7.2.1, NimBLE-Arduino 2.5.1, TinyUSB 0.21.0 and TFT_eSPI 2.5.43.
`LAUNCHER_INTEGRATION.md` explains the managed return and self-update guard.

## Arduino CLI prerequisites

Install Arduino CLI **1.5.1** from its
[official release](https://github.com/arduino/arduino-cli/releases/tag/v1.5.1)
in your chosen tool directory and place it on the current shell's PATH.
From the workspace root, select isolated Arduino directories:

```sh
export ARDUINO_DIRECTORIES_DATA="$PWD/.tools/arduino-data"
export ARDUINO_DIRECTORIES_DOWNLOADS="$PWD/.tools/arduino-downloads"
export ARDUINO_DIRECTORIES_USER="$PWD/.tools/arduino-user"
arduino-cli version
arduino-cli core update-index --additional-urls https://espressif.github.io/arduino-esp32/package_esp32_index.json
arduino-cli core install esp32:esp32@3.3.12 --additional-urls https://espressif.github.io/arduino-esp32/package_esp32_index.json
```

Use that core's normal Bluetooth-capable S3 SDK: IDF 5.5.5, TinyUSB 0.21.0.
Core installation also installs tools for other ESP32 targets; allow space.
The recorded `esp32s3-libs-3.3.12.zip` SHA256 is
`08f4e7292fee97dc011dc64e3c670a9a4e83a6b52a604c4b9b18ab2885cdd092`.
CLI verifies packages against the official index. Do not silently select a
different core already installed on your host.

## Outrigger: managed source recipe

Clone `outrigger` on `freenove`, then install its display libraries:

```sh
arduino-cli lib install 'lvgl@9.6.0' 'GFX Library for Arduino@1.6.9'
```

EspUsbHost 2.10.1 and application libraries are vendored. From the clean,
committed Outrigger root, this Bash transcription follows
`tools/windows/Build-Freenove.ps1` without private paths/configuration:

```sh
root="$PWD"
gen="$root/build/managed-generated"
mkdir -p "$gen"
python3 -I tools/boards.py check
python3 -I tools/boards.py header freenove_40 "$gen/board_config.h"
python3 -I tools/devices.py header "$gen/bench_boards.h"
printf '#define FW_VERSION 0x%s\n#define FW_DIRTY 0\n' "$(git rev-parse --short=7 HEAD)" > "$gen/fw_version.h"
export SOURCE_DATE_EPOCH="$(git show -s --format=%ct HEAD)"
cpp="-I$gen -I$root/firmware/waveshare_169 -DESP_USB_HOST_MAX_SERIAL_PORTS=0 -DAPP_LOADER=1 -DAPP_WEB_UI=1 -DFM1_LOADER_WRITES=1 -DOUTRIGGER_LAUNCHER_MANAGED=1 -DLV_CONF_INCLUDE_SIMPLE -I$root/firmware/config"
cflags="-DLV_CONF_INCLUDE_SIMPLE -I$root/firmware/config"
libs=()
for lib in midi_core EspUsbHost host_ui board platform ota fm1_loader web_core; do
  libs+=(--library "$root/lib/$lib")
done
arduino-cli compile \
  --fqbn 'esp32:esp32:esp32s3:USBMode=default,FlashSize=16M,PSRAM=opi' \
  --build-property upload.maximum_size=3145728 \
  --build-property "compiler.cpp.extra_flags=$cpp" \
  --build-property "compiler.c.extra_flags=$cflags" \
  "${libs[@]}" --build-path "$root/build/managed-cache" \
  --output-dir "$root/build/managed-output" "$root/firmware/waveshare_169"
```

`FW_DIRTY=0` assumes that clean starting source. No bench registry is supplied,
so its generated header contains no device identities. These are the recorded
full `hub-loader` flags; compilation does not perform a pedal update. Keep
bench/soak/fault modes disabled. If a host needs another ctags executable, pass
its directory as `tools.ctags.path`; do not copy a Homebrew path onto another
OS. That host-specific case has not been externally qualified here.

The raw app is `build/managed-output/waveshare_169.ino.bin`. Compilation neither
downloads/embeds `wl82loader.bin` nor creates a store image. Pedal-loader features
need separately obtained compatible store content; redistribution of that blob
and stock pedal images is unresolved. [PORTING](PORTING.md) defines the separately
owned `outr_store`. Do not run upstream factory-flash/store targets on a managed
platform.

## CYD MIDI: profile-driven Arduino source recipe

Clone `cyd-midi-controller` on `freenove`. Its `platformio.ini` stages dependencies
only; it is **not a supported firmware build target**. From that component root:

```sh
git clone https://github.com/Bodmer/TFT_eSPI.git .pio/libdeps/freenove-fnk0104s/TFT_eSPI
git -C .pio/libdeps/freenove-fnk0104s/TFT_eSPI checkout --detach 16e37595040eac69cd628e4bffb56fc30cad6299
git clone https://github.com/lewisxhe/SensorLib.git .pio/libdeps/freenove-fnk0104s/SensorLib
git -C .pio/libdeps/freenove-fnk0104s/SensorLib checkout --detach 19a338eb271ef0ab6ad271a934cbfb2cd20086c6
python3 scripts/check_dependencies.py --sdk "$ARDUINO_DIRECTORIES_DATA/packages/esp32/tools/esp32s3-libs/3.3.12"
```

The preflight checks committed SDK file hashes, not just a version label. Keep
the case-sensitive sketch name `CYD-MIDI-Controller`. This Python transcription
stages root sources, generates all definitions from `freenove-build.json`, and
passes both persistent-safety linker wraps without replacing normal USB/PSRAM
flags. Choose a new staging directory for a subsequent source snapshot:

```sh
export SOURCE_DATE_EPOCH="$(git show -s --format=%ct HEAD)"
python3 - <<'PY'
import json
from pathlib import Path
import shutil
import subprocess

root = Path.cwd()
profile = json.loads((root / 'freenove-build.json').read_text())
stage = root / 'build' / 'staged' / 'CYD-MIDI-Controller'
stage.mkdir(parents=True, exist_ok=False)
for source in root.iterdir():
    if source.is_file() and (source.suffix in {'.ino', '.h', '.cpp'} or source.name == 'partitions.csv'):
        shutil.copy2(source, stage / source.name)
header = root / 'build' / 'cyd_build_config.h'
header.write_text('#pragma once\n' + ''.join(
    f'#define {key} {value}\n' for key, value in profile['defines'].items()), encoding='utf-8')
flags = '-include' + header.as_posix()
command = ['arduino-cli', 'compile', '--fqbn', profile['fqbn'],
    '--build-path', str(root / 'build' / 'arduino-cache'),
    '--output-dir', str(root / 'build' / 'arduino-output'),
    '--build-property', 'upload.maximum_size=' + str(profile['maximum_image_bytes']),
    '--build-property', 'compiler.cpp.extra_flags=' + flags,
    '--build-property', 'compiler.c.extra_flags=' + flags,
    '--build-property', 'compiler.c.elf.extra_flags=' + profile['linker_flags']]
for library in profile['libraries']:
    command += ['--library', str(root / '.pio' / 'libdeps' / 'freenove-fnk0104s' / library)]
subprocess.run(command + [str(stage)], check=True)
PY
```

The raw result is `build/arduino-output/CYD-MIDI-Controller.ino.bin`. Profile
`maximum_image_bytes` and `partitions.csv` are build limits, not a promise of
live device capacity. Verify both `ble_store_config_init` and
`esp_partition_erase_range` wraps in the ELF/link map. Read `FREENOVE.md` and
`third_party/tinyusb/SDK_PROVENANCE.json` in the component.

## DeckBridge: matching native and JavaScript source

The `mini-development` and release-based `freenove` branches have **different
FFI contracts**. Never combine one branch's JavaScript with another version's
native DLL/dylib. Release-based `freenove` starts from v0.24.2 `10c2792`; the
earlier development baseline is `502c1fb`.

Use Node 24 (recorded 24.22.1), pnpm 12 (recorded 12.21.0), and frozen
`ts/pnpm-lock.yaml`/`rust/Cargo.lock`. Follow the selected Rust toolchain: the
release-based file pins 1.95; the earlier recorded Windows build used 1.100.0.
Native building needs a host C/C++ toolchain. Intel txiki source building also
needs CMake/libffi: the pinned release has no separate Intel slim runtime asset.
Windows needs a compatible HIDAPI DLL; its recorded source is
libusb/hidapi `hidapi-0.15.0`, commit `d6b2a974608dec3b76fb1e36c189f22b9cf3650c`.

For JavaScript bundling without loading native libraries, from `deckbridge/ts`:

```sh
pnpm install --frozen-lockfile --ignore-scripts
node build.mjs --no-embed
```

This emits JavaScript, **not a runnable standalone bridge**. From the repository
root, build the exact same checkout's native/tray sources:

```sh
(cd rust && cargo build --locked --release -p deckbridge-native -p deckbridge-tray -j 2)
```

The full executable also requires the pinned `slim-v26.11.0-1` txiki runtime and
any host HIDAPI library. From the repository root, the macOS-shaped environment
and build commands are:

```sh
export TXIKI_VERSION=slim-v26.11.0-1
export TJS="$PWD/vendor/txiki.js/build/tjs"
export DECKBRIDGE_NATIVE_LIB="$PWD/rust/target/release/libdeckbridge_native.dylib"
export DECKBRIDGE_TRAY_BIN="$PWD/rust/target/release/deckbridge-tray"
# Set HIDAPI_LIB to an appropriate, separately verified host library when needed.
node scripts/tjs-setup.mjs
(cd ts && node build.mjs)
node scripts/compile.mjs
```

Inspect the runtime setup script before allowing downloads and independently
verify the selected archive's provenance/checksum. Intel macOS has no separate
prebuilt slim asset: use `TJS_FROM_SOURCE=1 node scripts/tjs-setup.mjs` instead,
with CMake, libffi and a native compiler installed. On Windows choose `tjs.exe`,
`deckbridge_native.dll` and `deckbridge-tray.exe`; on Linux choose the `.so` native
library. Normal JS bundling embeds those native libraries. Windows additionally
requires `HIDAPI_LIB` or the expected local HIDAPI DLL to exist; skipping it is a
hard build error. Set tool/cache/temp directories before all these steps.

The `mini-development` branch also supports focused Node-adapter tests, from
`ts/`: `node build.mjs --test virtual-deck-driver --node`, then
`node dist/test-node/virtual-deck-driver.mjs`. The release-based branch lacks that
Node-test adapter; follow its txiki test route instead. These are host tests,
not Elgato/macOS pairing results.

The earlier branch's `docs/windows-build.md` records its actual Windows recipe;
that is not a fresh Mac build. The release-based `scripts/package-macos-app.py`
requires immutable **private** revision-2/3 archives and a work-Mac preflight for
revision 4. Those inputs are not in this handbook. Reproducing that installer
from a fresh public checkout remains incomplete; source-building a bridge is a
separate route. No private ZIP is an approved public download. Neither route
implies Apple signing/notarization or current Elgato pairing qualification.
See [SETUP](SETUP.md) and [TESTING](TESTING.md).

## Artifacts and installation boundary

Retain full source/dependency SHAs, tool versions, flags, raw byte count/SHA256,
ELF/map and the effective command/configuration. Validate ESP32-S3 chip target,
image checksum and appended hash. A generic SDK-builder application descriptor
does not identify this source.

Only a measured **raw app** goes through Launcher's managed installer. Never
use PlatformIO upload, Arduino upload, a generated table/bootloader, `boot_app0`,
or merged factory bundle to update one app here. Initial commissioning/store
provisioning needs its own backup/layout/recovery procedure. [PORTING](PORTING.md)
defines ownership/return; [LICENSES](LICENSES.md) records binary-release limits.
