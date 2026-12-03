<p align="center"><a href="README.md">中文</a> · <strong>English</strong></p>

<div align="center">
<h1><img src="icon.svg" width="88" alt="Pre-PPT"><br>Pre-PPT · DSH</h1>

  <p><strong>Evidence first. Then the slide.</strong> A DeepSeek Harness PPTX plugin that keeps the full PPT Maker engine and replaces the content method, taste and change discipline with the author’s own.</p>
  <p>The deliverable is a locally built .pptx — every text run, shape and chart stays editable in PowerPoint.</p>

  <p>
    <a href="https://github.com/deepseek-ai/dsh"><img src="https://img.shields.io/badge/DSH-DeepSeek%20Harness-4D6BFE" alt="DSH"></a>
    <img src="https://img.shields.io/badge/version-1.0.0-7A1306" alt="Version">
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-1C1813" alt="License"></a>
    <a href="https://github.com/OMSociety/dsh-ppt-maker"><img src="https://img.shields.io/badge/fork%20of-dsh--ppt--maker-663C02" alt="Fork"></a>
  </p>
</div>

## What it is

A companion **HTML-deck** skill lives at [turtojian520/pre-ppt](https://github.com/turtojian520/pre-ppt) (live demo: https://turtojian520.github.io/pre-ppt/examples/critical-thinking-demo/). This repo is its **PPTX port**.

**Pre-PPT** is a customized fork of [DSH PPT Maker](https://github.com/OMSociety/dsh-ppt-maker). The PPTX engine is preserved; the content method and the taste are replaced.

- **Pre** — source audit, evidence grading, a one-sentence claim, narrative arc, three-direction gate. No slides before `research.md` + `claims.csv`.
- **PPT** — twelve `ppt_*` tools write a PPTD project, `ppt_render` rasterizes the real .pptx for visual review, `ppt_check` blocks overflow/contrast/structure issues, `ppt_export` embeds fonts and validates the package.

The engine is unchanged: PPTD, native charts/tables, 177 preset shapes, SVG pages compiled to native shapes, import of existing .pptx, surgical `ppt_patch`, font embedding, QA gate, read-back validation, right-sidebar workbench.

## What changed

| | Upstream | This fork |
|---|---|---|
| Core engine | Full | **Preserved** |
| Skill spine | Make + review slides | **Evidence first**: preflight dossier, evidence grades, claim ledger, counter-arguments |
| Default design | 30 generic systems, no default | **Three author systems**: `editorial/museum-paper` (default), `obsidian-gold`, `bordeaux-paper` |
| Copy | Specific language | **Hard de-AI rules**: no “not X but Y”, prompt colons, em-dashes, decorative quotes, identical parallel blocks |
| QA | Rule check + look | Rule check + quantified targets + **three worst fixes per round** |
| Changes | Optimistic lock + history | Plus **scope contract, snapshots, rollback, page-range proof** |
| Delivery | PPTX / PDF | Plus **rehearsal**: presenter view, extended display, offline, PDF backup |

The upstream 30 design systems remain available; they are simply not the default.

## Install

This branch is not published to npm yet. Stop DSH first, then use the GitHub branch or a local checkout.

```bash
# the fork's default branch is pre-ppt-dsh
dsh plugin --profile <profile> add "github:turtojian520/dsh-ppt-maker"
# or pin the branch explicitly
dsh plugin --profile <profile> add "github:turtojian520/dsh-ppt-maker#pre-ppt-dsh"
```

or:

```bash
git clone -b pre-ppt-dsh https://github.com/turtojian520/dsh-ppt-maker.git
dsh plugin --profile <profile> add "/absolute/path/dsh-ppt-maker"
```

Refresh the browser after install; the right-sidebar workbench is loaded with the page.

## Design systems

- **`museum-paper`** (default): museum archive paper `#EEE9DF`, ink `#110E0B`, deep vermilion `#7A1306`, antique gold `#663C02`; all-serif Chinese, title 900 / body 700, 24px body floor, newspaper masthead.
- **`obsidian-gold`**: obsidian `#131210`, warm ivory `#F5F1E8`, gold `#EBB956` — launches, night stages.
- **`bordeaux-paper`**: bordeaux `#23100E`, warm white, gold — 6–10 page manifestos only.

```text
ppt_create(dir, title, designSystem="editorial", theme="museum-paper")
```

If neither is given, `ppt_create` writes `editorial/museum-paper`. If only a family is given, upstream behavior is kept (no theme table).

## Workflow

```text
0 triage → 1 brief → 2 preflight → 3 story → 4 three directions → 5 build (PPTD)
→ 6 render + look → fix the three worst → 7 check + de-AI copy → 8 rehearse/export
```

Gates: `brief.md`, `research.md`, `claims.csv`, `story.md`, `direction-approved.md`, `polish-log.md`, `rehearsal.md`.

Quantified targets: 0 AA failures; min contrast ≥7:1; average ≥11:1; 0 visible text under weight 600; 0 body text under 24px; 0 overflows; 0 consecutive same backgrounds; ≤2 `hot` pages; 0 A-level AI-tone hits.

## Tools

`ppt_themes`, `ppt_create`, `ppt_edit`, `ppt_undo`, `ppt_redo`, `ppt_svg`, `ppt_render`, `ppt_check`, `ppt_export`, `ppt_import`, `ppt_patch`, `ppt_open` — see [`skills/ppt-maker/SKILL.md`](skills/ppt-maker/SKILL.md) and [`docs/pptd-spec.md`](docs/pptd-spec.md).

## Development

```bash
npm ci --cache /tmp/npm-cache-preppt
npm run typecheck
npm run build
npm run check:mounts
npm run check:pack
NODE_OPTIONS=--max-old-space-size=12288 npx vitest run --no-file-parallelism
```

## Credits & license

Engine and workbench: [OMSociety/dsh-ppt-maker](https://github.com/OMSociety/dsh-ppt-maker), MIT. This fork keeps the MIT license and copyright notices; new content is MIT as well. Fonts: `Noto Serif SC` (SIL OFL) with system serif fallbacks. See [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
