# Changelog

All notable changes to this pack are documented here.
Format based on [Keep a Changelog](https://keepachangelog.com/). Dates are ISO 8601.

## [1.0.0] - 2026-07-04

First tagged release. Baseline pack plus newly-verified skins, cleaned up and documented.

### Added
- **6 new skins** (deduplicated by SHA-256 against the existing pack before adding):
  - `MatrixCodeAuroraBootV4.xzp`
  - `MatrixCodeAuroraBootNoMusicV4.xzp`
  - `MatrixCodeTrinityBootV4.xzp`
  - `MatrixCodeTrinityBootNoMusicV4.xzp`
  - `Default.xzp`
  - `STOO Regular.xzp`
- Project banner at `.github/assets/banner.svg`.
- This `CHANGELOG.md`.
- `.gitignore` to keep OS cruft and archive files out of the repo.

### Changed
- Rewrote `readme.md`: banner, badges, install/usage/NXE steps, Aurora file-structure and controls as tables, contribution rules.

### Notes
- Verified new sources against an archive.org Xbox 360 theme dump and a local skin dump; only genuinely-new, Aurora-compatible files were added. Duplicates (identical content) and non-Aurora formats (stock 360 NXE themes) were excluded.

### Pack contents
- **CoverFlow layouts:** 47 (`.cfljson`) — `Aurora/Media/Layouts`
- **Skins:** 76 (`.xzp`) — `Aurora/Skins`
- **Backgrounds:** NXE / OG Xbox / Aura wallpaper sets — `Aurora/User/Backgrounds`
