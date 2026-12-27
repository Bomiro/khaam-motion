# «موشن خام» — Khaam Motion v1.4.1

**An Arabic-first motion-graphics skill for Claude** — it turns Claude into a complete motion director: it writes the idea, designs the scenes, animates them, adds sound design and narration, and renders a ready-to-post **MP4** locally on your machine.

By Khaam (@khaam.hq), edited by Rashed Alhazmi (راشد الحازمي).

> **First time?** Open **[`START-HERE.md`](START-HERE.md)**, or give the whole folder to Claude and say **«ابدأ»** ("start"). It will guide you step by step.

---

## What it does — دورها

Khaam Motion is not a video editor and not an AI video generator. It is a **directing + production system** that an AI agent (Claude Code) follows to build motion graphics **as code**: scenes are drawn and animated programmatically (Canvas / Three.js), captured frame-by-frame with Playwright/Chromium, mixed with sound, and encoded with FFmpeg. Because every frame is deterministic code, timing, captions and sound cues stay perfectly in sync — and any frame can be re-rendered exactly.

Its role in a project:

1. **Director** — researches hooks, writes the script as an Audio | Visual table, plans style and sound.
2. **Motion designer** — kinetic typography, shapes, cards, charts, 3D scenes, explainer-reel components.
3. **Editor** — cuts and captions your own footage, adds overlays and transitions.
4. **Sound designer** — sources free SFX, generates narration, mixes to about −14 LUFS.
5. **QA + delivery** — contact sheets, sync/loudness checks, Arabic typography checklist, final full-resolution render.

## Features

- **Hook-first:** the first 3 seconds are built on a researched hook — it studies hooks in your niche and proposes 3 options (spoken line + on-screen text + 0–3 s motion); the animation serves the hook.
- **One complete preview:** you approve the plan once, and the first video you see already has motion + SFX + narration together. Three review gates only: plan → storyboard stills → complete preview.
- **Correct Arabic, always:** letters never break, true RTL layout, no letter-spacing, dots/descenders never clipped (`reference/arabic-typography.md` + `templates/render/lib/arabic.js`).
- **Arabic font catalog:** what each font looks like, when to use it, its licence — free (OFL) fonts download with one command, licence saved beside the files (`reference/arabic-fonts.md`, `scripts/get_fonts.py`).
- **Your own style first:** give it your references or brand identity and it builds and saves your style. 8 example looks are included for inspiration (`styles/`): ascii-terminal, editorial-explainer, ink-in-water, jazari-notebook, one-line, pixel-art, risograph, showreel.
- **Explainer-reel system:** script skeleton, persistent HUD, caption systems, transitions, comment-keyword end card, plus a ready component kit (phone, app window, task list, stamp, counters) in `reference/explainer-reel-system.md` + `templates/render/lib/kit.js`.
- **Free sound effects** from Openverse (CC0 / PDM / CC BY only, with provenance and attribution) — `reference/free-sfx-openverse.md`, `scripts/openverse_sfx.py`. Procedural SFX recipes are also included (`scripts/procedural_sfx.py`).
- **AI narration (optional):** ElevenLabs Eleven v4, word-timed so motion and captions sync to every word. Uses **your own** `ELEVENLABS_API_KEY` from the environment — never pasted in chat — and asks approval before every paid request.
- **Taste memory:** it remembers your style and preferences (`TASTE.md` per project + a cross-project taste file) so each new video starts from your approved look.
- **Footage editing:** trim, caption and enhance videos you already shot.

## How it works — خط الإنتاج

```
Idea / references
      │
      ▼
Gate A · Plan ── 3 hooks + script (Audio|Visual) + style + sound plan ── you approve
      │
      ▼
Gate B · Storyboard ── 3–6 rendered stills incl. hook frames
      │
      ▼
Build (one pass) ── narration locked → plan/beats.json (single timing source)
                    scenes animated as seeded, absolute-time code
                    SFX sourced (your library → Openverse → procedural → ElevenLabs)
                    frames captured with Playwright/Chromium → FFmpeg encode
                    internal QA: sheets, sync, loudness, Arabic checklist
      │
      ▼
Gate C · Complete preview (motion + sound, reduced scale)
      │
      ▼
Final ── same timeline re-rendered at full resolution → MP4
```

Key production rules: scene timing locks only on the final approved narration; word/event timings live in one file (`plan/beats.json`) so picture and sound move together; animation is absolute-time and seeded (no browser clocks), so renders are reproducible.

## Repository structure

| Path | What's inside |
|---|---|
| `SKILL.md` | The main skill instructions Claude loads (v1.4.1) |
| `START-HERE.md` | ابدأ هنا — install + first run, step by step (Arabic) |
| `reference/` | 22 guides: Arabic typography & fonts, hooks, visual design, explainer-reel system, voiceover, SFX (Openverse/ElevenLabs/local workflow), cinematic 3D toolkit, installation, portability, planning/tracking, asset hunting, recipes, inspiration, MCP setup… |
| `styles/` | Build-your-own-style template + 8 example looks for inspiration |
| `scripts/` | Tools: read-only preflight, font downloader, Openverse SFX, reference analysis, audio inventory/tagging, procedural SFX, ElevenLabs TTS/SFX helpers (consent-gated, offline plan by default), preview sheets |
| `templates/` | Deterministic Canvas/Playwright render starter (`render/` with `lib/arabic.js`, `lib/kit.js`, example scenes), `TASTE.md`, design board, SFX catalog schema |
| `config.example.json` | Optional per-project config (copy to `<project>/.khaam/config.json`) |
| `CHANGELOG.md` | Release history |
| `LICENSE.md` | Licence — free to use; the skill itself may not be republished or resold |

Your own assets (logo, fonts, styles, sounds, keys) live in **your project folder**, never inside the skill folder, so updating the skill never erases them.

## Requirements

| Thing | Required? | Notes |
|---|---|---|
| Paid Claude plan (Pro or higher) | ✅ | For **Claude Code**, which renders on your machine |
| Python 3.10+, Node 18+, FFmpeg | ✅ | Claude checks and installs what's missing, only with your permission |
| Playwright + Chromium | ✅ | For frame capture/rendering |
| ElevenLabs API key | Optional | AI narration + generated SFX, on your own account |

**Best results:** Opus 5.5 at max effort (`/model opus`, `/effort max`).

## Install & use

**Option 1 — Claude Code (recommended):**
1. Open the Claude desktop app → **Code** section.
2. Pick a folder for your videos.
3. Drag this folder (or its ZIP) into the chat and write **«ثبّت المهارة»** ("install the skill").
4. Claude copies it to the right place, runs the read-only preflight (`scripts/preflight.py`), and tells you what's missing. **It installs nothing without your permission.**

**Option 2 — Claude app (chat):** enable Code execution, upload the ZIP under **Customize ← Skills**, and activate it. Planning/script/style work there; rendering on your machine needs Option 1.

**Your first video (example prompt):**
```
Make me an 8-second vertical 9:16 motion video.
Text: "[your idea in one sentence]".
Style: [describe the feel and colours, or send a reference image/video].
Propose 3 hooks for the first 3 seconds, and show me 3 storyboard frames before rendering.
```
No style yet? Say **«اقترح لي ٣ اتجاهات»** ("propose 3 directions"). Explainer/tool reel? Say **«سوّ ريل شرح عن [الفكرة] بنظام ريل الشرح»**.

## Output examples — شنو كيطلع

- Vertical 9:16 Reels/Shorts with kinetic Arabic captions synced word-by-word to narration.
- Explainer reels (tools, lists, "how I made this") with HUD, component kit and comment-keyword end card.
- Animated cards, charts, counters, stamps, phone/app-window mockups.
- 3D scenes via the cinematic toolkit guide (Three.js / React Three Fiber).
- Edited footage: cuts + captions + motion overlays.

## Licence

See [`LICENSE.md`](LICENSE.md): free to use for personal, business and client videos; **the skill itself may not be republished or resold without written permission from Khaam.** Third-party fonts, sounds and tools keep their own licences; CC BY sounds must be credited.

---

## بالعربية

«موشن خام» مهارة تخلي Claude **مخرج موشن جرافيك** كامل: يكتب الفكرة، ويصمم، ويحرّك، ويضيف الصوت، ويطلّع لك فيديو MP4 جاهز — **عربي أولاً**. الهوك أولاً (أول ٣ ثواني مدروسة)، نصوص عربية صحيحة ما تتكسر، فهرس خطوط عربية برخص واضحة، ستايلك أنت أولاً مع 8 أمثلة للإلهام، نظام ريلز شرح جاهز، مؤثرات صوتية مجانية من Openverse، وصوت معلّق اختياري من ElevenLabs متزامن مع الحركة والكابشن. ابدأ من `START-HERE.md` أو قل لـ Claude: **«ابدأ»**.
