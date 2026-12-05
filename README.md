# Freenove ESP32-S3 firmware platform

A reusable FNK0104S 4-inch touchscreen platform using the existing open-source
Launcher to select independent applications. It retains FM1 Buddy, adds a native
Elgato-managed Stream Deck client and Outrigger, and an installed, image-verified CYD MIDI port.

This handbook is prepared public source documentation. GitHub publication is
pending repository creation/write access; this is not a downloadable firmware
release. Each component keeps its upstream history and license.

| Firmware | Current qualification |
| --- | --- |
| Launcher | Installed; display/touch/navigation/sleep and return exercised; owner accepts the larger configurable-color UI |
| FM1 Buddy | Matched v0.1.44 plus managed return/update guard installed; basic USB-pedal use reported |
| Native Stream Deck | v0.1.7 installed; work Mac pairing/grid display reported; second Mac and detailed scenarios incomplete |
| Outrigger | Freenove port and owned 4 MiB store installed; basic pedal use and touch return reported |
| CYD MIDI Controller | All ten modes retained; installed/image-verified; 65 host groups pass; initial menu visible in owner photo; touch/return and MIDI tests pending |

[Setup and everyday use](SETUP.md) · [Build map](BUILD.md) ·
[Porting a new application](PORTING.md) · [Qualification](TESTING.md) ·
[Licenses](LICENSES.md) · [Contributing](CONTRIBUTING.md) ·
[Source catalog](components.json).

Launcher dynamically allocates resident firmware; SD holds a library of raw
images. Initial applications do not define a permanent final partition scheme.
Protect the existing firmware/data before any install. This platform does not
need a new custom bootloader; it reuses the established Launcher/keyboot path.

The Stream Deck client shows images and sends touch events through DeckBridge
to the official Elgato software. It is not an independent macro engine or a
desktop browser on the ESP32. Two saved computer targets are supported, one
active at a time. Pedal applications use the shared USB port in host mode.

The physical platform works for its owner, with explicit qualification limits.
A successful compile is not evidence of hardware behavior, and basic use does
not establish every MIDI, update, outage or recovery scenario. The public source
catalog separates inspected, compiled and actually installed/tested revisions.
