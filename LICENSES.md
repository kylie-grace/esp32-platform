# Source, dependencies and distribution

| Component | Root source terms |
| --- | --- |
| Launcher | MIT; retain original notice and driver/dependency terms |
| FM1 Buddy | GPL-3.0-only, as explicitly stated in LICENSING.md |
| DeckBridge | MIT; Rust encoder, runtime, HID and fonts have separate terms |
| Native client | MIT; borrowed Launcher helper notice retained |
| Arduino WebSockets | LGPL-2.1-or-later, as stated in the modified header |
| Outrigger | GPL version 3, no later-version permission confirmed; read NOTICE |
| CYD MIDI Controller | MIT, original Nick Culbertson history/notice retained |
| This handbook | MIT, ESP32 Platform contributors; third-party terms unaffected |

Independent repositories and firmware applications retain their own licenses.
There is no umbrella grant that converts GPL/LGPL dependencies or assets into MIT.
Original AppDeck vector branding is MIT. The separately credited upstream
software views retain their own project terms, with license/notice texts included
in [the image credits](assets/README.md) and paths/hashes in the asset manifest.
License inspection concerns the actual selected dependency and compiled content,
not merely a repository badge. Source forks and firmware/package releases have
different content and distribution requirements.

## Source and dependency materials

Keep each component's actual `LICENSE`, `NOTICE`, `LICENSING.md` and
`third_party/` materials, where present, with its Git history. The
[build guide](BUILD.md) identifies public dependency sources and selected pins;
the component configuration is the authoritative complete pin list. This
summary and a root license badge do not replace those materials.

| Selected component/dependencies | Notices to retain and inspect |
| --- | --- |
| Launcher/native graphics and touch | Arduino_GFX BSD, DisplayDrivers MIT, SensorLib MIT and bundled Bosch BSD notices; ArduinoJson MIT |
| Native image/network support | JPEGDEC Apache-2.0; WebSockets LGPL-2.1-or-later with its downstream change/date notice; original Launcher helper MIT notice |
| FM1 Buddy | GPL source and `LICENSING.md`; loader source/header and MIT notices; LVGL/ArduinoJson/TinyUSB MIT, TFT_eSPI MIT/BSD, NimBLE/Apache NimBLE and bundled notices; font licenses |
| Outrigger | GPL version 3, `NOTICE`, vendored EspUsbHost MIT and selected graphics/core terms; optional Synth sources retain their separately listed terms |
| CYD MIDI | Nick Culbertson's MIT notice, platform-file MIT notices, retained TFT_eSPI/SensorLib/TinyUSB notices and SDK provenance |
| DeckBridge | Root MIT, exact Cargo dependencies and JPEG encoder terms, runtime/component licenses, selected HIDAPI license set and fonts |
| Arduino core/SDK | Selected Arduino LGPL notices, ESP-IDF Apache-2.0 and bundled component licenses; the root application license does not replace them |

Public clone URLs and the ability to build locally do not settle every binary's
notice/source obligations. Source publication does not itself qualify an
installer, embedded runtime, archive or filesystem image for redistribution.

## External images and private packages

Keep FM1's complete source-built MIT loader source/header/notices. That loader
is distinct from Outrigger's external wl82loader blob, stock FM1 images and
private store image, whose redistribution permissions are unresolved. Do not
bundle those external/private images as approved public assets.

Before public binaries, finish the dependency/font/SDK/controller inventory,
all required notices and corresponding source/build/relinking route for relevant
GPL/LGPL components. The unchanged private Windows DeckBridge package lacks its
IJG encoder acknowledgment; newer Mac notice sets do not repair that old artifact.
Retaining an internal ELF/map is not, by itself, a complete compliance mechanism.

The public source recipes do not depend on sharing anyone's raw backup or
private store image. Outrigger can compile without its external loader blob;
features requiring that blob need separately obtained compatible content. The
current Mac installer scripts also validate immutable private input archives
and a machine-specific preflight. Publishing those scripts does not publish
their inputs or make that private installer publicly reproducible.

Before distributing a binary, record the exact source and dependency revisions,
compiler/SDK/build configuration, selected notices, applicable corresponding
source/relinking materials, and redistribution terms for every included asset.
Do not substitute a different public native library merely to avoid a missing
private packaging input: DeckBridge's two branches have different FFI contracts.

Freenove's reference repository is CC BY-NC-SA 3.0. Board facts and independent
configuration do not grant permission to copy vendor code, schematics or artwork
into permissive ports. Keep the actual provenance and original notices visible.

Never publish raw flash/NVS/SD/store backups, credentials, pairing keys, owner
photos or private machine logs. Inherited upstream history may contain sample
binaries; it must not be described as exclusively source under one root license.

Primary project license files and selected third_party notices accompany each
component. GNU's [GPL FAQ](https://www.gnu.org/licenses/gpl-faq.html) explains
aggregation and static LGPL considerations; apply the actual license text and
distribution contents rather than treating this register as blanket clearance.
