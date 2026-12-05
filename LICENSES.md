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
License inspection concerns the actual selected dependency and compiled content,
not merely a repository badge. Source forks and firmware/package releases have
different content and distribution requirements.

Keep FM1's complete source-built MIT loader source/header/notices. That loader
is distinct from Outrigger's external wl82loader blob, stock pedal images and
private store image, whose redistribution permissions are unresolved. Do not
bundle those external/private images as approved public assets.

Before public binaries, finish the dependency/font/SDK/controller inventory,
all required notices and corresponding source/build/relinking route for relevant
GPL/LGPL components. The unchanged private Windows DeckBridge package lacks its
IJG encoder acknowledgment; newer Mac notice sets do not repair that old artifact.
Retaining an internal ELF/map is not, by itself, a complete compliance mechanism.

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
