---
name: project-report
description: Generate interactive, single-file HTML project reports from a project idea, description, documents or codebase. Twelve views can be combined into one tabbed page: system architecture, roadmap, cost and scaling, tech stack decisions (ADR), API endpoints, data model, security threat model, risks and tech debt, MVP scope, success metrics, deploy/CI-CD pipeline, or a full report. Use when the user asks for any of these as an HTML page or report, invokes /project-report with view names (e.g. "/project-report system cost"), or wants to add a view to an existing report made with this skill.
---
# Project Report

Turn a project into a clean, self-contained, interactive HTML report. One view gives a focused page; several views give one page with tabs.

## Choosing views

The user picks views by name, either as arguments (`/project-report system roadmap cost`) or in plain words ("make a cost and security report for this repo"). Accept the English names, the aliases and the Turkish names below. `full` means every view that is relevant to the project; skip a view only when there is truly nothing to say for it (for example `api` for a project with no API), and mention what you skipped.

| View | Aliases | Turkish | Layout (classes from `references/template.html`) |
|---|---|---|---|
| `system` | architecture | Sistem mimarisi | Left-to-right flow (`.flow` `.blk` `.arr`); stacked lanes (`.sysd` `.lane` `.row` `.conn`) with numbered badges (`.n`); step list (`ol.path`); service table (`table.cmp`); optional rejected options (`.gone`) |
| `roadmap` | road-map | Yol haritası | Vertical timeline (`section` `.dot` `.sec-head` `.theme`) with `.done` / `.focus` states; cards (`.card`, `.card.big`, `.tag`, hidden `ul` revealed on hover or focus); a "done when" line (`.goal`) per phase |
| `cost` | costs, scaling | Maliyet ve ölçeklenme | Summary `.hero`; fixed vs variable `.tile`s in `.grid2`; scale-tier table (`table.cmp.plain`); cost rules (`ol.rules`) |
| `stack` | tech-stack | Teknoloji yığını | Category `.tile`s; ADR table (`table.cmp`): component, choice, why, rejected alternative |
| `api` | endpoints | Veri akışı ve uç noktalar | Auth and transport summary (`.hero`); endpoint table (`table.cmp`): method + path, purpose, auth, payload / response |
| `data-model` | data, schema | Veri modeli | Storage lanes (`.sysd` `.lane`): database, cache, object storage; entity `.tile`s with key fields and relations |
| `security` | threats | Güvenlik ve tehdit modeli | Attack surface `.tile`s; threat / impact / mitigation table (`table.cmp`); principles (`ol.rules`); compliance or store policy limits (`.limits`) |
| `risks` | tech-debt | Teknik borç ve darboğazlar | Top risks as `.cards` with `.card.big`; bottleneck / mitigation table; fallback plans (`.limits`) |
| `mvp` | scope, overview | Kapsam ve sınırlar | Core value `.hero`; why-now `.tile`s; in-scope vs later (`table.cmp`); principles (`ol.rules`); accepted trade-offs (`.limits`) |
| `metrics` | kpi | Başarı ölçütleri | KPI `.tile`s; target thresholds table; feedback or growth loop (`.loop` `.chip`) |
| `deploy` | ci-cd, release | Yayın ve CI/CD | Pipeline flow (`.flow` `.blk` `.arr`); environment and rollback rules (`ol.rules`); release cadence table |
| `full` | all | Tam rapor | All relevant views above as tabs |

## Steps

1. **Read the template.** Before writing any HTML, read `references/template.html` from this skill's folder in full, with whatever file-reading tool the environment provides. Its top comment maps components to views. Keep its CSS custom properties, type scale, breakpoints, tab script, `@media print` and `prefers-reduced-motion` rules unchanged, so every report looks the same. The template's "Loopbook" content is a fictional example of how components are used: never reuse its facts, numbers or wording.

2. **Gather the facts.** Use only what the user gave: the description, attached documents, or the codebase in the working directory (read the README, the dependency manifests, the infrastructure config and the main entry points). This is a reporting skill, not a planning one: report what the source says. Do not invent services, numbers, phases, risks or reasons that are not in the source, and do not add assumptions to fill gaps. If a view or section has no source material, leave it out. If the user asked for a view that has nothing to show, say so in the chat, not in the page. Write the report in the language of the user's request.

3. **Build one self-contained file.** Inline `<style>` and `<script>`, no JavaScript libraries. The only external requests allowed are the Rubik font (falls back to `system-ui`) and optional logos from `cdn.simpleicons.org`, each with `onerror="this.remove()"`, so the page still works offline. Set the brand, title and header text for the project; you may change `--accent` and `--accent-bg` to suit it, but keep the neutral canvas, ink and line colours.

4. **One view or many.**
   - One view: leave out the `<nav class="tabs">` and render that single `.view`; the script shows it on its own.
   - Several views or `full`: keep the tab bar, one `<button>` per view, in the order of the table above (start with `mvp` when it is included). Each button's `data-v` and `aria-controls` must match its view's `id`.

5. **Write the file.** Save it as `<project-slug>-report.html` (or `<project-slug>-<view>.html` for a single view) with the environment's file-writing tool: in the working directory in Claude Code, or as a downloadable output file in claude.ai. Check that the file is non-empty and ends with `</html>`. Do not paste the HTML into the chat.

6. **Summarise briefly.** List the views in the chat, name any requested view or section left out for lack of source material, and offer to add views or change details.

## Gotchas

- **Content only, no commentary.** The page holds the project's facts, not text about the page or about the facts. Do not write:
  - a description paragraph under the title (brand and `<h1>` only);
  - captions that explain a diagram or how to read it ("Left to right…", "Pink numbers follow…", "Hover a card to…");
  - side notes, takeaways or interpretations ("The map is only useful once…", "Most of the bill is fixed…");
  - assumption or disclaimer notes.
  Headings, labels, table cells, card text and list items carry the content. Keep them short: a fragment is better than a sentence. Columns that hold the project's own decisions (such as "Why this one" or "Rejected alternative") stay.
- **No filler.** Never write "TBD", "Lorem ipsum" or generic text. Leave a section out rather than pad it.
- **One type scale.** Use only the five font-size variables (`--fs-1` 32px, `--fs-2` 24px, `--fs-3` 18px, `--fs-body` 16px, `--fs-label` 14px). No inline `font-size`, no new sizes, nothing below 14px.
- **One width.** Text and diagrams share the same 1040px column (`.wrap`). Do not narrow the text column or make diagrams break out of it.
- **Tables on phones.** Every `<td>` after the first in a `table.cmp` gets `data-label="<column header>"`, written in the report's language. On phones each row becomes a card and that attribute supplies the column name; without it the label is missing.
- **Highlight column.** `table.cmp` tints the third column with the accent colour, which suits "target", "new" or "chosen" columns. For tables where no column is special (such as price tiers) add `plain`.
- **Numbers come from the source.** Prices, user counts, dates and targets appear only if the user's material states them. Do not estimate them yourself.
- **No diagram libraries.** Do not add Mermaid, Chart.js, D3 or React. Build diagrams from `.flow`, `.sysd` and plain inline SVG, so the file opens instantly.
- **Escape user text.** Project names and quotes may contain `<`, `>` or `&`; escape them in the HTML.
