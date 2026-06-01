---
type: trend
created: 2026-06-01
updated: 2026-06-01
status: active
sources:
  - "[[EUSAR 2026 Programme]]"
tags: [digital-beamforming, HRWS, f-STEC, staggered-SAR, MIMO, SwitchSAR]
---

# Digital Beamforming and Advanced SAR Modes

## Summary

**Digital beamforming (DBF)** and novel SAR imaging modes are enabling high-resolution wide-swath (HRWS) imaging that overcomes traditional SAR constraints. At EUSAR 2026, this topic appeared across **three sessions** (A.7, B.7, B.10) with demonstrations of f-STEC, staggered-SAR, SwitchSAR, MIMO-SAR, and low-orbit SAR instruments.

## Evidence

### Dedicated Presentations at EUSAR 2026
- **A.7 SAR System/Payload Equipment**
  - ROSE-L digital back-end design (Airbus)
  - T/R module pre-development for next-gen high-end spaceborne SAR (HENSOLDT/Airbus)
  - On-board processing and data compression for VISAR/VERITAS (JPL/DLR)
  - Light SAR digital processor "LISARD" (Aresys/ASI)
  - Analog SAR signals on optical carrier for inter-satellite links (DLR)
- **B.7 Next Generation SAR Systems**
  - **SwitchSAR**: Novel SAR mode for low NESZ stripmap imaging (Michelangelo Villano, DLR)
  - **f-STEC equalization** (João Pedro Turchetti Ribeiro et al., DLR)
  - **StriX F-STEC mode**: Stripmap-FSTEC for wide swaths at high resolution on Synspective StriX small satellite (Federica Bordoni, DLR + Synspective)
  - MEO-LEO/VLEO mixed-orbit SAR constellation (Yonsei University/STEPLab)
  - **DBF for low-orbit SAR** (Marwan Younis, DLR)
- **B.6 Advances in SAR Modes II**
  - **VDE (Virtual Delay-Emission)**: HRWS imaging mode for spaceborne MIMO-SAR (Yanyan Zhang, Univ. Tokyo)
  - **f-STEC**: Continuous duty cycle imaging mode (Dominik Thois, DLR)
  - **Staggered-SAR BLUE interpolation** trade-off analysis (Johann Christian Marten, DLR)
  - Circular SAR on UAV for automated 3D reconstruction (ONERA)
  - TerraSAR-X/TanDEM-X long-term evolution and current status (DLR)

### Technical Highlights
- **SwitchSAR**: New mode achieving low noise-equivalent sigma zero (NESZ) for stripmap imaging
- **f-STEC**: Frequency-selective transmit/receive — enables continuous duty cycle and wide-swath high-resolution imaging
- **Staggered-SAR**: Addresses blind range issues; BLUE interpolation for reconstruction
- **MIMO-SAR VDE**: Virtual delay-emission for HRWS
- **Low-orbit SAR**: Digital beamforming enabling very low orbit operation
- **An SAR on optical carrier**: Inter-satellite optical links for SAR data
- **LISARD**: Lightweight digital processor for Italian national programme

### Key Organizations
- DLR — Dominant contributor (SwitchSAR, f-STEC, staggered-SAR, low-orbit DBF)
- Synspective — F-STEC on StriX small satellite
- HENSOLDT — T/R modules, back-ends
- Airbus — ROSE-L digital back-end, back-end evolution
- Aresys — LISARD processor, on-board AI
- JPL — VISAR on-board processing
- ONERA — Circular SAR
- University of Tokyo — MIMO-SAR VDE mode
- Yonsei University — MEO-LEO/VLEO constellation

### Interpretation
DBF and novel modes are transitioning from research to implementation. The StriX F-STEC demonstration on a commercial small satellite is particularly significant — it shows these techniques are moving beyond government programmes. DLR remains the primary research driver, but industry (HENSOLDT, Airbus, Aresys) is rapidly adopting.

## Open Questions
- Which DBF mode will become standard for next-gen missions?
- Can f-STEC deliver on its promise of continuous duty cycle?
- What is the technology readiness level of each mode?
- How do these modes affect ground processing complexity?

## Connections
- [[ROSE-L]] — Digital back-end development
- [[Next Generation SAR Systems]] — Future mode concepts
- [[On-board SAR Processing]] — DBF data handling
- [[UAV-Based and Small-Platform SAR]] — Circular SAR on drones
