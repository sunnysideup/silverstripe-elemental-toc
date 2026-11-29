# Changelog

## [Unreleased] — from 30f901c to c245721 (2026-11-29)

### Changed
- Narrowed the supported Silverstripe versions: the module no longer declares compatibility with Silverstripe Framework 6 or Elemental 6. It now supports versions 4 and 5 only, which aligns it with the SS5 line of this branch.

### Dependencies
- `silverstripe/framework`: constraint changed from `^4.0 || ^5.0 || ^6.0` to `^4.0 || ^5.0` (version 6 dropped).
- `dnadesign/silverstripe-elemental`: constraint changed from `^4.0 || ^5.0 || ^6.0` to `^4.0 || ^5.0` (version 6 dropped).
- No packages were added or removed, and no major version bumps.

### ⚠️ Review carefully
- Projects running Silverstripe Framework 6 or Elemental 6 will no longer be able to install or update to this version through Composer. Check that no site on SS6 depends on this branch.

To save time and speed up development, we do not maintain a change log.

Please see commit log on github for changes or contact Sunny Side Up for more information.
