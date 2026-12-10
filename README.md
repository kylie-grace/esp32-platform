# Freenove AppDeck

**One ESP32-S3 touchscreen for music, MIDI and everyday controls.**

![Freenove AppDeck: music, MIDI and Stream Deck on one touchscreen](assets/brand/appdeck-hero.svg)

<p align="center"><sub>Original brand illustration. Software views and their provenance are shown below.</sub></p>

<p align="center">
  <a href="#the-apps">Explore the apps</a> ·
  <a href="SETUP.md">Use your AppDeck</a> ·
  <a href="BUILD.md">Build from source</a> ·
  <a href="PORTING.md">Add another app</a>
</p>

AppDeck turns the **Freenove FNK0104S 4-inch display** into a reusable home for
independent firmware. Pick an app from Launcher, use it, then return to choose
something else. Keep more firmware in the microSD library and install it as
needed. The first apps are a starting point, with room for more.

The existing [Launcher](https://github.com/bmorcelli/Launcher) provides the
firmware manager. Our edition adds the Freenove board support and a touch-first
home with larger controls, a selectable accent, sleep/wake and a battery estimate.
Electric pink is very welcome here.

## The apps

| App | What it brings to the screen | Source |
| --- | --- | --- |
| **Launcher** | A clear home screen, app selection, microSD firmware library and flexible flash allocation. | [Open the Freenove fork →](https://github.com/kylie-grace/launcher) |
| **FM1 Buddy** | The matched FM1 companion, preserved with its original features and a managed route back to Launcher. | [Explore FM1 Buddy →](https://github.com/kylie-grace/fm1buddy) |
| **Native Stream Deck** | Your official Elgato actions and button images over Wi-Fi. Mini and MK.2 layouts; two saved computer targets, one active at a time. | [Explore the client →](https://github.com/kylie-grace/streamdeck-client) |
| **Outrigger** | Another M-VAVE FM1 companion, with a Freenove profile, checked storage ownership and a touchscreen return route. | [Explore Outrigger →](https://github.com/kylie-grace/outrigger) |
| **CYD MIDI Controller** | Ten musical modes, a roomier touch menu, and USB/BLE MIDI integration under development. | [Explore CYD MIDI →](https://github.com/kylie-grace/cyd-midi-controller) |

The native deck connects through [DeckBridge](https://github.com/kylie-grace/deckbridge)
to the **official Elgato Stream Deck desktop app**. Your actions, profiles and
plugins stay in Elgato's software. The separately licensed
[WebSockets dependency](https://github.com/kylie-grace/arduino-websockets) has its
own maintained source fork.

## Screens and previews

<p align="center">
  <a href="assets/screens/fm1-themes.png"><img src="assets/screens/fm1-themes.png" alt="FM1 Buddy theme chooser, an unchanged upstream software capture" width="360"></a>
  &nbsp;&nbsp;
  <a href="assets/screens/outrigger-play.png"><img src="assets/screens/outrigger-play.png" alt="Outrigger play view, an unchanged upstream software render in its original 240 by 280 layout" width="232"></a>
</p>

**FM1 Buddy theme chooser** and **Outrigger play view**, credited to their
original projects. These are unchanged upstream software views, not photographs
of the current Freenove builds. Outrigger's example uses its original compact
layout; our board is landscape. [Image credits, licenses and provenance](assets/README.md).

## Get started

| You want to… | Start here |
| --- | --- |
| Use an already installed unit, switch apps or configure a Mac | [Setup and everyday use](SETUP.md) |
| Build the maintained firmware or bridge | [Build guide and pinned source map](BUILD.md) |
| Bring another firmware into the library | [Board and firmware compatibility guide](PORTING.md) |
| Check what has actually been tested | [Qualification and remaining tests](TESTING.md) |
| Contribute a fix or report an issue | [Contribution guide](CONTRIBUTING.md) |

**This is a source edition.** Prebuilt firmware and desktop-package releases
remain separate work. The build guide records reproducible inputs and current
limits; it does not promise a one-click installer or byte-identical output.
Protect your existing firmware and settings before changing a device.

## How it fits together

```mermaid
flowchart LR
  SD[MicroSD firmware library] --> L[Launcher]
  L --> F[FM1 Buddy]
  L --> O[Outrigger]
  L --> C[CYD MIDI Controller]
  L --> N[Native Stream Deck]
  N <-->|Local Wi-Fi| B[DeckBridge on the active Mac]
  B <--> E[Official Elgato software]
```

One app runs at a time. Each app keeps its own source and settings contract.
Launcher reuses its established boot architecture; AppDeck does not require a
new custom bootloader. FM1 apps use the shared USB port in host mode, while the
native Stream Deck uses the local network.

<details>
<summary><strong>What is verified today?</strong></summary>

| Component | Recorded result | Still open |
| --- | --- | --- |
| Launcher | Installed; display, touch, app selection, sleep and return exercised; larger configurable-color UI owner-accepted. | Full restoration scenarios and broader stress testing. |
| FM1 Buddy | Matched v0.1.44 plus managed return/update guard installed; basic USB-FM1 use reported. | Detailed protocol and update regressions. |
| Native Stream Deck | v0.1.7 installed; work-Mac pairing and grid display reported; touch UI and battery header accepted. | Second Mac and detailed button/action, hold, profile and outage qualification. |
| Outrigger | Freenove port and owned store installed; basic FM1 use and touchscreen return reported. | Detailed device and storage scenarios. |
| CYD MIDI | All ten modes retained; roomier launcher.2 installed and image-verified; menu owner-accepted. | Actual musical operation and automatic USB return. |

A successful build is not a hardware test. See [TESTING](TESTING.md) and the
[source catalog](components.json) for the separate reviewed, compiled and
installed revisions. Fresh external-machine reproduction remains incomplete.

</details>

## Built together

Directed and hardware-tested by **[kylie-grace](https://github.com/kylie-grace)**,
with **[Codex](https://github.com/codex)** assisting the engineering, tests and documentation.
[Credits and authorship](CREDITS.md) explain the historical `katrax-bot` identity.

AppDeck builds on work by **bmorcelli, konsumer, lukasMega, Chad Thornton,
Nick Culbertson, Markus Sattler** and their contributors. Reused projects are
actual upstream-tracked forks; original history and required notices remain.
Each component retains its own license. [License map](LICENSES.md) ·
[Artwork and image notices](assets/README.md).

An independently maintained project for Freenove hardware. Elgato's software
and the original upstream projects remain their respective authors' work.
