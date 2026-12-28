<h1 align="center">🗺️ Roadmap</h1>

<p align="center">
  <em>From a published set of persona covers to a checked, documented public asset repo.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/now-Public_release-F59E0B?style=for-the-badge" alt="Now: Public release">
  <img src="https://img.shields.io/badge/stage-public__since__2026--11--07-2ea44f?style=for-the-badge" alt="Stage: public since 2026-11-07">
  <a href="../README.md"><img src="https://img.shields.io/badge/↩-readme-6B7280?style=for-the-badge" alt="Back to the README"></a>
</p>

---

Worked by hand. **Every item above `## After public release` is a go-live gate.** Ticking an
item adds its line to the [changelog](CHANGELOG.md) and updates any doc it made stale, in the
same commit.

Markers: `- [ ]` open, `- [-]` claimed by a run in progress, `- [x]` done, `- [!]` blocked
(the reason follows on the line). `small` marks an item a check verifies; `🔒 Needs owner`
marks one only the owner can do.

> [!NOTE]
> **Where we are, 2026-12-28.** The repo is public and the covers are served by GitHub Pages.
> What's left is the release checklist and the two covers in
> [#4](https://github.com/ai-automation-tools/roundtable-personas/pull/4).

## 🔨 Phase 1: Publish the covers (done 2026-11-27)

- [x] Initial covers from the retired Persona Registry — done 2026-11-07: 101 covers in `covers/` (commit 70fe983)
- [x] `add_cover.py` turns any image into `covers/<slug>.webp` (slug rule, at most 720px wide, WebP 80) — done 2026-11-07: `add_cover.py`
- [x] GitHub Pages publishes every push to `main` — done 2026-11-07: `.github/workflows/pages.yml`
- [x] Backfill the remaining podcast persona covers — done 2026-11-16: [#1](https://github.com/ai-automation-tools/roundtable-personas/pull/1)
- [x] `AGENTS.md` for any agent CLI — done 2026-11-27: [#2](https://github.com/ai-automation-tools/roundtable-personas/pull/2)

## 🚦 Public release

- [ ] `small` Covers for `margaret-thatcher` and `legacy-lenny` published: both URLs return 200 ([#4](https://github.com/ai-automation-tools/roundtable-personas/pull/4))
- [ ] CI green on push and PR: a check fails when a file in `covers/` isn't a WebP at most 720px wide with a valid persona slug as its name
- [ ] `small` README verified against the code from a clean clone, with its URL pattern showing the address Pages serves (`ai-automation-tools.github.io` now redirects to `ai-automation-tools.dev`)
- [ ] `SECURITY.md`, and a full-history secret scan that comes back clean
- [ ] Licence and reuse terms for the cover art and script chosen, and `LICENSE` added 🔒 Needs owner
- [x] Live at its URL — done 2026-12-28: `https://ai-automation-tools.dev/roundtable-personas/covers/linus-torvalds.webp` returns 200

## After public release

Nothing below blocks go-live.

### 🔭 Later

- [ ] `small` Every persona in Roundtable's `personas` table that should have a cover has one: list the slugs without a `covers/<slug>.webp` and add them with `add_cover.py`

---

<p align="center">
  <a href="../README.md">← README</a> ·
  <a href="CHANGELOG.md">Changelog →</a>
</p>
