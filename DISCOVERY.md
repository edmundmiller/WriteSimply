# Discovery

WriteSimply is listed in the Vale package catalog. The GitHub description and
topic are not set yet. Each step here changes external project state, so a
maintainer must perform it manually.

## Vale Package Explorer

The catalog entry was merged on 2026-12-11 in
[`vale-cli/packages` pull request 31](https://github.com/vale-cli/packages/pull/31).
`Packages = WriteSimply` now installs the latest release by name, and the
[Vale Package Explorer](https://vale.sh/explorer) lists the package.

This is the entry in `library.json`:

```json
{
    "name": "WriteSimply",
    "description": "Flags wordy substitutions, empty framing, and long sentences.",
    "homepage": "https://github.com/edmundmiller/WriteSimply",
    "url": "https://github.com/edmundmiller/WriteSimply/releases/latest/download/WriteSimply.zip",
    "logo": "https://github.com/edmundmiller.png",
    "tags": [
        "style"
    ]
}
```

Changing the entry needs another pull request to that repository. Consumers
that need reproducible results should still use the versioned release URL
shown in `README.md`.

## Keep the catalog entry working

The entry's `url` points at the latest release, so each release must keep that
URL valid:

1. Review and merge the intended release commits.
2. Move the relevant `CHANGELOG.md` entries from `Unreleased` to the approved
   semantic version and date.
3. Run the release checks from `README.md` at the commit to tag.
4. With explicit approval, create and push the tag, then publish the generated
   archive as an asset named `WriteSimply.zip`.
5. Confirm that the archive contains one top-level `WriteSimply/` directory and
   that this URL downloads it:

   ```text
   https://github.com/edmundmiller/WriteSimply/releases/latest/download/WriteSimply.zip
   ```

Consumers that install by name get a new release the next time they run
`vale sync`. Choose versions from the release policy in `README.md`, because a
minor release can add alerts for them without any change on their side.

## GitHub discovery

This step is still to do. In the repository settings, add this description:

> A small Vale style for direct prose.

Add the `vale-linter-style` topic. This places the repository in Vale's
[community topic listing](https://github.com/topics/vale-linter-style). The
catalog entry does not depend on it.
