# Changelog

All notable changes to [anacrolix/missinggo](https://github.com/anacrolix/missinggo) are documented in this file.

## [v2.13.0] - 2026-11-30

Builds on more platforms (such as `wasip1`) and adds a method form of `slicepool.GetMinCap` for Go
1.27.

Changes:

- `slicepool`: add the generic method `Pool.GetMinCap`, available when building with Go 1.27 or
  later. The package-level `GetMinCap` is deprecated in its favour (#31, `76d7804`)
- File access time falls back to the modification time on platforms without an access time, so
  the package builds for targets such as `GOOS=wasip1` (#28, `7ef2d5f`). Thanks to @gen2brain
- CI: replace CircleCI with GitHub Actions only, add Claude Code workflows (#32, #33)
