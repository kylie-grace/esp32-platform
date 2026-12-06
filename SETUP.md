# Setup and everyday use

## Screen and existing firmware

Use the exact FNK0104S hardware described in PORTING, with a data-capable cable,
reliable power and microSD. Before replacing any existing installation, make and
verify full flash and relevant SD backups. Retain the bootloader, table, NVS,
settings and app data. Do not use a generated factory image as an app update.

Launcher selects installed applications from large cards. Library installs raw
firmware images from SD; flash capacity determines which remain resident.
Settings contains the accent/color and battery configuration. The moon control
puts the board into touch-wake deep sleep; a tap returns to Launcher. Main cards use the accent outline and
fill while pressed. The smaller utility buttons retain their existing treatment.

FM1 Buddy's managed build exposes Return to Launcher in Settings when a valid
Launcher is detected and work is idle. Outrigger has Return to Launcher in Setup.
Native Stream Deck uses Menu → Launcher. CYD uses BACK from a mode, then Launcher in the upper-right menu header.
The initial menu was visible in an owner photo; owner accepts the updated layout; individual touch, automatic USB return and
real MIDI qualification remain incomplete.

## Stream Deck and computers

The bridge runs on each computer beside the official Elgato application. Keep
each computer's Elgato pairing and bridge/device token independent. The screen
saves two targets and switches one active connection through Menu → Switch Mac.

Initial screen Wi-Fi provisioning uses its temporary Deck Setup hotspot and
the setup key shown on the screen. Open the displayed address and authenticate
with user deck and that key. Once configured, both computers and the screen use
the ordinary LAN. Bonjour advertises bridge services; it does not configure the
screen's Wi-Fi or replace the screen-to-bridge authorization step.

There are two pairing relationships: Elgato ↔ virtual network dock, and native
screen ↔ bridge Browser deck. Generate a fresh Browser deck code for the screen
and wait for a saved/paired result before closing Setup with Done. Do not post
setup keys, pairing codes or tokens in issues/screenshots.

Select Mini (3×2) or MK.2 (5×3) in Browser deck settings. The screen follows the
bridge model. Model changes may recreate/reconnect the virtual device and affect
its profiles. Menu opens an overlay so footer controls do not consume the grid.
An unavailable computer/Elgato state should show connection status rather than
leave an interactive stale deck; detailed outage/recovery qualification remains.

The maintained Mac packaging uses admin port 44661 and Browser deck port 44660;
3000 is not required. CORA/network-dock service ports are separate (the observed
release used 5343/5344); avoid treating the admin page as the screen endpoint.
The app installs per user and runs at login without a Terminal in daily use.
Packages remain unsigned/not notarized. A corrected older package paired on
the work Mac; the newer installer/login path and Intel Mac remain incomplete.
Do not automatically downgrade Elgato: version 7.6.1 had a reported same-host
pairing issue, and the exact installed version must be recorded during testing.

## Pedal, USB and battery

The screen's single native USB PHY cannot simultaneously serve the workstation
and act as the pedal's host. Use the established correctly powered OTG arrangement
for pedal operation and reconnect directly for development. A USB hub is not a
USB role switch. Validate power routing and avoid back-powering the computer.

Battery percentage is a voltage-derived estimate, shown with ~, not a fuel gauge.
Enable Battery installed only when a suitable pack is actually attached. USB
data presence and rising voltage are charging hints; powered OTG may supply external power without a USB data connection, and actual
charging current is not measured. Do not use the indicator as proof of cell presence or charge state.
