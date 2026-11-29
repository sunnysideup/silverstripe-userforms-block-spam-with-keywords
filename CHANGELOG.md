# Changelog

## [Unreleased] — from c809d7f to f0b69ec (2026-11-29)

### Fixed
- Blank spam keywords are now ignored. Previously an empty or whitespace-only keyword would match every submission and block all form entries.
- Spam keywords are now trimmed of surrounding whitespace before matching.
- Spam checking now works on fields that submit arrays, such as checkbox sets and file uploads. Previously these values were passed straight to the string comparison, which could cause errors or let spam through. Each value in the array is now checked.
- Non-text values are skipped safely instead of being compared as strings.

### ⚠️ Review carefully
- Form validation behaviour has changed. Submissions with array values that contain a blocked keyword will now be rejected, and these were not checked before. Test forms with checkbox sets and file uploads.
