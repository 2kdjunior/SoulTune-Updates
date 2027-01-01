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
2. Download each JSON feed with `gh release download` from the known tags below, into a directory outside the repo. Schema is `1`. Do not take a feed URL from inside another feed. The leftover public `update-paid.json` is also on tag `feed`. The live Premium feed, when configured, is the documented paid licence host path `/v1/feed/paid`.
3. Read the file URL, name, size, and SHA-256 from that JSON. Do not download the named file yet.
4. Classify the feed first: free Soul Tune, leftover or live paid Soul Tune, or companion. Then allow the download only when that URL is allowed **for that feed kind**. A free or companion feed whose URL is the licence host must fail. Reject every other URL, including `file:`, `http:`, localhost, and private addresses.
5. After the name checks below, download the allowed file to a directory outside the repo, never the current directory. Hash it. Compare byte size and SHA-256 to the feed. Also compare GitHub's asset `size` when the API reports it.

## Allowed download URLs

A feed-supplied URL may be fetched only after it passes this check. Parse it. Do not pass the raw feed string to a shell as a command option.

Allowed by feed kind:

- Free feed `update-free.json`, website setup, `build-<n>` setups, and companion feeds (`soul-panel`, `soul-tools`, `soulscreen`, `soulclip`, leftover `litelasso`): only `https://github.com/2kdjunior/SoulTune-Updates/releases/download/<tag>/<file>`. The licence host is not allowed.
- Paid feed or paid setup only: the same GitHub Releases URL, **or** `https://soultune-licence.soultweaks010.workers.dev` with path `/v1/feed/paid` (paid feed) or `/v1/download/<setup>` (paid setup). Use the licence host only when the feed being audited is a paid feed or paid setup that names that host.

Reject and do not fetch when any of these is true:

- scheme is not `https`
- the feed is free or companion, and the host is `soultune-licence.soultweaks010.workers.dev`
- host is not exactly `github.com`, except a paid feed or paid setup on `soultune-licence.soultweaks010.workers.dev`
- GitHub path is not `/2kdjunior/SoulTune-Updates/releases/download/<one-tag>/<one-file>`
- URL uses `file:`, `http:`, a custom scheme, userinfo, or a non-default port
- host is `localhost`, `127.0.0.1`, `::1`, or a private, link-local, or metadata address (`10/8`, `172.16/12`, `192.168/16`, `169.254/16`, `fc00::/7`)
- the string starts with `-`, contains whitespace, or is otherwise not a single URL
- the response status is 300–399, even if `curl` exits 0

Do not follow redirects. Stop on any 3xx before treating a download as the file. Do not fetch `file`, localhost, or private addresses. Download GitHub assets with `gh release download` after the tag and file-name checks below, so the feed URL is never passed to `curl`. GitHub `releases/download` URLs redirect to another host; do not follow that redirect. If `curl` is required for a paid URL on the documented licence host, put the already-validated URL after `--`, allow only `https`, and fail unless the status is exactly 200.

## Literal tag and file name before `gh`

`gh release download -p` is a glob. A tag or file name that starts with `-` can be read as a flag. After the URL check, take the tag and file name from the validated GitHub path, or from the known tag list for the feed JSON itself. Pass them to `gh` only when all of these are true:

- one tag segment and one file segment; no extra `/`, `\`, `.` path, or `..`
- tag matches exactly one of: `feed`, `build-<digits>`, `soul-panel`, `soul-tools`, `soulscreen`, `soulclip`, `litelasso`
- file name is a literal name: letters, digits, `.`, `_`, and `-` only; no `*`, `?`, `[`, `]`, or other glob characters
- neither the tag nor the file name starts with `-`
- the file name equals the feed's `setup.name` or `zip.name` (or the known feed JSON name)

If any check fails, stop. Do not call `gh release download`.

Always pass `-D` to a directory outside the repo, such as `/tmp/soultune-audit`. Never omit `-D`. `gh` writes to the current directory by default, which can drop a live installer into the git checkout.

Live URLs (constructed here, not taken from a feed):

- Free feed: `https://github.com/2kdjunior/SoulTune-Updates/releases/download/feed/update-free.json`
- Website setup: `https://github.com/2kdjunior/SoulTune-Updates/releases/download/feed/SoulTune-Setup.exe`
- Build setups: `https://github.com/2kdjunior/SoulTune-Updates/releases/download/build-<n>/SoulTune-Setup-<version>.exe`
- Companion feeds sit on their own tags (`soul-panel`, `soul-tools`, `soulscreen`, `soulclip`, leftover `litelasso`).
- Paid feed, when Premium is configured: `https://soultune-licence.soultweaks010.workers.dev/v1/feed/paid` (token required). Not valid for a free or companion feed.

Example check:

```bash
AUDIT_DIR=/tmp/soultune-audit
mkdir -p "$AUDIT_DIR"
# Known tag and file name, not a URL copied from JSON. -D is required.
gh release download feed -R 2kdjunior/SoulTune-Updates \
  -p update-free.json -D "$AUDIT_DIR" --clobber

# After validating setup.url for this feed kind, and after the literal
# tag and file-name checks, download by that tag and name. Do not curl setup.url.
gh release download build-2110 -R 2kdjunior/SoulTune-Updates \
  -p SoulTune-Setup-6.0.exe -D "$AUDIT_DIR" --clobber
stat -c %s "$AUDIT_DIR/SoulTune-Setup-6.0.exe"
sha256sum "$AUDIT_DIR/SoulTune-Setup-6.0.exe"
```

Never pass a feed-supplied URL to `curl`, and never add `-L`. For a **paid** URL that passed the licence-host check:

```bash
AUDIT_DIR=/tmp/soultune-audit
mkdir -p "$AUDIT_DIR"
code=$(curl --proto '=https' --max-redirs 0 -sS \
  -o "$AUDIT_DIR/paid-setup.exe" -w '%{http_code}' -- \
  'https://soultune-licence.soultweaks010.workers.dev/v1/download/SoulTune-Setup-6.0.exe')
test "$code" = 200
```

`curl -f` fails only on status 400 or higher, so a 3xx can be saved and exit 0. Require HTTP 200. A 3xx, a different host, a free or companion feed on the licence host, or a failed name check means stop and report. Do not fetch the redirected location. Do not hash a redirect body.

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

Also check `feed/SoulTune-Setup.exe` against the free feed's size and SHA-256. That is the website download. Download that website file with:

```bash
gh release download feed -R 2kdjunior/SoulTune-Updates \
  -p SoulTune-Setup.exe -D /tmp/soultune-audit --clobber
```

Do not download it from a URL inside the feed, and do not omit `-D`.

## Fail the audit when

- The named asset is missing, or the URL returns 404 (common after retention dropped a build a leftover feed still offers).
- Size or SHA-256 does not match the downloaded bytes.
- The download returned a 3xx, or any status other than 200 for a paid `curl`.
- A free or companion feed URL is not an allowed `https` GitHub Releases URL for this repository.
- A paid feed or paid setup URL is neither that GitHub Releases URL nor the documented paid licence host.
- A free or companion feed names the licence host.
- The tag or file name is not one literal segment, starts with `-`, or contains a path or glob character.
- `schema` is not `1`.
- A feed still offers a build whose `build-<n>` release is gone.
- `update-free.json` and `feed/SoulTune-Setup.exe` disagree.

Note, without rewriting: unsigned free feed (`signed: false`), leftover public `update-paid.json`, leftover `litelasso`. GitHub Latest on a companion release is that companion publisher's default for a newly published release, not proof that Soul Tune send's `--latest=false` was wrong.

## After the audit

Report tag, file, expected size and hash, actual size and hash, and who would read that feed. Leave assets as they are. If the numbers are wrong, report the publisher from `publisher-trace`. Do not republish unless the user explicitly asks.
