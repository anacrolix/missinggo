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

## [v2.12.0] - 2026-11-17

The v2 module no longer depends on missinggo v1: packages that still imported
`github.com/anacrolix/missinggo/<pkg>` since the 2019 module path change now import `/v2`.

**Breaking changes:** `prioritybitmap.IterTyped` now takes `func(int) bool` explicitly (v2's
`bitmap.BitIndex` is `uint32`).

Changes:

- Drop the dependency on missinggo v1, and bump anacrolix/log to v0.17.0 and anacrolix/tagflag to
  v1.4.0, whose older versions also required v1 (#30, `7acf678`, fixes #29)
- Tests use go-quicktest/qt instead of stretchr/testify (#27, `c066310`)

## [v2.11.0] - 2026-06-24

Changes:

- `bitmap` uses roaring v2 (#25, `75c1462`). Thanks to @DhruvilK7
- `pubsub`: add `NumSubs`, and `Publish` returns early when there are no subscribers (`b095386`,
  `a9c74dc`)
- `cmd/http-file-server` logs response status codes (`4593ed1`)
- CI picks the Go version from go.mod and uses current actions (#26, `56e10be`, `7f0c9bd`). Thanks
  to @DhruvilK7

## [v2.10.0] - 2025-07-31

Changes:

- Upgrade to anacrolix/stm v0.5.0 (`717e939`)

## [v2.9.0] - 2025-07-29

Changes:

- `panicif`: add `Zero`, `NotZero`, `GreaterThanOrEqual` and `LessThanOrEqual`, and fix `Nil` and
  `NotNil` for nil pointers held in interfaces (`8321019`, `04b7539`, `ffad625`, `7a28457`)
- `xprometheus` is renamed to `expvar_prometheus`; it only registers the default collector through
  the new `RegisterDefault`, and the deprecated `prometheus.NewExpvarCollector` forwards to it
  (`606dcfd`, `aa4691b`, `ddd9eb1`)
- `cmd/http-file-server` logs requests (`fe5598c`)

## [v2.8.0] - 2024-10-08

Changes:

- Add the `slicepool` package and `PopScheme` (`5da762c`)
- `panicif.Eq` and `NotEq` no longer allocate (`5faa065`)
- `perf` is its own module (`29c3f75`, `b03ba39`)

## [v2.7.4] - 2024-09-09

Changes:

- Add `panicif` functions, including `Nil`, `NotNil`, `Eq`, `SendBlocks`, `GreaterThan` and
  `LessThan` (`15fa01b`, `7985420`, `c8ffb94`)
- Deprecate functions that have modern Go replacements (`ac57a59`)

## [v2.7.3] - 2023-09-27

Changes:

- Formatting and comments only (`f983e47`, `d6d5373`)

## [v2.7.2] - 2023-07-19

Changes:

- `httpmux`: the path parameter context key is unique to the package (`1d2eb19`)
- `filecache`: still prune and update an item when removing its file fails (`a582b4f`)
- Bump prometheus/client_golang to v1.11.1 (#23); add a GitHub Actions workflow (`9b74eff`)

## [v2.7.1] - 2022-10-06

Changes:

- `filecache`: fix not making directories on Windows (#22, `b507ebb`, `fed0dfa`). Thanks to @ftk

## [v2.7.0] - 2022-04-28

Changes:

- Add `runid/zombiezen` (`fbac3e5`)
- `xprometheus` no longer exposes memstats (`823a38d`)

## [v2.6.0] - 2022-03-17

Requires Go 1.18.

Changes:

- `pubsub` is generic (`826a703`)
- `IsZeroValue` uses generics, and `IsEmptyValue` ignores unexported struct fields (`6719d4a`,
  `033f356`). Thanks to @allhailjarjar

## [v2.5.3] - 2022-01-08

Changes:

- Fix a build issue on darwin (`179c2e7`)

## [v2.5.2] - 2021-07-13

Changes:

- Fix remaining v2 import paths (#20, `e21e4dd`). Thanks to @ucwong
- Update dependencies (`b064836`)

## [v2.5.1] - 2021-06-23

Changes:

- Implement `FileInfoAccessTime` for `GOOS=js` (`f17bae6`)
- `bitmap`: define `BitIndex`, `BitRange`, `MaxInt` and `ToEnd` from roaring (`b3d95d6`)
- Add `runid/crawshaw` (`ddce855`)

## [v2.5.0] - 2020-11-16

Changes:

- `prioritybitmap`: export `Set` methods and abstract the bit index set (`0a4296b`, `6044cef`,
  `f02f648`)
- `pproffd`: enabled when `PPROFFD` is set, with the `Wrapped` interface and `CloseWrapper` for
  custom wrappers; `filecache` uses it (`b24b3ec`, `7aefd86`, `747d9d7`, `a083953`)
- `filecache`: fix concurrent use of `Cache` (`0b235ba`)
- Google BTree ordered map uses items in place (`d6c5397`)

## [v2.4.0] - 2020-02-21

Changes:

- Add `resource.DirInstance`, implemented by `filecache` (`597ef97`)
- `bitmap.Bitmap` `Len`, `Contains` and `Get` take value receivers (`c444b61`, `fc3212f`)
- `prioritybitmap` no longer has an internal mutex (`03f687a`)
- Switch to anacrolix/log v0.4.0 (`ad7ce9a`)

## [v2.3.1] - 2019-11-07

Changes:

- Fix the stm version (`14d85d8`)

## [v2.3.0] - 2019-11-07

Changes:

- `conntrack` is reimplemented on STM with persistent data structures, and adds priorities and
  `Instance.Allow` (`5950d24`, `52947c6`, `7996106`, `6c9bd0e`)
- STM containers move to `stmutil`, importing anacrolix/stm directly (`ce8a62a`, `acf00e5`)
- Add `MultiLess.Compare` (`05901b3`), `iter.First` (returning the value) (`2ef6d2f`, `82a0668`)
  and `cmd/jenny` (`4b6ccc7`)

## [v2.2.0] - 2019-08-15

Changes:

- `perf`: add `sort=desc` to `/debug/perf` (`f669462`)
- CI runs 32-bit tests (`c0ccd22`, `bfa7df3`)

## [v2.1.2] - 2019-07-26

Changes:

- `prometheus`: fix tests with `-count` > 1 (`5599c0c`)

## [v2.1.1] - 2019-07-26

Changes:

- `prometheus`: test a bad JSON string (`18c25e4`); add CircleCI config (`3d85a14`)

## [v2.1.0] - 2019-04-27

Changes:

- Add the `prometheus` module, with a collector for all expvars (`3959571`)
- `httpmux` inserts an OpenCensus span for the selected handler (`06ffe87`)
- `conntrack`: add created time to `EntryHandle`s (`d819ecc`)
- `filecache`: return the mkdir error if opening fails a second time (`27ddd6d`)

## [v2.0.1] - 2019-03-26

Changes:

- Fix the module import path to `github.com/anacrolix/missinggo/v2` (`74fecba`)
- `runid`: create the runs table if it doesn't exist (`1ab2af8`)

## [v2.0.0] - 2019-03-26

**Breaking changes:** `Ttfb` is renamed `TimeToFirstByte`, and is only set after a byte is written
(`18a956c`).

Releases below are of the v1 module (`github.com/anacrolix/missinggo`), some made after v2.0.0.

## [v1.3.0] - 2021-06-23

Changes:

- `FileInfoAccessTime` forwards to v2 (`4ef98f0`)
- Add `iter.First` (`4a29b4c`)

## [v1.2.1] - 2019-07-26

Changes:

- Skip a test that assumes 64-bit `int`; CI runs 32-bit tests (`ebeec26`, `39ae473`, `4fd0f1d`)

## [v1.2.0] - 2019-08-15

Changes:

- Remove the `perf` package, now required as `./perf` (`b888af8`, `5c30c82`)

## [v1.1.1] - 2019-04-27

Changes:

- `conntrack`: add created time to `EntryHandle`s (`185c08c`)
- `filecache`: return the mkdir error if opening fails a second time (`db695cc`)
- `runid`: create the runs table if it doesn't exist (`a3edb6f`)

## [v1.1.0] - 2019-03-12

Changes:

- Add `httpmux.Mux.Pattern` and `GetHandler` (`b6bbb5a`)

## [v1.0.0] - 2019-03-11

Changes:

- `conntrack`: `Instance.Wait` takes a context (`9fbdc9f`)

## [v0.2.0] - 2019-03-03

Changes:

- Add `cache.Cache.Candidate` and a cache implementation (`2c690dd`, `a15d472`)
- `bitmap` exposes the underlying roaring bitmap (`118c32f`)
- `multiless` moves here from anacrolix/torrent (`2eef8ac`)
- `resource.TranslatedProvider` doesn't need a pointer receiver (`73278db`)

## [v0.1.0] - 2019-01-11

First tagged release.
