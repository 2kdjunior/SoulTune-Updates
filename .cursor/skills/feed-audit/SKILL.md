---
name: feed-audit
description: Audit SoulTune-Updates GitHub Releases against their JSON feeds. Use when checking a feed, a setup or zip, size, SHA-256, a missing asset, leftover files, or whether an installed copy would accept a download. The git tree is only the README; real content is GitHub Releases. A bad feed reaches installed copies.
---

# Feed audit

SoulTune-Updates (`2kdjunior/SoulTune-Updates`) is a public host. On `main` the git tree is only `README.md`. Installers, zips, and JSON feeds live on GitHub Releases.

A feed is what installed copies read. Soul Tune checks a download's **size** and **SHA-256** against that JSON before it installs anything. A mismatch, a missing file, or a feed that points at the wrong build can reach every installed copy that opens after the change. Website download of `feed/SoulTune-Setup.exe` is the same public file.

This skill is read-only. Do not upload, clobber, or delete assets. Follow `no-asset-rewrites`. If a publish is wrong, follow `publisher-trace` and fix the publisher, not this tree.

## Where to look

1. List releases and tags on `2kdjunior/SoulTune-Updates`. Do not treat `git ls-files` as the inventory.
2. Download each JSON feed from its release. Schema is `1`.
3. Download the file the feed names, to a temp directory outside git.
4. Hash it. Compare byte size and SHA-256 to the feed. Also compare GitHub's asset `size` when the API reports it.
5. Confirm the feed URL host and path point at this repository's releases (paid-only builds may instead point at the licence server).

Live URLs:

- Free feed: `https://github.com/2kdjunior/SoulTune-Updates/releases/download/feed/update-free.json`
- Website setup: `https://github.com/2kdjunior/SoulTune-Updates/releases/download/feed/SoulTune-Setup.exe`
- Build setups: `https://github.com/2kdjunior/SoulTune-Updates/releases/download/build-<n>/SoulTune-Setup-<version>.exe`
- Companion feeds sit on their own tags (`soul-panel`, `soul-tools`, `soulscreen`, `soulclip`, leftover `litelasso`).

Example check (replace names from the feed you downloaded):

```bash
curl -fsSL -o /tmp/update-free.json \
  https://github.com/2kdjunior/SoulTune-Updates/releases/download/feed/update-free.json
# read setup.url, setup.size, setup.sha256 from the JSON
curl -fsSL -o /tmp/setup.exe "<setup.url>"
stat -c %s /tmp/setup.exe
sha256sum /tmp/setup.exe
```

Compare `stat` to `setup.size` and `sha256sum` to `setup.sha256` (lowercase hex). Repeat for every named file on that feed (`setup`, `zip`, SoulScreen's `setup`).

## What each release should contain

| Tag | Feed | Named files | Who reads it |
| --- | --- | --- | --- |
| `feed` | `update-free.json`, leftover `update-paid.json` | `SoulTune-Setup.exe` for the website | Free copies read `update-free.json`. Premium copies with a licence server read `{licence server}/v1/feed/paid`. |
| `build-<n>` | none | `SoulTune-Setup-<version>.exe` | The free feed's `setup.url` should name this asset. Newest 10 builds are kept, plus any build a feed still offers. |
| `soul-panel` | `soul-panel.json` | `SoulPanel-<version>-<build>.zip` | Soul Tune when it installs Soul Panel. |
| `soul-tools` | `soul-tools.json` | `SoulTools-<version>-<build>.zip` | Soul Tune playbook. |
| `soulscreen` | `soulscreen.json` | zip and setup | Soul Tune when it installs SoulScreen. |
| `soulclip` | `soulclip.json` | zip | Soul Tune when it installs SoulClip. |
| `litelasso` | `litelasso.json` | zip | Leftover. Current Soul Tune installs LiteLasso in-app and does not read this release. |

Soul Tune feed fields: `schema`, `channel`, `version`, `build`, `commit`, `published`, `notes`, `signed`, `signer`, `setup.name`, `setup.url`, `setup.sha256`, `setup.size`. Companion feeds use `zip` (and SoulScreen also `setup`) with `name`, `size`, `sha256`, `url`.

Also check `feed/SoulTune-Setup.exe` against the free feed's size and SHA-256. That is the website download.

## Fail the audit when

- The named asset is missing, or the URL returns 404 (common after retention dropped a build a leftover feed still offers).
- Size or SHA-256 does not match the downloaded bytes.
- The feed URL points outside this repository's releases, except a paid feed that names the licence server.
- `schema` is not `1`.
- A feed still offers a build whose `build-<n>` release is gone.
- `update-free.json` and `feed/SoulTune-Setup.exe` disagree.

Note, without rewriting: unsigned free feed (`signed: false`), leftover public `update-paid.json`, leftover `litelasso`, GitHub Latest pointing at a companion release because Soul Tune sends used `--latest=false`.

## After the audit

Report tag, file, expected size and hash, actual size and hash, and who would read that feed. Leave assets as they are. If the numbers are wrong, the fix belongs in Soul-Tune or companion CI (`publisher-trace`), after someone asks.
