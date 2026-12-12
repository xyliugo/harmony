# Changelog

## [Unreleased]

### Fixed
- Thread-safe tokenizer loading: tokenizer file downloads are now serialised behind a
  process-wide `DOWNLOAD_MUTEX` (`OnceLock<Mutex<()>>`), eliminating the race condition
  that let multiple threads download and parse the same tokenizer file concurrently.
  Resolves #27; continues the work discussed in #6 and #1.

### Added
- `load_harmony_encoding_from_file()` offline loading API, so callers that ship their own
  tokenizer assets can bypass the download path entirely (#1).

## [1.1.0] - 2025-08-07

### Added
- Added missing shadcn utils.ts file for demo application
- Enhanced gitignore rules to preserve shadcn utilities

### Fixed
- Fixed MetaSep token mapping bug (was incorrectly mapped to channel token)
- Added missing MetaSep and MetaEnd token registrations in registry
- Improved tokenizer registry functionality for meta formatting tokens

### Changed
- Updated version to 1.1.0 for new release cycle

### Technical Details
- MetaSep token now correctly maps to `<|meta_sep|>` instead of `<|channel|>`
- Registry now properly recognizes MetaSep and MetaEnd formatting tokens
- Demo application now includes required utility functions for UI components
