# Qualification and known limits

Always label evidence precisely: source inspection, host/simulation checks,
successful compilation, readback/image verification, physical test or owner
report. These are different results. Preserve the source/build/image identity
and conditions for each, without exposing runtime settings or device identities.

The component catalog records the source snapshots. Launcher, FM1 Buddy, native
Stream Deck and Outrigger are installed/image-verified. The owner reports basic
FM1 use and return through Launcher; Work Mac pairing and grid display are
reported. The newer UI is accepted. These do not imply all controls, messages,
profiles, holds, loader/update paths or storage operations were individually tested.

The CYD MIDI app is installed and independently ROM-image-verified, with 65 host groups covering geometry, real adapter
framing/routing functions, subscription/buffer lifetime, checked return and NVS/
BLE-store protections. SDK/display/USB stand-ins are used. Dynamic installation leaves 4.5 MiB free;
all old app/store/boot bytes and unrelated NVS records match across staging.
Owner photo confirms the initial menu; the owner also accepts the roomier .2
menu. Visible Launcher return is reported, while automatic USB re-enumeration,
individual musical controls and real USB/FM1/BLE remain incomplete. The roomier menu revision has production draw/dispatch
host checks for both boards and all 153,600 physical pixels; the updated launcher.2 image is installed/ROM-verified; the owner accepts the updated screen. Its GUI is not a substitute for a MIDI test.

## Remaining useful qualification

- Confirm the roomier CYD menu, physical touch geometry, all mode entry/exit and USB return.
- Check recognized notes/CC, holds/releases, detach/reconnect and stop/return
  with the actual powered OTG/FM1 arrangement; qualify BLE separately.
- Qualify both computers independently: official Elgato version, pairing,
  dynamic images, action, hold/release, page/profile, Mini/MK.2 and target switch.
- Exercise computer/bridge/Elgato-only outages and reconnection on the actual
  native-client build; host tests do not prove the visual experience.
- Check warm app-to-Launcher-to-app initialization and persistent settings/store
  preservation, retaining verified backups before any storage changes.
- Physical RESET recovery into Launcher has a result; complete original/current
  full-image restoration and comprehensive rollback tests remain deferred.
- Battery charge/load/capacity calibration and powered-OTG charging detection
  remain estimates/hardware limitations, not a software-only percentage fix.
- Reproduce builds on a clean external developer machine before claiming
  universally portable setup or offering a stable downloadable binary release.

Do not test FM1 firmware updates, filesystem formats or destructive recovery
merely because a normal app install was authorized. Keep explicit scope and
verified rollback data for the actual operation being performed.
