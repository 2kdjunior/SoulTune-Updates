# SoulTune-Updates

Public release host for Soul Tune and the companion programs it installs. The git tree is this README. Every installer, feed, and zip lives on a GitHub Release.

Soul Tune’s source repository is private. Installed copies and [soultune.cc](https://soultune.cc) download from the URLs below. The app reads explicit download URLs. GitHub currently marks `soulscreen` as Latest because later Soul Tune sends were published with that flag off.

Checked 2 January 2027 (AEST). The feed files are the live offer; the versions in this README are that day’s snapshot.

## Download Soul Tune

Website and first install:

https://github.com/2kdjunior/SoulTune-Updates/releases/download/feed/SoulTune-Setup.exe

**Send update to users** writes that fixed name whenever it publishes the free feed, so the site link stays the same. On 2 January 2027 that file was the same setup as `build-2110/SoulTune-Setup-6.0.exe` (39,311,251 bytes, SHA-256 `f2f442408b326fd31eb6180f2c4ac75024036f3b5ac53bf9c3880b6b48eeb145`).

## Which Soul Tune update a copy reads

A frozen Windows copy checks for an update when it opens. A run from source skips the check. An offer is newer when its version is higher, or when the version matches and the build is higher.

| Copy | Feed it reads |
|---|---|
| Free, or a build with no licence server | [update-free.json](https://github.com/2kdjunior/SoulTune-Updates/releases/download/feed/update-free.json) |
| Premium, and the build has a licence server | `{licence server}/v1/feed/paid`, with the account token. If that read fails, the copy falls back to the free feed. |
| Premium-only setup | `{licence server}/v1/download/…` |

The free feed must name a setup under `https://github.com/2kdjunior/SoulTune-Updates/releases/download/`. The app checks size and SHA-256. A copy built with `UPDATE_PUBLIC_KEY` also requires a valid Ed25519 `sig` on the feed. A code-signed copy also requires the same Authenticode signer.

### Free feed on 2 January 2027

Release `feed`, file `update-free.json`:

- schema 1, channel `free`
- Soul Tune **6.0**, build **2110**
- commit `d61af92987c05bad6df5c0995a28d30a2e5efc09`
- published 23 December 2026, 12:58 AM AEST
- `signed`: false, no `sig`
- setup `https://github.com/2kdjunior/SoulTune-Updates/releases/download/build-2110/SoulTune-Setup-6.0.exe`

Each sent build also has its own release, `build-<number>`, holding `SoulTune-Setup-<version>.exe`. The newest 10 of those releases are kept, plus any build a feed still names. On this date the kept builds were 2110, 2048, 2030, 1977, 1973, 1669, 1660, 1645, 1619, and 1593.

Sending is a manual **Send update to users** run from the private Soul Tune repository. Users receive a build after that send publishes it here.

### Public `update-paid.json` is leftover

[update-paid.json](https://github.com/2kdjunior/SoulTune-Updates/releases/download/feed/update-paid.json) is still on the `feed` release. On 2 January 2027 it offered Soul Tune **4.0**, build **1316**, published 29 October 2026, 9:07 PM AEST, and pointed at `build-1316/SoulTune-Setup-4.0.exe`. That setup returns HTTP 404 because retention already removed the build.

With the licence server and Cloudflare credentials set, **Send update to users** writes the paid feed to the licence server’s R2 bucket. Premium copies with a licence server read `{licence server}/v1/feed/paid`. An unauthenticated request to the live licence server’s `/v1/feed/paid` returns HTTP 401 `premium_only`. A copy that asks for channel `paid` in a build with no licence server still opens this public `update-paid.json`. The leftover file remains on the `feed` release.

## Companion programs

Soul Tune installs these from this repository. Each feed is `{tag}/{tag}.json` and names a zip on the same release. Soul Tune checks the zip’s size and SHA-256 against the feed.

| Program | Release | Feed | Offer on 2 January 2027 | How Soul Tune uses it |
|---|---|---|---|---|
| Soul Panel | `soul-panel` | [soul-panel.json](https://github.com/2kdjunior/SoulTune-Updates/releases/download/soul-panel/soul-panel.json) | 0.8.0 build 59, commit `e27289e0`, zip `SoulPanel-0.8.0-59.zip` | Reads the feed when installing or updating Soul Panel. A newer published copy replaces the copy built into that Soul Tune. Offline, the built-in copy is used. |
| Soul Tools | `soul-tools` | [soul-tools.json](https://github.com/2kdjunior/SoulTune-Updates/releases/download/soul-tools/soul-tools.json) | 0.5.0 build 10, commit `6921e34c`, zip `SoulTools-0.5.0-10.zip` | Install downloads the published zip. |
| SoulScreen | `soulscreen` | [soulscreen.json](https://github.com/2kdjunior/SoulTune-Updates/releases/download/soulscreen/soulscreen.json) | 0.1.0 build 201, commit `9ca07968`, zip `SoulScreen-0.1.0-201.zip` | Uses the feed when the published commit is newer, or when the build has no bundled copy. The release also holds a setup exe. |
| SoulClip | `soulclip` | [soulclip.json](https://github.com/2kdjunior/SoulTune-Updates/releases/download/soulclip/soulclip.json) | 0.1.0 build 201, commit `9ca07968`, zip `SoulClip-0.1.0-201.zip` | Never built in. Every install downloads the published zip. |

SoulScreen and SoulClip are both published from Soul-Screen. Soul Panel and Soul Tools publish from their own repositories. Soul Tune’s Windows build can also publish Soul Panel.

### LiteLasso

LiteLasso is game optimisation inside the Soul Tune service. Current Soul Tune installs it from the app itself and removes a leftover standalone LiteLasso.

Release `litelasso` is still public from the earlier download path. On 2 January 2027 its feed offered 0.8.0 build 43, commit `dface044`, zip `LiteLasso-0.8.0-43.zip`. Current Soul Tune reads the in-app service for LiteLasso and leaves this release unread.

## Signing on this date

The live free feed has `signed: false` and no `sig`. The companion feeds on this repository carry no signature field. Soul Tune’s Windows build currently has `CODE_SIGNING` set to `off`. A copy built with `UPDATE_PUBLIC_KEY` refuses a free-feed update that has no trusted signature. A copy built without that key accepts the unsigned free feed.

## Publishing

Publishing, retention, and cleanup run from the private Soul Tune workflows and from the companion repositories. This repository has no workflow of its own. A file left on a release is the current channel only when its feed still names a download that answers.
