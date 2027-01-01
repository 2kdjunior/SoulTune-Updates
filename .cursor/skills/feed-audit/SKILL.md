---
name: feed-audit
description: Audit SoulTune-Updates GitHub Releases against their JSON feeds. Use when checking a feed, a setup or zip, size, SHA-256, a missing asset, leftover files, or whether an installed copy would accept a download. The git tree is only the README; real content is GitHub Releases. A bad feed reaches installed copies.
---

# Feed audit

SoulTune-Updates (`2kdjunior/SoulTune-Updates`) is a public host. On `main` the git tree is only `README.md`. Installers, zips, and JSON feeds live on GitHub Releases.

A feed is what installed copies read. Soul Tune checks a download's **size** and **SHA-256** against that JSON before it installs anything. A mismatch, a missing file, or a feed that points at the wrong build can reach every installed copy that opens after the change. Website download of `feed/SoulTune-Setup.exe` is the same public file.

This skill is read-only. Do not upload, clobber, or delete assets. Follow `no-asset-rewrites`. If a publish is wrong, follow `publisher-trace`, report the publisher, and stop. Republish only after the user explicitly asks.

## Where to look

1. List releases and tags on `2kdjunior/SoulTune-Updates`. Do not treat `git ls-files` as the inventory.
2. Download each JSON feed with `gh release download` from the known tags below. Schema is `1`. Do not take a feed URL from inside another feed.
3. Read the file URL, name, size, and SHA-256 from that JSON. Do not download the named file yet.
4. Allow the download only when that URL is an `https` GitHub Releases URL for `2kdjunior/SoulTune-Updates`, or the documented paid licence host. Reject every other URL, including `file:`, `http:`, localhost, and private addresses.
5. Download the allowed file to a temp directory outside git. Hash it. Compare byte size and SHA-256 to the feed. Also compare GitHub's asset `size` when the API reports it.

## Allowed download URLs

A feed-supplied URL may be fetched only after it passes this check. Parse it. Do not pass the raw feed string to a shell as a command option.

Allowed:

- `https://github.com/2kdjunior/SoulTune-Updates/releases/download/<tag>/<file>`
- Documented paid licence host: `https://soultune-licence.soultweaks010.workers.dev` with path `/v1/download/<setup>` or `/v1/feed/paid`. Use this host only for a paid feed or paid setup that names it.

Reject and do not fetch when any of these is true:

- scheme is not `https`
- host is not exactly `github.com` or `soultune-licence.soultweaks010.workers.dev`
- GitHub path is not `/2kdjunior/SoulTune-Updates/releases/download/...`
- URL uses `file:`, `http:`, a custom scheme, userinfo, or a non-default port
- host is `localhost`, `127.0.0.1`, `::1`, or a private, link-local, or metadata address (`10/8`, `172.16/12`, `192.168/16`, `169.254/16`, `fc00::/7`)
- the string starts with `-`, contains whitespace, or is otherwise not a single URL

Do not follow redirects to another host. Do not fetch `file`, localhost, or private addresses. Download GitHub assets with `gh release download` for a validated tag and file name, so the feed URL is never passed to `curl`. GitHub `releases/download` URLs redirect to another host; do not follow that redirect. If `curl` is required for the documented paid licence host, put the already-validated URL after `--`, refuse redirects, and allow only `https`.

Live URLs (constructed here, not taken from a feed):

- Free feed: `https://github.com/2kdjunior/SoulTune-Updates/releases/download/feed/update-free.json`
- Website setup: `https://github.com/2kdjunior/SoulTune-Updates/releases/download/feed/SoulTune-Setup.exe`
- Build setups: `https://github.com/2kdjunior/SoulTune-Updates/releases/download/build-<n>/SoulTune-Setup-<version>.exe`
- Companion feeds sit on their own tags (`soul-panel`, `soul-tools`, `soulscreen`, `soulclip`, leftover `litelasso`).
- Paid feed, when Premium is configured: `https://soultune-licence.soultweaks010.workers.dev/v1/feed/paid` (token required).

Example check:

```bash
mkdir -p /tmp/soultune-audit
# Known tag and file name, not a URL copied from JSON
gh release download feed -R 2kdjunior/SoulTune-Updates \
  -p update-free.json -D /tmp/soultune-audit --clobber

# After validating setup.url as an https GitHub Releases URL for this repo,
# download by that URL's tag and file name. Do not curl setup.url.
gh release download build-2110 -R 2kdjunior/SoulTune-Updates \
  -p SoulTune-Setup-6.0.exe -D /tmp/soultune-audit --clobber
stat -c %s /tmp/soultune-audit/SoulTune-Setup-6.0.exe
sha256sum /tmp/soultune-audit/SoulTune-Setup-6.0.exe
```

Never pass a feed-supplied URL to `curl`, and never add `-L`. For a paid URL that passed the licence-host check:

```bash
curl --proto '=https' --max-redirs 0 -fsS -o /tmp/soultune-audit/paid-setup.exe -- \
  'https://soultune-licence.soultweaks010.workers.dev/v1/download/SoulTune-Setup-6.0.exe'
```

Use that `curl` form only after the URL is the documented paid host. A redirect, a different host, or a failed check means stop and report. Do not fetch the redirected location.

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

Also check `feed/SoulTune-Setup.exe` against the free feed's size and SHA-256. That is the website download. Download that website file with `gh release download feed -p SoulTune-Setup.exe`, not from a URL inside the feed.

## Fail the audit when

- The named asset is missing, or the URL returns 404 (common after retention dropped a build a leftover feed still offers).
- Size or SHA-256 does not match the downloaded bytes.
- The feed URL is not an allowed `https` GitHub Releases URL for this repository, and is not the documented paid licence host.
- `schema` is not `1`.
- A feed still offers a build whose `build-<n>` release is gone.
- `update-free.json` and `feed/SoulTune-Setup.exe` disagree.

Note, without rewriting: unsigned free feed (`signed: false`), leftover public `update-paid.json`, leftover `litelasso`. GitHub Latest on a companion release is that companion publisher's default for a newly published release, not proof that Soul Tune send's `--latest=false` was wrong.

## After the audit

Report tag, file, expected size and hash, actual size and hash, and who would read that feed. Leave assets as they are. If the numbers are wrong, report the publisher from `publisher-trace`. Do not republish unless the user explicitly asks.
