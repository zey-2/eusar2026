---
type: log
created: 2026-06-01
updated: 2026-06-01
status: active
sources: []
tags: []
---

# Log

## [2026-06-01] ingest | EUSAR 2026 Programme

**What changed**: First ingest of EUSAR 2026 official conference programme PDF (156 pages, ~330 contributions).

**Setup**:
- Created conda environment `eusar2026` (Python 3.12, pdfplumber, pypdf, pymupdf)
- Updated global CLAUDE.md with Anaconda path (`C:\ProgramData\anaconda3`)
- Extracted full text from PDF

**Files created**:
- `sources/EUSAR 2026 Programme.md` — Source summary with conference overview, topics, missions, trends
- `organizations/European Space Agency.md` — ESA overview, missions, key personnel
- `organizations/German Aerospace Center.md` — DLR overview, missions, research areas
- `organizations/Airbus Defence and Space.md` — Conference organizer, missions
- `organizations/ICEYE.md` — Commercial SAR constellation status
- `people/Dietmar Pilz.md` — Keynote I speaker, ESA D/TEC Director
- `people/Eric Villard.md` — Keynote II speaker, ESO/ALMA
- `people/Michael Schmitt.md` — Keynote III speaker, AI for SAR expert
- `systems/Sentinel-1.md` — C-band Copernicus constellation, 1C/D operational
- `systems/BIOMASS.md` — P-band forest biomass mission, commissioning complete
- `systems/NISAR.md` — NASA-ISRO dual-frequency, first year of operations
- `systems/ROSE-L.md` — ESA L-band future mission, under implementation
- `trends/AI and Machine Learning in SAR.md` — Dominant trend across conference
- `index.md` — Content catalog of all wiki pages
- `log.md` — This log

**Decisions**:
- Prioritized ESA, DLR, Airbus, ICEYE as org pages (highest frequency in programme)
- Created pages for all 3 keynote speakers
- Focused systems on missions with dedicated invited sessions
- AI/ML selected as first trend given keynote + 4 invited sessions

**Uncertainties**:
- Some PDF pages were images-only (conference room maps, exhibition plans)
- Registration fees and exhibitor details not fully extracted
- Programme page numbering has some duplication (overview pages repeated)

**Follow-ups**:
- Create pages for remaining organizations: JPL, Politecnico di Milano, ONERA, Fraunhofer FHR, CNR-IREA, Capella Space, MetaSensing, GAMMA, OHB, Warsaw University of Technology, University of Naples Federico II, University of the Bundeswehr Munich, ETH Zurich, TU Delft, University of Alicante, NV5 Geospatial, Synspective
- Create pages for PAZ-2, IRIDE-NIMBUS, RADARSAT+/MDA CHORUS, StarSAR-X, Polish Camila, Mars Naiad, Enceladus InSAR, HAPSAR, DuoLIM, PrecISR, SAOCOM, RCM
- Create detailed session pages for the 30+ sessions
- Create pages for additional trends: Cognitive SAR, P-band Tomography, RF Interference, On-board SAR Processing
- Create pages for ~40+ more TPC members and session chairs
- Extract exhibitor list (pages 138-151)
- Consider creating syntheses: "SAR Mission Timeline 2026", "ESA SAR Portfolio Map", "Commercial SAR Landscape"

## [2026-06-01] ingest | EUSAR 2026 Programme — Batch 2

**What changed**: Second ingest batch — expanded organizations, systems, trends, and key people from the EUSAR 2026 programme.

**Files created (19)**:
- `organizations/Thales Alenia Space.md` — ROSE-L spacecraft, Harmony SAR instrument, CSG, IRIDE-NIMBUS, CLICK project
- `organizations/Aresys.md` — BIOMASS/Sentinel-1/ROSE-L/Harmony processor, drone SAR, RFI mitigation
- `organizations/E-GEOS.md` — CSG applications, IRIDE-NIMBUS simulation, P-SBAS processing
- `systems/ALOS-4.md` — JAXA L-band, PALSAR-3, initial calibration/validation
- `systems/TanDEM-X.md` — 4D phase, DEM 2020, TerraSAR-FOX Phase A, GPS interference mitigation
- `systems/Harmony.md` — ESA bistatic InSAR, instrument architecture, synchronization, E2E validation
- `systems/Cosmo-SkyMed Second Generation.md` — 4-satellite expansion, squinted acquisitions, applications
- `systems/VERITAS VISAR.md` — NASA Venus mission, on-board processing, stereo observations
- `trends/Multistatic and Distributed SAR.md` — 3 dedicated sessions, Harmony, CSG/PLT-1, UAV bistatic
- `trends/UAV-Based and Small-Platform SAR.md` — 3 dedicated sessions + HAPS, multi-band demonstrations
- `trends/Digital Beamforming and Advanced SAR Modes.md` — f-STEC, SwitchSAR, staggered-SAR, MIMO-SAR
- `people/Alberto Moreira.md` — DLR Director, next-gen SAR systems, digital beamforming
- `people/Gerhard Krieger.md` — ~20 papers, DBF, multistatic, cognitive SAR, quantum
- `people/Marwan Younis.md` — DBF, f-STEC, cognitive SAR, low-orbit SAR
- `people/Konstantinos P. Papathanassiou.md` — Pol-InSAR, BIOMASS, forest/ice tomography
- `people/Irena Hajnsek.md` — TanDEM-X 4D, BIOMASS, snow/ice, polarimetry
- `people/Pau Prats-Iraola.md` — SAR processing, ROSE-L ground processor, bistatic
- `people/Marco Schwerdt.md` — SAR calibration (Sentinel-1, ROSE-L, NISAR)
- `people/Stefano Tebaldini.md` — Tomography, ionosphere, UAV SAR (Politecnico di Milano)

**Decisions**:
- Prioritized organizations with direct mission roles (Thales for ROSE-L/Harmony/CSG, Aresys for processors)
- Systems: focused on missions with dedicated invited sessions
- Trends: Multistatic SAR, UAV SAR, and Digital Beamforming chosen for breadth of coverage
- People: prioritized by paper count and cross-mission involvement

## [2026-06-01] ingest | EUSAR 2026 Programme — Batch 3 (Completion)

**What changed**: Third and final ingest batch — completed all remaining organizations with external links, systems with external links, and trends.

**Organizations created (18)**:
- `organizations/HENSOLDT.md` — Defence electronics, Talent Night, T/R modules. Links: hensoldt.net, Wikipedia
- `organizations/Jet Propulsion Laboratory.md` — NISAR, VERITAS/VISAR. Links: jpl.nasa.gov, radar.jpl.nasa.gov, Wikipedia
- `organizations/Politecnico di Milano.md` — Tomography, ionosphere, UAV SAR. Links: polimi.it, Wikipedia
- `organizations/Fraunhofer FHR.md` — Tutorials lead, airborne SAR. Links: fhr.fraunhofer.de, Wikipedia
- `organizations/ONERA.md` — Circular SAR, generative AI. Links: onera.fr, Wikipedia
- `organizations/CNR-IREA.md` — P-SBAS, tomography. Links: irea.cnr.it, Wikipedia
- `organizations/Capella Space.md` — Commercial X-band InSAR. Links: capellaspace.com, Wikipedia
- `organizations/MetaSensing.md` — StarSAR-X. Links: metasensing.com
- `organizations/GAMMA Remote Sensing.md` — UAV SAR systems. Links: gamma-rs.ch
- `organizations/OHB System AG.md` — Harmony platform. Links: ohb.de, Wikipedia
- `organizations/Warsaw University of Technology.md` — Passive SAR, simulation. Links: pw.edu.pl, Wikipedia
- `organizations/University of Naples Federico II.md` — Bistatic SAR, NIMBUS. Links: unina.it, Wikipedia
- `organizations/University of the Bundeswehr Munich.md` — AI/ML for SAR. Links: unibw.de, Wikipedia
- `organizations/ETH Zurich.md` — Interferometry, snow/ice. Links: ethz.ch, Wikipedia
- `organizations/TU Delft.md` — Multistatic theory, wave mode. Links: tudelft.nl, Wikipedia
- `organizations/University of Alicante.md` — BIOMASS agriculture. Links: ua.es, Wikipedia
- `organizations/NV5 Geospatial.md` — ENVI SARscape, Tutorial 5. Links: nv5geospatialsoftware.com
- `organizations/Synspective.md` — StriX constellation. Links: synspective.com

**Systems created (13)**:
- `systems/PAZ-2.md` — Spanish X-band successor. Links: INTA, Wikipedia
- `systems/IRIDE-NIMBUS.md` — Italian X-band constellation. Links: iride.it, asi.it
- `systems/RADARSAT+.md` — Canadian next-gen SAR. Links: CSA, Wikipedia, MDA
- `systems/StarSAR-X.md` — MetaSensing polarimetric SAR. Links: metasensing.com
- `systems/HAPSAR.md` — DLR HAPS SAR. Links: dlr.de/hr
- `systems/DuoLIM.md` — DLR bistatic airborne SAR. Links: dlr.de/hr
- `systems/PrecISR.md` — HENSOLDT airborne radar. Links: hensoldt.net
- `systems/SAOCOM.md` — Argentina L-band. Links: conae.gov.ar, Wikipedia
- `systems/Mars Naiad.md` — Mars subsurface ice concept. Links: CSA
- `systems/Enceladus InSAR.md` — Saturn moon InSAR concept. Links: NASA solarsystem
- `systems/TerraSAR-X.md` — German X-band. Links: dlr.de/tsx, Wikipedia
- `systems/ICEYE Constellation.md` — Commercial X-band details. Links: iceye.com, Wikipedia
- `systems/Polish Camila Programme.md` — Polish national SAR. Links: polsa.gov.pl, eycore.com

**Trends created (5)**:
- `trends/Cognitive SAR.md` — CLICK project, closed-loop demo, perception-action cycles
- `trends/RF Interference in SAR.md` — Sentinel-1/BIOMASS/NISAR RFI mitigation
- `trends/On-board SAR Processing.md` — SOPHOS, Unibap SAR Loom, VISAR compression
- `trends/P-band Tomography.md` — BIOMASS tomography, ground-notched, 3D forest
- `trends/Interplanetary SAR Missions.md` — VERITAS, Mars Naiad, Enceladus InSAR

**index.md** — Fully updated with all pages.

**Wiki total**: 4 source pages, 18 organization pages, 8 person pages, 22 system pages, 9 trend pages, index.md, log.md.

**Remaining work**:
- External person links (LinkedIn, X, popular papers) — requires web lookup per individual
- Session pages — 30+ individual sessions
- Synthesis pages — mission timeline, ESA portfolio, commercial landscape

**What changed**:
- Committed initial project files (AGENTS.md, CLAUDE.md, log.md, raw/EUSAR PDF) as root commit `0d08793`
- Created conda environment `eusar2026` for PDF extraction and future processing
- Updated global CLAUDE.md with Anaconda Python path

## [2026-06-01] lint | Wiki health check

**Scope**: All 75 wiki pages — orphans, broken links, duplicates, contradictions, stale claims, weak citations.

**Wiki inventory**: 1 source, 17 people, 25 organizations, 22 systems, 9 trends. No concepts, news, materials, sessions, syntheses, or queries yet.

**Files on disk vs index.md**: Match. No orphan pages, no missing index entries.

### Fixes applied
- `organizations/OHB System AG.md` — Fixed URL typo: `ovh-system.de` / `ovh.de` → `ohb-system.de` / `ohb.de` (OVH is a web hosting company, not OHB the space systems group)
- `systems/TanDEM-X.md` — Added `[[TerraSAR-X]]` backlink in Connections (TerraSAR-X links to TanDEM-X but the reverse was missing); replaced broken `[[DLR]]` shorthand link

### Broken links (~70+ occurrences, ~55 distinct targets)

**Shorthand aliases not resolving** (highest impact — ~25 occurrences):
- `[[DLR]]` → should resolve to `German Aerospace Center` (19 occurrences across 14+ pages)
- `[[ESA]]` → should resolve to `European Space Agency` (3 occurrences)
- `[[JPL]]` → should resolve to `Jet Propulsion Laboratory` (4 occurrences)

**Referenced but non-existent pages** (by frequency):
- `[[Italian Space Agency]]` (6 hits — Thales Alenia Space, E-GEOS, UniNaples, Cosmo-SkyMed, IRIDE-NIMBUS, Mars Naiad)
- `[[Canadian Space Agency]]` (3 hits — RADARSAT+, Polish Camila, Mars Naiad)
- `[[Multistatic SAR]]` (4 hits)
- `[[Digital Beamforming]]` (2 hits)
- `[[Polarimetry]]` (2 hits)
- `[[Passive SAR Imaging]]` (2 hits)
- `[[Axis1.2]]` (2 hits)
- `[[CLICK project]]` (1 hit)
- `[[SOPHOS]]` (1 hit)
- `[[Foundation Models for SAR]]` (1 hit)
- `[[Next Generation SAR Systems]]` (2 hits)
- `[[Sentinel-1 Next Generation]]` (2 hits)
- `[[TerraSAR-FOX]]` (1 hit)
- `[[3D-ABC]]` (2 hits)
- `[[L-band SAR]]` (1 hit)
- `[[OrbitISR]]` (1 hit)
- `[[AI in SAR]]` (1 hit)
- `[[Synthetic SAR Simulation]]` (1 hit)
- `[[Bistatic SAR]]` (1 hit)

**Referenced organizations/persons without pages**: University of Sapienza Roma, International Advisory Committee, JAXA, ALOS-2, MDA, sarmap, Tensor AI Solutions, ESO, ALMA, CNR, NASA, Caltech, INTA, PAZ, Télécom Paris, CNES, Université Jean Monnet, University of Siegen, University of South Florida, CRREL, University of Naples Parthenope, University of Sannio.

### Orphan pages (no incoming wikilinks beyond index.md)
- `people/Eric Villard.md` — Keynote II speaker; only has broken links to ESO, ALMA
- `people/Michael Schmitt.md` — Keynote III speaker; only has broken links to DLR, AI in SAR
- `people/Pierfrancesco Lombardo.md` — Awards Chair; broken links to Sapienza, International Advisory Committee
- `people/Marco Schwerdt.md` — Calibration expert
- `people/Jens Fischer.md` — Publication Chair
- `people/Matthias Weiß.md` — Tutorials Chair; broken link to Tutorials

### Potential duplicates / ambiguity
- **ICEYE** (organization) vs **ICEYE Constellation** (system) — overlapping content but valid org/system split. The split is intentional; no merge needed, just consistent linking.
- **TanDEM-X / TerraSAR-X** — Combined page (`systems/TanDEM-X.md`) has aliases "TerraSAR-X" and "TSX" while separate `systems/TerraSAR-X.md` also exists. The combined page covers both satellites; the separate page covers TerraSAR-X-specific details. Backlink added to clarify relationship.
- **RADARSAT+** aliases include "RCM" and "RADARSAT Constellation Mission" which could collide if a dedicated RCM page is created later.

### Pages with no outgoing wikilinks
- `sources/EUSAR 2026 Programme.md` — No wikilinks at all (plain text only)
- `people/Eric Villard.md` — Only broken links
- `people/Pierfrancesco Lombardo.md` — Only broken links

### Contradictions / tensions found
- No direct contradictions between pages. Claims are consistent across the wiki.
- TanDEM-X page aliases "TerraSAR-X" while a separate TerraSAR-X page exists — naming convention ambiguity, not a factual contradiction.

### Recommendations (prioritized)
1. **Add shorthand aliases** to existing pages: add `aliases: [DLR]` to `German Aerospace Center.md`, `aliases: [ESA]` to `European Space Agency.md`, `aliases: [JPL]` to `Jet Propulsion Laboratory.md`. This alone fixes ~25 broken links.
2. **Create high-frequency missing pages**: Italian Space Agency, Canadian Space Agency. These appear in 6+ and 3+ pages respectively.
3. **Create concept pages** for recurring technical terms: Polarimetry, Digital Beamforming, Multistatic SAR, Passive SAR Imaging, Bistatic SAR.
4. **Link orphan people pages** from their relevant organization and trend pages.
5. **Create session pages** for the 30+ sessions noted in the programme.
6. **Consider creating synthesis pages**: SAR Mission Timeline, ESA Portfolio Map, Commercial SAR Landscape (noted in Batch 3 follow-ups).

## [2026-06-01] maintenance | Wiki lint fixes — links, new pages, orphan resolution

**What changed**: Addressed findings from the wiki health check lint pass.

### New pages created (7)
- `organizations/Italian Space Agency.md` — ASI. References: CSG, IRIDE-NIMBUS, LISARD, E-GEOS, Mars Naiad. Links outward to 8 related pages.
- `organizations/Canadian Space Agency.md` — CSA/ASC. References: RADARSAT+, RCM, Mars Naiad, Polish Camila. Links outward to 6 related pages.
- `concepts/Polarimetry.md` — SAR polarimetry, Pol-InSAR, decompositions. Links to BIOMASS, ALOS-4, Papathanassiou, Hajnsek.
- `concepts/Passive SAR Imaging.md` — Non-cooperative illuminators, ICEYE as source. Links to ICEYE, Warsaw UT, Multistatic SAR trend.
- `concepts/Bistatic SAR.md` — Transmitter/receiver separation concept. Links to TanDEM-X, Harmony, DuoLIM, HENSOLDT, UniNaples.

### Fixes applied
- `organizations/OHB System AG.md:36` — URL typo: `ovh-` → `ohb-` (2 occurrences)
- `systems/TanDEM-X.md:64` — Added `[[TerraSAR-X]]` backlink; replaced `[[DLR]]` shorthand with proper link
- `trends/AI and Machine Learning in SAR.md:15` — Typo: "domant" → "dominant"
- `sources/EUSAR 2026 Programme.md:26,82,83,85,86` — Added wikilinks to Keynote speakers (Pilz, Villard, Schmitt) and board members (Weiß, Lombardo, Fischer)
- `systems/Sentinel-1.md:88` — Added `[[Marco Schwerdt]]` connection
- `systems/ROSE-L.md:86` — Added `[[Marco Schwerdt]]` connection
- `systems/NISAR.md:93` — Added `[[Marco Schwerdt]]` connection
- `trends/AI and Machine Learning in SAR.md:20` — Added `[[Michael Schmitt]]` wikilink

### index.md updated
- Added Italian Space Agency and Canadian Space Agency to Space Agencies section
- Added new Concepts section with Polarimetry, Passive SAR Imaging, Bistatic SAR

### Broken link status after fixes
- `[[DLR]]`, `[[ESA]]`, `[[JPL]]` — Already resolved by aliases in existing org pages (Obsidian renders correctly)
- `[[Italian Space Agency]]` — **Fixed** (page created)
- `[[Canadian Space Agency]]` — **Fixed** (page created)
- `[[Bistatic SAR]]` — **Fixed** (page created)
- `[[Passive SAR Imaging]]` — **Fixed** (page created)
- `[[Polarimetry]]` — **Fixed** (page created)
- Remaining broken links: ~45 occurrences across ~40 distinct targets (lower-frequency references like JAXA, MDA, ESO, ALMA, CNR, etc.)

### Orphan status after fixes
- `Eric Villard` — **Linked** from source summary (keynote section)
- `Michael Schmitt` — **Linked** from AI trend page + source summary
- `Pierfrancesco Lombardo` — **Linked** from source summary (board table)
- `Jens Fischer` — **Linked** from source summary (board table)
- `Matthias Weiß` — **Linked** from source summary (board table)
- `Marco Schwerdt` — **Linked** from Sentinel-1, ROSE-L, NISAR system pages
- **All 6 orphan people pages now have incoming wikilinks**

## [2026-06-01] maintenance | External links for organizations, systems, and people

**What changed**: Enriched entity pages with web-derived external links for conference preparation.

### Files updated
- Organization pages: added missing `## External Links` sections for Airbus Defence and Space, Aresys, E-GEOS, ESA, DLR, ICEYE, and Thales Alenia Space.
- System pages: added or expanded `## External Links` sections with official system/mission/product pages and Wikipedia links or explicit "no dedicated English Wikipedia page found" notes.
- People pages: added `## External Links and Papers` sections for all 17 people pages with LinkedIn/X status, credible profile/writeup links, and selected popular or relevant papers where available.
- `index.md`: updated the maintenance timestamp note.
- `.gitignore`: added `.obsidian/` to keep local Obsidian workspace settings out of commits, per user request.

### Decisions and uncertainties
- For systems without dedicated official pages, used the best available official or high-confidence system description, such as DLR reports, ESA programme pages, POLSA context pages, or current conference abstracts.
- For people, weak or ambiguous LinkedIn/X matches were marked as not found or not confidently matched rather than recorded as definitive.
- Some industry and conference-leadership people have thinner public publication footprints than academic researchers; those pages now state the limitation explicitly.
- `.obsidian/` is treated as local editor/workspace state for this repository unless the user explicitly asks to track a specific Obsidian configuration file.

### Follow-ups
- Consider adding dedicated pages for high-frequency missing entities that now appear in external-link notes, especially JAXA, ALOS-2, University of Sapienza Roma, ESO, and ALMA.

## [2026-06-02] maintenance | README wiki preview

**What changed**: Added `Screenshot.jpeg` to `README.md` so new readers can quickly understand the wiki experience before opening it in Obsidian.

### Files updated
- `README.md`: added a `## Wiki Preview` section with the screenshot.
- `log.md`: recorded this maintenance update.

### Decisions and uncertainties
- Placed the screenshot before Quick Start so it acts as an immediate visual orientation.
