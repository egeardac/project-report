# project-report

A Claude skill that turns a project idea, a set of documents or a whole codebase into a **polished, single-file, interactive HTML report**: architecture, roadmap, costs, security, MVP scope and more, as tabs on one page.

**[Live demo →](https://egeardac.github.io/project-report/)** (a fictional app called *Loopbook*)

| Overview | System |
|---|---|
| ![Overview tab](docs/img/overview.png) | ![System tab](docs/img/system.png) |
| **Cost** | **Roadmap** |
| ![Cost tab](docs/img/cost.png) | ![Roadmap tab](docs/img/roadmap.png) |

## Why this skill

Most "make me a report" prompts give a different-looking page every time. This skill ships a **reference template with a fixed design system**, so every report looks consistent and good:

- One self-contained `.html` file: no build step, no JS libraries, opens offline (fonts and logos fall back gracefully)
- Sticky pill tabs with keyboard navigation and `#view` deep links
- Responsive: tables turn into cards on phones
- Print-friendly: printing shows every tab, one after another
- Respects `prefers-reduced-motion`
- Writes the report in the language you ask in (tested with English and Turkish)

## Views

Ask for any combination; several views become tabs on one page.

| View | What you get |
|---|---|
| `system` | Request flow, layered architecture diagram with numbered steps, service table |
| `roadmap` | Phase timeline with expandable cards and a "done when" condition per phase |
| `cost` | Monthly cost summary, fixed vs variable costs, cost by scale tier, cost rules |
| `stack` | Tech stack by category and an ADR table (choice, why, rejected alternative) |
| `api` | Auth and transport summary, endpoint reference table |
| `data-model` | Storage tiers and entity cards with key fields and relations |
| `security` | Attack surface, threat / impact / mitigation table, compliance limits |
| `risks` | Top risks, bottlenecks and mitigations, fallback plans |
| `mvp` | Core value, in-scope vs later, principles, accepted trade-offs |
| `metrics` | KPIs, target thresholds, growth loop |
| `deploy` | CI/CD pipeline, environments and rollback rules, release cadence |
| `full` | Every view that is relevant to the project |

## Install

### Claude Code

Copy the skill folder into your personal skills directory:

```bash
git clone https://github.com/egeardac/project-report.git
cp -r project-report/project-report ~/.claude/skills/
```

Or into a single project: `<your-project>/.claude/skills/project-report/`.

### Claude.ai and the Claude desktop app

Download `project-report.zip` from the [Releases](../../releases) page and upload it under **Settings → Capabilities → Skills**. Code execution / file creation must be turned on.

## Usage

In Claude Code, call it with view names:

```text
/project-report full
/project-report system cost roadmap
```

Or just ask in plain words, in any app:

```text
Make an HTML report with the architecture and a cost breakdown for this repo.
Bu proje için güvenlik ve risk raporu hazırla.
```

Point it at a codebase, paste a description, or attach documents. The report contains only what your material says: no invented numbers, no assumptions, no explanatory captions. Sections with no source material are left out, and Claude tells you which in the chat.

## How it works

```
project-report/
├── SKILL.md                  # when to trigger, the view → layout map, steps, gotchas
└── references/
    └── template.html         # the design system, demonstrated on a fictional project
```

`SKILL.md` maps each view to components in `template.html` (`.flow`, `.sysd`, `table.cmp`, `.loop`…). Claude reads the template, keeps its CSS and script, and replaces all content with your project. The template is about 26 KB, roughly 7k tokens per run.

## Customising

- **Colours:** change `--accent` and `--accent-bg` in the template's `:root`.
- **New components:** add the CSS to the template, show one example of it in the demo content, and add it to the view table in `SKILL.md`.
- **Fonts:** Rubik loads from Google Fonts and falls back to `system-ui`. Remove the `<link>` for a fully offline page.

## Licence

[MIT](LICENSE)

---

### Türkçe

Bir proje fikrini, dokümanları ya da bir kod tabanını tek dosyalık, sekmeli ve etkileşimli bir HTML rapora çeviren Claude skill'i. Mimari, yol haritası, maliyet, güvenlik, MVP kapsamı gibi bölümleri istediğin kombinasyonda üretir. Türkçe sorarsan rapor Türkçe yazılır. Kurulum ve kullanım yukarıdakiyle aynı; görünüm adlarının Türkçelerini de (`sistem mimarisi`, `yol haritası`, `maliyet`…) doğal dilde kullanabilirsin.
