---
name: publisher-trace
description: Trace a bad SoulTune-Updates publish to Soul-Tune or companion CI and report that publisher. Use when a feed, setup, zip, size, SHA-256, Latest flag, or missing asset is wrong. This repo has no application source and no publish workflow. Do not republish unless the user explicitly asks.
---

# Publisher trace

Bad publishes come from Soul-Tune or companion CI. SoulTune-Updates has no workflows and no application source. Publishers write here with `UPDATES_TOKEN` (Contents: read and write on `2kdjunior/SoulTune-Updates`). If `UPDATES_TOKEN` is missing, companion publish steps warn and skip; Soul Tune send fails.

Do not rewrite assets here to paper over a bad publish (`no-asset-rewrites`). Audit first (`feed-audit`). Then open the publisher repo and its workflow run, and report what you found. Do not edit the publisher, push a fix, or publish again unless the user explicitly asks. A republish rewrites live feeds and installers that installed copies read.

## Map a release to its publisher

| What landed here | Publisher | Workflow |
| --- | --- | --- |
| `feed` (`update-free.json`, website `SoulTune-Setup.exe`) and `build-<n>` | Soul-Tune (private) | `.github/workflows/send-update.yml` after a Windows build. Maintainer runs **Send update to users**. `AUTO_SEND_UPDATES=true` can send every passing master build. Feed JSON is written by `tools/make_update_feed.py`. |
| Paid-only Premium feed and paid setup | Soul-Tune send, then the licence server R2 bucket | Same send workflow. Paid-only setups stay off this public repo when Premium is configured. |
| `soul-panel` | Soul-Tune master build **and** Soul-Panel CI | Soul-Tune `windows-build.yml` publishes the copy in `tools/soul-panel`. Soul-Panel `.github/workflows/ci.yml` publishes each `main` build when `UPDATES_TOKEN` is set. The newer feed wins. |
| `soul-tools` | soul-tools CI (`2kdjunior/Soul-Tools`) | `.github/workflows/build.yml` |
| `soulscreen` and `soulclip` | soul-screen CI (`2kdjunior/Soul-Screen`) | `.github/workflows/ci.yml` on the default branch |
| `litelasso` | Light-Lasso CI | `.github/workflows/build.yml` job `publish-for-soul-tune`. Current Soul Tune does not read this feed. |

Network-tuner, Ram-Tuner, Soul-OC, Timer-res, Keyboard-firmware-flash, PCB-emulator, soul-browser, and Vault do not publish here.

## Trace steps

1. Record the tag, feed JSON, named file, size, SHA-256, `commit`, `build`, and `published`.
2. Find which table row owns that tag.
3. In the publisher repo, open the workflow run whose commit or build number matches the feed. Read the publish step log (`UPDATES_TOKEN`, upload order, retention).
4. Check sibling publishers that share a tag (`soul-panel` has two).
5. Report the publisher, the workflow run, and the likely cause. Stop there.
6. Change the publisher or republish only after the user explicitly asks. Then re-audit this host. Do not hand-edit the release.

## Publisher contracts worth checking

- Files go up first, then the feed. A feed must not name a file that is not there yet.
- Companion publishers skip when the current feed's `commit_date` is newer.
- Soul Tune send keeps the newest 10 `build-<n>` releases, plus any build a feed still offers. Companions keep the newest 3 zips (SoulScreen also 3 setups).
- A newly published GitHub release becomes Latest by default. Soul Tune send creates `feed` and `build-<n>` with `--latest=false`. If GitHub Latest is a companion release, that is the companion publisher's default for a newly published release, not proof that Soul Tune's `--latest=false` was wrong. Do not change Soul Tune's flag to chase Latest.
- Send refuses a feed signed copies would reject: missing `UPDATE_SIGNING_KEY`, key mismatch with `UPDATE_PUBLIC_KEY`, or an unsigned build after a signed one.
- Tool feeds are not signed the same way. They rely on size, SHA-256, and (when code signing is on) the same signer.

## If the feed changed outside those workflows

Soul-Tune docs treat a `feed` release that **Send update to users** did not write as a token problem: inspect `feed` and report it. Renewing `UPDATES_TOKEN` or sending the update again from Soul-Tune happens only after the user explicitly asks.
