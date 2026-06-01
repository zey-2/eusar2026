---
type: trend
created: 2026-06-01
updated: 2026-06-01
status: active
sources:
  - "[[EUSAR 2026 Programme]]"
tags: [bistatic, multistatic, interferometry, distributed-SAR, synchronization]
---

# Multistatic and Distributed SAR

## Summary

**Multistatic SAR** — systems with spatially separated transmitters and receivers — is gaining significant momentum across spaceborne and airborne platforms. At EUSAR 2026, multistatic concepts appeared in **three dedicated sessions** (B.4, A.8, C.7) plus scattered papers across tutorials, posters, and applications.

## Evidence

### Dedicated Sessions at EUSAR 2026
- **B.4 Multistatic SAR I** — Wednesday morning
  - Harmony: Intersatellite phase synchronization for bistatic InSAR
  - Multistatic SAR via joint sparsity compressive sensing with experimental validation
  - Synchronization and baseline determination with communication links
  - Distributed SAR: impact of residual cross-track baselines in a SAR train
  - Distributed spaceborne SAR for enhanced micro-motion frequency resolution
- **A.8 Multistatic SAR II** — Thursday morning
  - Analytical calculation of steering laws for zero Doppler/full beam overlap
  - Bistatic SAR with spaceborne transmitters and airborne receivers (very large bistatic angles)
  - Imaging performance of CSG/PLT-1 spaceborne bistatic SAR (Phase 2)
  - DuoLIM bistatic airborne SAR system
  - Improved numerical frequency-domain processing: Harmony case
- **C.7 Harmony** (Invited) — Wednesday late afternoon
  - Dedicated session on ESA's Harmony bistatic mission

### Supporting Signals
- **Tutorial 2**: Spatial Diversity Imaging Systems — Bi- and multistatic SAR, distributed SAR/ISAR imaging
- **Bistatic UAV SAR**: UAV-based bistatic SAR focusing and interferometry (Gamma L-band)
- **Single-pass across-track UAV interferometry**: Drone-based concept
- **Passive SAR**: ICEYE satellite used as passive illuminator (Holger Nies, Univ. Siegen)
- **Bistatic raw-signal simulation tool** for PLT-1 mission support
- **Ship velocity estimation** using stereoradargrammetry in long-baseline bistatic systems
- **Azimuth ambiguity suppression** for multistatic with along-track formation

### Interpretation
The breadth of multistatic work — from Harmony (spaceborne bistatic) to UAV demonstrations to CSG/PLT-1 — shows this is moving from research concept to operational reality. Key technical challenges being addressed:
- **Synchronization**: Fine time synchronization, communication links, phase referencing
- **Processing**: Frequency-domain approaches, numerical methods, steering laws
- **Geometry**: Very large bistatic angles, residual cross-track baselines, long-baseline systems
- **Applications**: Ship velocity, deformation, micro-motion, tomography

### Affected Organizations
- ESA — Harmony mission, multistatic SAR research
- DLR — DuoLIM system, bistatic processing, synchronization
- Aresys — Harmony synchronization, bistatic processing
- Thales Alenia Space — Harmony instrument
- OHB System AG — Harmony platform
- GAMMA Remote Sensing — UAV bistatic interferometry
- Politecnico di Milano — Bistatic processing, tomography
- University of Naples Federico II — CSG/PLT-1 bistatic
- HENSOLDT — Bistatic airborne receiver
- TU Delft — Distributed SAR theory

### Counter-Signals
- Synchronization complexity remains a barrier for widespread adoption
- Most operational SAR systems remain monostatic
- Processing chain complexity for bistatic vs. monostatic

## Open Questions
- When will Harmony launch and what data products will it produce?
- Will CSG/PLT-1 bistatic become operational?
- How scalable are UAV multistatic demonstrations?
- What is the role of communication links vs. passive synchronization?

## Connections
- [[Harmony]] — ESA's dedicated bistatic mission
- [[Multistatic SAR]] — General concept
- [[UAV-Based SAR]] — Drone-based bistatic demonstrations
- [[ICEYE]] — Passive SAR illuminator
