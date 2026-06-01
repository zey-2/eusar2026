---
type: trend
created: 2026-06-01
updated: 2026-06-01
status: active
sources:
  - "[[EUSAR 2026 Programme]]"
tags: [RFI, interference, mitigation, detection, localization, spectrum]
---

# RF Interference in SAR

## Summary

**Radio Frequency Interference (RFI)** is a growing concern across all SAR bands and missions. At EUSAR 2026, a **dedicated invited session** (C.3) covered RFI across Sentinel-1, BIOMASS, NISAR, and airborne systems (PrecISR), reflecting the increasing spectrum congestion.

## Evidence

### Dedicated Session at EUSAR 2026
- **C.3 Radio Frequency Interference in SAR Remote Sensing** (Invited) — Tuesday late afternoon
  - Operational influence of RFI on airborne multi-mission surveillance radar **PrecISR** (Dallinger, Ringel, Peikert, Tovar Torres, Hippler, Nikolic, Weidmann — HENSOLDT)
  - Toward precise interference localization in bistatic SAR: geometry-enhanced virtual baseline approach (Liu, Tao, Liu, Chen, Wang — NWPU, Shanghai institutes)
  - **Sentinel-1** RFI mitigation, characterization and localization (Recchia, Mancon, Eijgenraam, Mai, Cotrufo, Soldo, Hajduch, Pinheiro, Valentino, Blériot — Aresys, ESA, CLS, Starion, Apside)
  - **BIOMASS** RFI mitigation (Piantanida, Banda, Giorgi, Prandi, Di Trocchio, Fioretti, Recchia, Pinheiro — Aresys, ESA)
  - **NISAR** RFI detection and mitigation: initial results and assessments (Huang, Hawkins, Fattahi, Ghaemi, Gunter, Hudson, Huang, Jung, Lavalle, Rosen — JPL, Array Labs)

### Additional RFI References
- **P3.9** — Deep analysis-synthesis framework based on learnable time-frequency analysis for SAR RFI reconstruction and suppression (Zhan, Zhang, Ren, Feng, Mei — NWPU)
- **P3.22** — Joint optimization of transmit waveform and receive filter for RFI mitigation in SAR-GMTI (Hu, Shen, Lei — Nanjing Research Institute)
- **P3.23** — Enhancement and mitigation of RFI in P-band range-compressed airborne SAR data (Di Vincenzo, Scheiber — UniParthenope/IREA-CNR, DLR)
- **P4.15** — Locating RFI sources in TerraSAR-X products (Schandri, Kraus, Hendy, Al-Hourani, Bachmann — DLR, RMIT)
- **C.1** — Perception-action cycle for SAR interference mitigation via spectral sensing and waveform design (cognitive SAR approach)
- **B.1** — Potential of noise pulses for NESZ and RFI assessment in ICEYE images

### Affected Missions
| Mission | RFI Issue |
|---------|-----------|
| Sentinel-1 | Mitigation, characterization, localization of C-band interference |
| BIOMASS | P-band interference (broadcast, communications) |
| NISAR | Both L-band and S-band detection and mitigation |
| TerraSAR-X | RFI source localization |
| ICEYE | Noise pulses for RFI assessment |
| PrecISR | Operational RFI impact on airborne surveillance |

### Technical Approaches
- **Detection**: Noise pulse assessment, spectral sensing
- **Mitigation**: Deep learning reconstruction/suppression, waveform optimization, cognitive adaptation
- **Localization**: Geometry-enhanced virtual baseline (bistatic), RFI source localization in products
- **Cognitive approach**: Perception-action cycle for interference avoidance
- **P-band specific**: Range-compressed data enhancement

### Counter-Signals
- RFI mitigation adds processing complexity
- Some mitigation approaches may reduce image quality
- P-band RFI is particularly challenging due to spectrum sharing

## Open Questions
- Is RFI increasing across all bands, or concentrated in specific regions?
- Can cognitive SAR effectively avoid RFI in real-time?
- What is the impact of RFI on long-term SAR data consistency (e.g., climate records)?
- Are regulatory frameworks keeping pace with SAR spectrum needs?

## Connections
- [[Sentinel-1]] — RFI mitigation operational
- [[BIOMASS]] — P-band RFI challenge
- [[NISAR]] — Dual-band RFI detection
- [[Cognitive SAR]] — RFI avoidance via perception-action cycle
- [[PrecISR]] — Operational RFI impact
