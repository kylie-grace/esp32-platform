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

## Starting from public source

Gitea is the maintainer's primary engineering record; it is not an access
requirement for contributors. The maintained public repositories retain their
actual upstream fork relationships. Use `publication.github_url` and
`publication.public_branch` from [components.json](components.json), once those
URLs are verified. The complete integration is normally `freenove`; independent
native source uses `main`, and DeckBridge's earlier variant is `mini-development`.
An engineering or private `publication/*` ref is not automatically public.

Follow [BUILD](BUILD.md) for portable source recipes rather than depending on a
private coordinator checkout. In particular, retain the exact clean sibling
WebSockets commit for native builds, FM1's managed flags, Outrigger's generated
board/bench/version headers, and CYD's profile-driven staging and safety wraps.
If a required input or clean-host step is missing, report that precise gap;
do not remove the check or silently substitute another SDK/native binary.

Start a focused branch from the intended maintained source, for example
`git switch -c fix/touch-release`. Include the actual source SHA, dependency
changes, relevant host checks and build command/result. For hardware changes,
record board identity and real cold/warm boot, touch, return and peripheral
observations separately. A successful compiler run is not a hardware result.

Some historical coordinator-host harnesses and machine-specific evidence are
not in this portable handbook. Recorded test counts do not imply that a public
checkout contains every original harness or private fixture. Prefer useful
component-local tests with sanitized fixtures, and state which checks another
developer can actually run. Exporting the remaining portable harnesses is
separate work; never publish settings/backups to make a test reproducible.

## Review and publication boundaries

Report downstream issues in the relevant maintained component repository;
use the hub for cross-application integration/documentation. Keep generic
upstream fixes separate from complete board/platform changes so they can be
reviewed independently. Do not imply that upstream authors support this port.

Selected source publication does not automatically release firmware or packages.
Keep Actions and automatic binary upload/release workflows disabled until
contents and license obligations are qualified. Do not create a Pages site or
change an existing site as an incidental source-publishing step. Do not mirror
private refs, tags, backups or artifacts. Automation must not submit upstream
PRs or contact maintainers on the owner's behalf without explicit instructions.

Retain history when refreshing public branches: append the old publication tip
and newer reviewed source as appropriate, build the new tree from reviewed
source plus the documented overlay, and publish without force. Recheck the
public default, exact remote heads, notices and guide links afterward.

Report reproducible steps, exact source/build/model/version and sanitized
observations. Exclude Wi-Fi passwords, setup keys, tokens, device identifiers
and private backups from issues. Distinguish host checks, build, readback,
physical test and owner report. See [TESTING](TESTING.md) for current gaps and
[LICENSES](LICENSES.md) before proposing any public binary release.
