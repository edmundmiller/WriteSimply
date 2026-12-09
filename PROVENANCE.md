# Provenance

WriteSimply comes from the `WriteSimply` Vale package in the user-supplied
`nascent-manuscript-main` source archive.

- Archive: `nascent-manuscript-main.zip`
- Archive SHA-256: `275a49bfef61794e2dce5e8ea25d0be802e1597050c32df8b4f83cb0c28e4f86`
- Archived Git commit: `ca9b2a5b446fe3f9c3b78cfa75c8e595615c4643`
- Source path: `.vale/packages/WriteSimply/WriteSimply`
- Extracted on: 2026-08-24

The package originally contained `PlainWords.yml`, `Filler.yml`, and
`SentenceLength.yml`. The first commit in this repository adds all three, and
later commits record each change to them.

## Reviewed differences

All source phrases and alert levels are preserved. Three things differ.
`PlainWords` matches eight inflections the source omitted, such as `utilizes`
and `was able to`. The
sentence-length threshold is 35 words instead of the source package's 30 to
reduce low-signal findings from sentences just over the original limit. One
replacement was corrected: `a majority of` suggested `most` in the archive,
which produced ungrammatical text such as `most the samples`; the package
suggests `most of` instead.
