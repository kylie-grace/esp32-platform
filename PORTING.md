# Porting firmware to the Freenove FNK0104S Launcher platform

This guide describes the **4-inch Freenove FNK0104S**, an ESP32-S3 board with
16 MiB flash and 8 MiB octal PSRAM. It explains how independent applications
can share the board through the existing Launcher project. It is a porting
contract, not a factory-flashing recipe or a claim that every application has
completed hardware qualification.

Keep each application in its own history-preserving repository. Add a board
profile or a small framework adapter rather than combining firmware sources
with different licenses into one application. Preserve upstream history,
license files and third-party notices. Record the exact upstream baseline and
your changes so fixes can be offered upstream independently of platform policy.

## Working without the private environment

The portable [build guide](BUILD.md) records public dependencies, exact pins,
managed flags and Arduino header/staging commands. The original workstation's
guarded wrappers are audit tools for that host, not prerequisites for a new
port. Do not substitute a private Gitea URL into a public dependency recipe or
remove an SDK/ownership check merely to get a build past preflight.

Existing integration entry points, within each component repository, are:

| Component | Board/integration source |
| --- | --- |
| Launcher | `boards/freenove-fnk0104s/platformio.ini`, shared `boards/ES3C28P/`, `include/DisplayDrivers_User_Setup.h` |
| FM1 Buddy | Existing `cyd-s3-4` environment, `src/s3/`, `LAUNCHER_INTEGRATION.md` |
| Native Stream Deck | `platformio.ini`, `scripts/check_dependencies.py` |
| Outrigger | `firmware/boards.json`, `tools/boards.py`, `lib/board/`, `firmware/waveshare_169/` |
| CYD MIDI | `freenove-build.json`, `board_port.h`/`.cpp`, `midi_host.cpp`, `persistent_safety.cpp` |

Follow the catalog's `publication.public_branch` for the public integration.
An engineering `development_branch` is provenance and may not be a public ref.

## Hardware profile

The FNK0104B and FNK0104N are different displays. A matching screen size or an
ESP32-S3 product description does not establish pin compatibility. PCB revision
must be recorded separately; the verified FNK0104S sample had no visible PCB
revision marking. The display controller's silicon ID was not independently
read; the ST7796 configuration is supported by board references and working
display behavior.

| Function | Configuration |
| --- | --- |
| MCU and memory | ESP32-S3; 16 MiB flash; 8 MiB octal PSRAM; `qio_opi` memory configuration |
| Display | ST7796 family; native 320×480 portrait, application landscape 480×320 |
| Display SPI MOSI / MISO / SCLK | GPIO11 / GPIO13 / GPIO12 |
| Display CS / DC / reset | GPIO10 / GPIO46 / no separate reset GPIO (`-1`) |
| Backlight | GPIO45, active high |
| Capacitive touch | FT6336 family, observed FT6336U; I²C address `0x38` |
| Touch SDA / SCL | GPIO16 / GPIO15 |
| Touch reset / interrupt | GPIO18 / GPIO17 |
| SD_MMC CLK / CMD | GPIO38 / GPIO40 |
| SD_MMC D0 / D1 / D2 / D3 | GPIO39 / GPIO41 / GPIO48 / GPIO47 |
| Native USB D− / D+ | GPIO19 / GPIO20 |
| BOOT button | GPIO0, active low |
| RGB LED | GPIO42, WS2812 |
| Battery voltage divider | GPIO9 ADC; measured pin voltage ×2 estimates cell voltage |
| Audio amplifier enable | GPIO1, active low; drive high when audio is unused |

Display SPI and four-bit SD_MMC use separate buses. Existing ports use 40 MHz
display writes and 16 MHz display reads; a successful build does not qualify
bus timing on another assembly. No SD interface is required for an application
that does not use the card.

Primary references are the
[Freenove board repository](https://github.com/Freenove/Freenove_ESP32_S3_Display/tree/90004f874ed567b3c09d534d021172cb716e61a1)
and its
[four-inch schematic](https://github.com/Freenove/Freenove_ESP32_S3_Display/blob/90004f874ed567b3c09d534d021172cb716e61a1/Schematic/4.0inch_ESP32-S3_Display_Schematic.pdf).
Use these as hardware references. The vendor repository's CC BY-NC-SA material
is not included in the permissively licensed board adapters. A legacy vendor
README describes a different controller; use the dedicated FNK0104S/ST7796
configuration rather than that generic label.

The battery ADC is not a fuel gauge or a battery-presence sensor. The charger
status pin and USB supply are not connected to MCU sense inputs in this
schematic. Label voltage-derived percentage and charging trends as estimates;
USB data-host activity is not proof of charging current or wall-power presence.

## Warm initialization across independent applications

Applications must initialize their hardware from a warm state. Deep sleep can
retain pad holds, and the preceding application may have owned USB, PWM, SPI or
I²C. Do not assume that starting your application is equivalent to unplugging
the board.

Use the framework's normal GPIO, display and touch APIs to:

1. Release retained backlight and touch-reset holds on GPIO45 and GPIO18. If a
   previous path enabled the global deep-sleep hold, release that as well.
   Restore GPIO17 from RTC ownership to digital input after an EXT0 touch wake.
2. Keep display CS high during setup. Disable unused audio with GPIO1 high,
   keep the RGB LED off, and keep the backlight off until the display is ready.
3. Initialize the ST7796 for the intended landscape orientation, including the
   correct color order, scan settings and inversion for this IPS panel.
4. Initialize I²C touch at the listed pins/address. Poll current down/contact
   reports; lift must produce a release. Do not hardware-reset the touch chip
   on every read. Existing ports use a threshold of 40.
5. Initialize only the storage and USB functions the application actually uses,
   then enable the backlight.

Rotation numbers differ between graphics libraries. The proven touch transform
for an untransformed controller report is:

```text
landscape_x = raw_y
landscape_y = 319 - raw_x
valid landscape range: x=0..479, y=0..319
```

Apply that transform once. Reject outside coordinates rather than turning them
into presses on the edge of a control. Test all corners, edges, lift, drag and
held contacts on real hardware. In the TFT_eSPI port, landscape rotation is
supplemented by the board's explicit ST7796 scan/color configuration; copying
only `setRotation(1)` from another framework is insufficient.

Two rendering strategies are already used:

- Native 480×320 drawing, with explicit geometry shared by rendering and hit
  testing, suits a new interface.
- A 320×240 logical sprite with a matching inverse touch transform preserves an
  existing application's layout. The CYD MIDI port compares the current and
  previous logical frames and transfers only changed row spans. Its nearest
  scaling uses the full 480×320 panel, so horizontal and vertical scale factors
  differ. It is not an unconditional full-frame transfer every loop.

Both are framework choices, not bootloader requirements. Keep display and touch
work on one application thread; callbacks should queue UI work rather than
render concurrently. Measure animation latency, RAM use and actual legibility.

## Image and dynamic-allocation contract

Build an ESP32-S3 **raw application image**. A merged factory image, generated
bootloader or partition table is not an application-installation input. Retain
those build artifacts separately if needed, and identify the raw image clearly.

Record source revision, dependency pins, compiler/SDK versions, build flags,
raw byte count and SHA-256. Validate the chip target and image checksum/hash.
An inherited application descriptor can identify an SDK builder instead of the
application; use the source/build manifest and raw digest for provenance.

Launcher dynamically allocates installed application slots. Read the actual
table, measure the candidate and use Launcher's existing installation path.
Do not embed a current application offset in a new firmware, assume a fixed
number of applications, or reserve all remaining flash for the next port.
The SD library can hold images that are not simultaneously resident in flash.
Document any install/swap requirement rather than promising unlimited capacity.

Application self-updaters need special attention: a generic “next OTA slot”
writer can overwrite a different application. Disable it in managed builds or
adapt it to explicitly checked ownership. An independent peripheral updater is
a separate feature and must not silently acquire screen-firmware ownership.

## Persistent data and SDK safety

Give each application's settings an application-specific NVS namespace and its
SD files an application-specific directory. App deletion and data deletion are
separate actions. Do not erase the shared NVS partition to reset one app.
Do not autoformat a filesystem merely because mounting fails.

Audit framework startup and transport libraries as well as application code.
For example, Arduino startup can retry NVS initialization by erasing a whole
partition, and NimBLE's default bond store can use shared persistent state.
The managed CYD MIDI build blocks erases of DATA/NVS and DATA/NVS_KEYS and
replaces the shared bond-store callbacks before host startup. Its BLE MIDI
sessions are nonbonded; this is an explicit application policy, not a universal
requirement for every future Bluetooth application. Verify such wrappers in
the final ELF/link map, not just in source. Do not silently bypass a failed
initialization by deleting existing data.

A dedicated filesystem must have a defined owner, label, partition type,
alignment, minimum capacity and flash-bounds checks. Outrigger uses custom
DATA subtype `0x40`, label `outr_store`, and a minimum 4 MiB allocation. That is an
Outrigger requirement, not a template reservation for other applications.
Its reviewed Launcher policy preserves this store during default app
reclamation/uninstall; compaction may relocate its bytes. Advanced manual
partition editing can still remove data.

Filesystem resizing requires an explicit export and verified raw backup,
recreation, file restore and verification. Do not pad/truncate a raw filesystem
image to change its geometry or silently format an incompatible partition.

## Returning to Launcher

This platform uses Launcher's existing **keyboot-compatible boot chain**.
With its managed setting `DDLB=false`, deep-sleep wake selects the reserved
`APP_TEST` application at `0x10000`. This behavior belongs to that boot chain;
it is not a general promise made by a stock ESP32 bootloader. An ordinary
software restart can boot the remembered OTA application again.

A managed application should offer a visible Return to Launcher action:

1. Verify that an APP_TEST partition exists at the expected reserved address
   with adequate size and a readable ESP32-S3 application header. A header
   check detects obvious incompatibility; it does not authenticate Launcher.
   Installation must also establish the compatible boot-chain/configuration
   contract.
2. Stop active work and silence musical output. Refuse return during a
   noninterruptible transfer. For queued USB MIDI, verify acceptance of the
   required off/panic messages and drain accepted bytes with a bounded,
   wrap-safe deadline. Queue acceptance is not a pedal silence acknowledgement.
3. Arm a standard 100 ms deep-sleep timer. If timer setup or USB-host cleanup
   fails, remain awake and report the failure; cancel an armed timer when
   aborting cleanup where applicable.
4. Quiesce USB/BLE/Wi-Fi, input tasks, display/backlight and storage through the
   application's own framework. Avoid an I²C/input-task deadlock and flush or
   unmount data that is actually in use.
5. Enter deep sleep. Preserve the selected application and other applications'
   boot/settings records; do not rewrite global boot NVS on every return.

No additional custom bootloader is needed. Returning to Launcher and providing
a recoverable failed-app boot path are related but different tests. Do not
describe a full-image restoration or arbitrary power-loss recovery as tested
until that procedure has actually been performed.

The S3's native USB PHY is shared. An app using USB host for a pedal cannot
simultaneously assume that the same connection provides desktop USB serial.
Use the required powered OTG arrangement and qualify device-role transitions.
Serial monitors used during qualification must avoid unintended DTR/RTS resets.

## Adding a future application

1. Identify authoritative source, its exact baseline and actual licenses.
   Retain history and notices; separate generic upstream fixes from board and
   managed-platform policy changes.
2. Pin the existing toolchain/dependencies and add a gated FNK0104S profile or
   adapter. Keep the original board path usable. Preserve application features
   and document genuine hardware limitations.
3. Audit every persistent store, SDK recovery fallback, OTA writer and transport
   ownership boundary. Add a checked Return action using the existing boot
   chain, with bounded cleanup.
4. Add meaningful host tests for geometry/hit mapping, protocol routing,
   ownership guards and failure paths. Build a reproducible raw image and
   inspect its size, chip target, checksum and digest.
5. Take and verify current flash and relevant SD backups before installation.
   Keep original backups separate. Use the native dynamic allocator and verify
   the new image plus preservation of unowned regions, other applications and
   owned stores. Account explicitly for intentional table/OTA/config changes.
6. Qualify cold and warm boot, display colors/backlight, touch, storage, return,
   settings retention and applicable real peripherals. Recheck existing apps.
   Keep unavailable physical tests visibly incomplete.
7. Update component and coordinating documentation, the component manifest and
   evidence references. Reconcile licenses, corresponding-source/relinking
   material where required, dependency notices and binary redistribution
   restrictions before preparing a public release. In particular, unresolved
   vendor-loader blobs must not enter a public source or binary package.

## Evidence and component manifest

Use distinct states for **implemented**, **compiled**, **host-tested**,
**physically tested** and **independently image-verified**. A successful compile
does not validate a touchscreen or MIDI link. A matching ROM digest proves
programmed bytes, not application behavior. A reported basic functional result
does not qualify every feature, fault case or long-running workload.

[components.json](components.json) is the prepared public source catalog. Each
record separates the reviewed branch head from the code actually built or
installed. Documentation may advance a branch without changing deployed code.
Null GitHub URLs mean publication has not been verified, not an omitted upstream.

| Field | Meaning |
| --- | --- |
| id/title | Component or bridge variant; dependencies are distinguished from apps |
| upstream_repository/upstream_baseline | Original source and retained exact base |
| development_branch/reviewed_head | Development ref audited for publication |
| qualified_code_sha/status | Actually qualified code and honest remaining limits |
| license_spdx/license_scope | Source license and explicit asset/dependency boundary |
| publication | Intended owner/repository, prepared ref, actual URL/state when verified |

Within `publication`, `public_branch` names the exposed GitHub branch and
`public_default_branch` identifies its landing page. DeckBridge's release-based
integration is `freenove`; its earlier development variant is `mini-development`.
A private `publication/*` preparation name is not the branch an outside user
should assume they can clone.

Use full commit hashes and SHA-256 values in release records. Unknown is
preferable to a guessed version. Keep credentials, backups, pairing state,
network addresses, device identifiers and workstation-specific paths out of
public manifests. Update the catalog from evidence before tagging a release.
