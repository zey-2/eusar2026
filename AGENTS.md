# LLM Wiki Agent Instructions

This repository is an LLM-maintained Obsidian wiki for EUSAR 2026. Treat it like a codebase: raw sources are immutable inputs, generated markdown pages are maintained artifacts, and every update should improve navigation, provenance, and future insight.

## Project Layout

- `raw/`: source material. Do not modify, rename, summarize in place, or delete unless explicitly asked.
- `raw/assets/`: local images and attachments referenced by raw sources.
- `sources/`: one source-summary page per raw source.
- `people/`: speakers, authors, organizers, researchers, representatives, and useful contacts.
- `organizations/`: companies, universities, labs, agencies, sponsors, exhibitors, consortia.
- `systems/`: SAR systems, sensors, platforms, constellations, processors, products, workflows.
- `concepts/`: reusable technical or domain concepts.
- `trends/`: recurring technical, commercial, policy, and research themes.
- `news/`: dated recent-news items tied to EUSAR-relevant entities, systems, and trends.
- `materials/`: related papers, talks, slides, product sheets, datasets, videos, press releases, websites.
- `sessions/`: conference sessions, workshops, tutorials, panels, exhibition items, agenda pages.
- `syntheses/`: cross-cutting analysis, timelines, comparisons, maps, strategic takeaways.
- `queries/`: durable answers to important questions asked of the wiki.
- `index.md`: content catalog. Create if missing.
- `log.md`: append-only activity log. Create if missing.
- `.obsidian/`: Obsidian settings. Do not edit unless asked.

These folders are conventions, not a rigid taxonomy. Follow the local structure; if conventions change, update this file and log the change.

## Operating Principles

- The human curates sources, asks questions, and guides judgment.
- The LLM maintains summaries, links, entities, concepts, contradictions, indexes, and logs.
- Prefer durable wiki updates over one-off chat answers when the result will be useful later.
- Preserve provenance. Every substantive claim should trace to a source page, raw source, or logged inference.
- Keep raw sources immutable.
- Use Obsidian wikilinks such as `[[Page Name]]`.
- Record conflicting evidence instead of smoothing it away.
- Mark uncertainty explicitly and suggest what source would resolve it.

## Conference Intelligence Model

Build beyond the brochure. The wiki should help answer:

- Who should I know?
- Which organizations are active in this area?
- What systems, products, or workflows are being described?
- What changed recently?
- What trend does this support or contradict?
- What should I read, attend, ask, or follow up on next?

Use these lenses when ingesting or answering: people, organizations, systems, materials, news, trends, opportunities, sessions, and open questions.

## Page Conventions

Use plain Markdown with Obsidian-compatible links. Recommended frontmatter:

```yaml
---
type: source-summary | person | organization | system | concept | trend | news | material | session | synthesis | query-answer | index | log
created: YYYY-MM-DD
updated: YYYY-MM-DD
status: active
sources:
  - "[[Source Page Name]]"
tags: []
---
```

Recommended sections: `# Title`, `## Summary`, `## Key Points`, `## Evidence`, `## Connections`, `## Contradictions or Tensions`, `## Open Questions`.

Page-type guidance:

- Person: affiliation, EUSAR role, expertise, systems/projects, linked organizations, sessions, recent news, questions to ask.
- Organization: type, country/region, EUSAR role, people, systems/products, news, partnerships, materials.
- System: operator/developer, architecture, frequency band/mode when known, outputs, maturity, use cases, evidence gaps.
- Trend: evidence, interpretation, supporting signals, counter-signals, affected organizations/systems, open questions.
- News: date, source, why it matters for EUSAR, touched people/organizations/systems/trends.
- Material: what it is, relevance, key claims, useful figures/tables, links to related pages.
- Session: title, date/time/location when available, organizers, speakers, papers, trends, priority, questions.
- Synthesis: timelines, comparisons, topic maps, strategy notes, or conference-prep briefs.

## Naming and Linking

Prefer stable, human-readable page names and use folders for type:

- `people/Person Name.md`
- `organizations/Organization Name.md`
- `systems/System or Product Name.md`
- `trends/Trend Name.md`
- `news/YYYY-MM-DD - News Item Title.md`
- `materials/Material Title.md`
- `sessions/Session Title.md`
- `syntheses/Synthesis Title.md`
- `queries/Question or Answer Title.md`

Disambiguate when needed, for example `systems/Iceye Constellation` versus `organizations/ICEYE`. Add `aliases` in frontmatter for acronyms or alternate names. Avoid duplicates; merge or cross-link when overlap appears. New pages should link outward and, where useful, receive backlinks from one to three existing pages.

## Citations and Evidence

- Cite generated pages with wikilinks.
- Cite raw files with relative paths, e.g. `raw/article-name.md`.
- For PDFs, cite file path and page number when available.
- For web-derived sources already clipped into `raw/`, cite the local source first.
- Do not invent citations.
- Separate source claims from inference: "The source states..." versus "A reasonable inference is..."

## Index and Log

Read `index.md` before non-trivial queries and update it after ingests or significant page creation. Keep entries short and grouped by Sources, People, Organizations, Systems, Concepts, Trends, News, Materials, Sessions, Syntheses, and Query Answers.

Append `log.md` for every ingest, substantial query, lint pass, reorganization, or schema change. Use parseable headings:

```markdown
## [YYYY-MM-DD] ingest | Source Title
## [YYYY-MM-DD] query | Question Title
## [YYYY-MM-DD] lint | Scope
## [YYYY-MM-DD] maintenance | Change Summary
```

Each log entry should state what changed, files created or updated, decisions, uncertainties, and follow-ups. Do not rewrite old entries except for obvious formatting fixes.

## Ingest Workflow

1. Identify and inspect the raw source without modifying it.
2. Read `index.md` and recent `log.md` entries if present.
3. Create or update the source-summary page.
4. Extract durable people, organizations, systems, concepts, dates, claims, quotes, and data points.
5. Update related people, organization, system, concept, trend, synthesis, and session pages.
6. Create new pages only when the item is central, repeated, reusable, or connects multiple sources.
7. Record contradictions, confirmations, confidence changes, and open questions.
8. Update `index.md`.
9. Append `log.md`.

For EUSAR material, also capture news hooks, conference questions, sources to find, comparisons to build, and follow-up opportunities.

## Query Workflow

1. Read `index.md` if present.
2. Search with `rg` for relevant terms, names, aliases, and concepts.
3. Read generated pages before raw sources.
4. Use raw sources when the wiki is thin, ambiguous, or needs verification.
5. Answer with citations to wiki pages and source files.
6. If durable, create or suggest a query-answer page; update `index.md` and `log.md` if a page is created.

Good conference-prep outputs include prioritized people or booths, session watchlists, comparison tables, trend maps, meeting questions, reading queues, recent-activity timelines, and evidence gaps.

## Lint Workflow

When asked to lint or health-check, inspect for missing index entries, broken links, orphan pages, repeated entities lacking pages, contradictions, superseded claims, weak citations, duplicate pages, and stale open questions. If repairing, edit the wiki, update `index.md`, and append `log.md`.

## Images and Attachments

Read text first. Inspect images only when they materially affect the summary or answer. Prefer local assets over remote URLs. If an image supports an important claim, mention its asset path.

## Git Version Control

Use Git as the audit trail for wiki evolution.

- Before editing, run `git status --short` when available.
- Do not overwrite, revert, rebase, reset, or delete user changes unless explicitly asked.
- Ask before `git init` or adding/changing remotes.
- Track generated wiki pages, `AGENTS.md`, `index.md`, `log.md`, intentional Obsidian config changes, raw sources, and needed small assets.
- Consider Git LFS or external archives for large PDFs, images, datasets, videos, or binaries.
- Ignore caches, temporary exports, build outputs, OCR scratch files, editor backups, OS metadata, and transient files.
- Do not ignore durable sources or generated wiki pages merely because they are machine-produced.
- Document broad `.gitignore` rules in `log.md`.
- Commit only when the user asks or has established commits are expected.
- Commit coherent units: one ingest, maintenance pass, schema update, or durable query answer.
- Update `index.md` and `log.md` before committing.
- Use Conventional Commits style: `type(scope): summary`.
- Prefer types such as `docs`, `feat`, `fix`, `refactor`, `chore`, and `test`; use wiki scopes such as `ingest`, `index`, `log`, `people`, `organizations`, `systems`, `trends`, `news`, `materials`, `sessions`, or `queries`.
- Examples: `docs(ingest): summarize EUSAR brochure`, `chore(wiki): add structure conventions`, `docs(queries): compare SAR systems`.
- Report whether files are edited but uncommitted; if committed, include hash and message.

## Tooling Preferences

- Use `rg` or `rg --files` for search when available.
- Use standard filesystem reads for markdown and text.
- For PDFs, use an appropriate PDF extraction workflow and cite page numbers when available.
- Use Obsidian-compatible Markdown and wikilinks.
- Optional future search tools such as `qmd` may be added as the wiki grows.

## Completion Checklist

For ingest or maintenance: relevant pages created or updated, `index.md` updated, `log.md` appended, contradictions or open questions recorded, and a concise summary naming changed files.

For query-only work: provide a cited answer, mark uncertainty clearly, and recommend whether the answer should be filed into the wiki.
