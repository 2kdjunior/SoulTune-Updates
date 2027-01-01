---
name: no-asset-rewrites
description: Keep SoulTune-Updates release assets and feeds unchanged. Use whenever working in this repo, touching GitHub Releases, cleaning leftover files, or asked to fix a feed. Do not delete or rewrite release assets unless asked. A rewritten feed can reach every installed copy.
---

# No asset rewrites

SoulTune-Updates holds the live installers and feeds that Soul Tune, the website, and companion installers download. Changing a release asset is a publish, not a local edit.

Do not delete or rewrite release assets unless the user asked for that exact change. That includes:

- `gh release upload --clobber`
- `gh release delete-asset`
- `gh release delete`
- replacing `update-free.json`, `update-paid.json`, or a companion `*.json` feed
- replacing `SoulTune-Setup.exe`, a `build-<n>` setup, or a companion zip or setup
- retagging, editing release notes as a way to swap files, or flipping Latest
- republishing from Soul-Tune or companion CI, which rewrites the same live feeds and installers

A bad or half-written feed can reach every installed copy that checks for updates. Soul Tune installs by itself, with administrator rights, after size and SHA-256 match the feed. Clobbering the setup and the hash together would make that check pass on the new file.

## Allowed work without being asked

- Read releases, download feeds, hash files (`feed-audit`), after the URL checks in that skill.
- Change files in this git tree when that is the task (skills, and README only when a skill needs a one-line pointer).
- Trace a bad publish to Soul-Tune or companion CI and report that publisher (`publisher-trace`). Do not fix, push, or republish from the publisher unless the user explicitly asks.

## When someone does ask

Confirm which tag and which file. Prefer sending a new build from the publisher so the feed, size, and SHA-256 stay one write. If a leftover file must go, name the tag and asset, wait for an explicit yes, and re-audit afterwards. Never delete a `build-<n>` setup a live feed still offers. Retention is the publisher's job (newest 10 Soul Tune builds, plus any build a feed still names; companions keep the newest 3 zips).

## Do not

- Treat leftover `update-paid.json`, leftover `litelasso`, or an unsigned feed as permission to delete them.
- "Fix" a hash mismatch by rewriting the JSON in this repo.
- Commit installers, zips, or feed JSON into git. The tree is only the README on `main`.
- Use `UPDATES_TOKEN` or any write token from this checkout.
- Republish because a trace found the publisher. Tracing is not a publish request.
