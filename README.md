# Freenove ESP32-S3 firmware platform

A reusable FNK0104S 4-inch touchscreen platform using the existing open-source
Launcher to select independent applications. It retains FM1 Buddy, adds a native
Elgato-managed Stream Deck client and Outrigger, and an installed, image-verified CYD MIDI port.

This handbook links the published source repositories under **kylie-grace**.
Each component keeps its upstream history and license. Start with the build and
setup guides; downloadable firmware releases remain a separate milestone.

| Firmware | Current qualification |
| --- | --- |
| [Launcher](https://github.com/kylie-grace/launcher) | Installed; display/touch/navigation/sleep and return exercised; owner accepts the larger configurable-color UI |
| [FM1 Buddy](https://github.com/kylie-grace/fm1buddy) | Matched v0.1.44 plus managed return/update guard installed; basic USB-FM1 use reported |
| [Native Stream Deck](https://github.com/kylie-grace/streamdeck-client) | v0.1.7 installed; work Mac pairing/grid display reported; second Mac and detailed scenarios incomplete |
| [Outrigger](https://github.com/kylie-grace/outrigger) | Freenove port and owned 4 MiB store installed; basic FM1 use and touch return reported |
| [CYD MIDI Controller](https://github.com/kylie-grace/cyd-midi-controller) | All ten modes retained; roomier launcher.2 installed/image-verified; roomier UI owner-accepted; automatic USB return and real MIDI pending |

The Mac bridge is [DeckBridge](https://github.com/kylie-grace/deckbridge); the
[WebSockets dependency](https://github.com/kylie-grace/arduino-websockets) remains
separately licensed. Reused projects are actual forks of their credited upstreams.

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
active at a time. FM1 applications use the shared USB port in host mode.

## How it fits together

Launcher boots one application at a time; the microSD library holds additional
images. Only the native deck needs the Mac bridge.

```mermaid
flowchart LR
  SD[MicroSD firmware library] --> L[Launcher]
  L --> F[FM1 Buddy]
  L --> O[Outrigger]
  L --> C[CYD MIDI Controller]
  L --> N[Native Stream Deck]
  N <-->|Local Wi-Fi| B[DeckBridge on active Mac]
  B <--> E[Official Elgato software]
```

The physical platform works for its owner, with explicit qualification limits.
A successful compile is not evidence of hardware behavior, and basic use does
not establish every MIDI, update, outage or recovery scenario. The public source
catalog separates inspected, compiled and actually installed/tested revisions.
