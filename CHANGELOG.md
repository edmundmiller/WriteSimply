# Changelog

## 1.2.0 - 2026-12-08

### Added

- `WriteSimply.PlainWords` matches `utilized`. This can add alerts to prose
  that was clean under 1.1.0, including where the word modifies a noun, as
  in `utilized capacity`.

## 1.1.0 - 2026-12-08

### Added

- `WriteSimply.PlainWords` matches eight more inflections: `utilizes`,
  `utilizing`, `are able to`, `am able to`, `was able to`, `were able to`,
  `have the ability to`, and `had the ability to`. These can add alerts to
  prose that was clean under 1.0.1.

## 1.0.1 - 2026-12-08

### Changed

- Raised the `SentenceLength` threshold from 30 to 35 words to focus findings
  on sentences more likely to need editorial revision.
- Tested against Vale 3.30.0 instead of 3.18.0, which skipped prose inside
  MDX components.

### Fixed

- `meta.json` declared support for Vale 3.0.0 and later. The rules need
  3.15.1: earlier releases reject the `capitalize` key or garble the
  `SentenceLength` message.
- The `prek` example in `INTEGRATIONS.md` claimed to fail on suggestions, but
  it passed and printed nothing. It now prints findings and explains how to
  block commits.

## 1.0.0 - 2026-08-26

### Added

- `WriteSimply.DirectVerbs`, with exact substitutions for inflections of
  `make use of`, `take into consideration`, and `give consideration to`.
- `WriteSimply.Redundancy`, with four low-ambiguity redundant phrases.
- Attribution to Paul Graham's “Write Simply” and documented boundaries for
  principles that require human editorial judgment.

The new rules add suggestion-level alerts. Existing `PlainWords`, `Filler`,
and 30-word `SentenceLength` behavior is unchanged.
