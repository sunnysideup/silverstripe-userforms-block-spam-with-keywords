# Changelog

## [Unreleased] — from c809d7f to f0b69ec (2026-11-29)

### Changed
- The `sunnysideup/sswebpack_engine_only` dev dependency now points to the `5.x-dev` branch instead of `dev-master`.

### Fixed
- Blank spam keywords are now ignored. Previously an empty or whitespace-only keyword would match every submission and block all form entries.
- Spam keywords are now trimmed of surrounding whitespace before matching.
- Spam checking now works on fields that submit arrays, such as checkbox sets and file uploads. Previously these values were passed straight to the string comparison, which could cause errors or let spam through. Each value in the array is now checked.
- Non-text values are skipped safely instead of being compared as strings.

### Dependencies
- Updated: `sunnysideup/sswebpack_engine_only` (dev) `dev-master` -> `5.x-dev`. This is not a major version bump.

### ⚠️ Review carefully
- Form validation behaviour has changed. Submissions with array values that contain a blocked keyword will now be rejected, and these were not checked before. Test forms with checkbox sets and file uploads.
- The dev dependency now tracks a different branch (`5.x-dev`). Confirm it is compatible with your build tooling.
