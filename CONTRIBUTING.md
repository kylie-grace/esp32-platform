# Contributing and maintaining ports

Retain the upstream repository, authorship and license. Prefer a board profile
and existing HAL/driver over scattered application changes. Keep independent
applications separate and integrate through the documented boot/data contract.

Use a focused branch for generic fixes, another coherent board-support change,
and separate platform policy or optional UI proposals where appropriate. Explain
the concrete trigger/result and actual tests. A qualified board port does not
establish every other board's behavior. Preserve the existing firmware/data and
verify application image ownership before changing hardware storage.

Good first contribution candidates are small Launcher HAL/storage fixes and the
Freenove profile, Outrigger's minimal board profile, and DeckBridge Mini/model
lifecycle. Larger UI, store, updater and managed-return changes need their own
review. An equivalent configurable WebSockets guard was already observed
upstream; verify a suitable current pin rather than submitting a duplicate.

Gitea is the maintainer's primary engineering record. Public mirrors carry
selected reviewed source branches; they do not automatically release firmware
or authorize posting PRs/contact on the owner's behalf. Keep Actions/Pages and
automatic binary upload/release workflows disabled until release contents and
license obligations are qualified. Do not mirror private refs, tags or artifacts.

Report reproducible steps, exact source/build/model/version and sanitized
observations. Exclude Wi-Fi passwords, setup keys, tokens, device identifiers
and private backups from issues. Distinguish host checks, build, readback,
physical test and owner report. See TESTING for current gaps.
