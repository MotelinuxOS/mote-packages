# mote-packages

Mote package release-recipe boundary (ADR 0012 P4 pilot).

This first P4 pilot holds the `mote-bash-config` recipe as an isolated test-side handoff candidate. It consumes terminal source from `MotelinuxOS/mote-terminal` and retains the existing `mote-desktop` recipe as the sole production release path until validation and the authorized publication/signing switch are completed. No signing key, Pages write authority, or release workflow lives here yet; `vykar/` local preparation material is intentionally not part of this recipe boundary.

## Pilot scope

- `packages/mote-bash-config/`: recipe + license copied from the Desktop release path with only the package URL pointing to `mote-packages`.
- Build test: combine a clean `mote-terminal` checkout's `terminal/` with this PKGBUILD/license in a temporary work directory and run `makepkg --cleanbuild --nodeps -f`; no network, daemon or signing.
- Old/new verification: package file list, modes, dependencies, scripts, backup and content agree with the Desktop-built package (metadata URL differs as expected); a temporary `pkgrel` bump verifies the upgrade path from the old built version.
- Rollback: discard this test-side recipe and continue using the Desktop recipe; no user-visible package or `[mote]` repository change was made.
