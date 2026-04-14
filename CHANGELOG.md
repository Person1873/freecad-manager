# Changelog

## [Unreleased]

### Added
- `stable-symlink` command (and menu option) to switch between installed stable
  releases, mirroring the existing `symlink` command for weekly builds
- Stable and weekly build management are now fully symmetrical: download,
  symlink picker, cleanup, and desktop entry all work the same way for both
- `--no-desktop` flag skips writing `.desktop` files; also the default when
  neither `$DISPLAY` nor `$WAYLAND_DISPLAY` is set
- `find_appdir()` scans `$PATH` for a writable directory at startup, preferring
  entries under `$HOME`; creates `~/.local/bin` as a last resort

### Changed
- Both stable and weekly AppImages now stored in the same directory — `~/Apps`
  and the separate `STABLE_DIR` are gone
- Stable version detection now uses the `prerelease` field from the GitHub
  releases API rather than matching tag name prefixes, so it is not tied to
  any particular versioning scheme
