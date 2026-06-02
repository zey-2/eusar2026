# EUSAR 2026 Wiki

A knowledge wiki for the **16th European Conference on Synthetic Aperture Radar (EUSAR 2026)**, June 8–11, 2026 in Baden-Baden, Germany. Maintained collaboratively by a human curator and an LLM agent.

## Wiki Preview

![EUSAR 2026 wiki screenshot](Screenshot.jpeg)

## Quick Start

### Open in Obsidian (Recommended)

1. Install [Obsidian](https://obsidian.md)
2. **File → Open Vault → Open folder as vault**
3. Select this repository's root folder
4. The wiki is ready — `index.md` is the entry point

### Open in Any Editor

All pages are plain Markdown files. You can browse them in any text editor or IDE. Wikilinks (`[[Page Name]]`) won't be clickable, but all content is readable.

## Structure

```
├── index.md                    ← Content catalog (start here)
├── log.md                      ← Append-only activity log
├── AGENTS.md                   ← LLM agent instructions
├── CLAUDE.md                   ← Project-level instructions
├── raw/                        ← Immutable source material (PDFs, articles)
├── sources/                    ← One summary page per raw source
├── people/                     ← Speakers, researchers, organizers, contacts
├── organizations/              ← Companies, universities, agencies, labs
├── systems/                    ← SAR satellites, sensors, platforms, products
├── concepts/                   ← Technical domain concepts (bistatic SAR, polarimetry…)
├── trends/                     ← Recurring themes across the conference
├── sessions/                   ← Conference sessions, tutorials, panels
├── syntheses/                  ← Cross-cutting analysis, comparisons, timelines
├── news/                       ← Dated news items
├── materials/                  ← Papers, talks, slides, datasets, videos
├── queries/                    ← Durable Q&A from the wiki
└── .obsidian/                  ← Obsidian settings (do not edit)
```

## How It Works

| Role | Responsibility |
|---|---|
| **Human** | Curates sources (PDFs, articles, web pages), asks questions, guides judgment |
| **LLM** | Reads sources, creates/updates wiki pages, maintains links, extracts entities, logs activity |

Raw sources in `raw/` are **immutable** — the LLM never modifies them. All generated pages go into the typed folders above.

## Usage Patterns

### Conference Preparation

Before attending EUSAR (or reviewing its programme), use the wiki to:

- **People** — Find who's presenting on your topics of interest; see their affiliations and paper counts
- **Sessions** — Identify which sessions overlap and which to prioritize
- **Organizations** — Know which exhibitors and labs to visit
- **Systems** — Understand which SAR missions are operational vs. in development

### Ongoing Research

- **Trends** — Track what's gaining traction across the SAR community (AI/ML, cognitive SAR, digital beamforming, P-band tomography…)
- **Connections** — Follow wikilinks between people, organizations, systems, and concepts to discover relationships
- **Contradictions** — Pages record conflicting evidence rather than smoothing it away
- **Open Questions** — Each page ends with unresolved questions and follow-ups

### Querying the Wiki

Ask the LLM questions about the wiki content. For example:

> "Who at EUSAR works on digital beamforming?"
> "What's the relationship between ROSE-L and NISAR?"
> "Which organizations are building interplanetary SAR?"

Durable answers get filed into `queries/`.

## Current State

| Category | Count |
|---|---|
| Source summaries | 1 |
| People | 17 |
| Organizations | 27 |
| Systems | 22 |
| Concepts | 3 |
| Trends | 9 |
| **Total pages** | **~80** |

The wiki is derived from the EUSAR 2026 official programme (156 pages, ~330 contributions). Coverage reflects topics with the highest conference presence.

## Page Naming

- **Folders indicate type**: `people/`, `organizations/`, `systems/`, `concepts/`, etc.
- **Stable names**: `organizations/Italian Space Agency.md`, not `organizations/ASI.md`
- **Aliases in frontmatter**: Pages list acronyms and alternate names so Obsidian autocomplete finds them (e.g., `aliases: [ASI, Italian Space Agency]`)
- **Wikilinks**: Use `[[Page Name]]` format throughout

## Activity Log

See `log.md` for every ingest, query, lint pass, and maintenance change with dates and details.

## LLM Maintenance

The wiki is maintained by Claude Code with these conventions documented in `AGENTS.md`. Key rules:

- Every claim traces to a source
- Raw sources are never modified
- `index.md` and `log.md` are updated after every change
- Git commits are made in conventional format

To trigger maintenance, ask the LLM to ingest a source, answer a question, or run a lint pass.
