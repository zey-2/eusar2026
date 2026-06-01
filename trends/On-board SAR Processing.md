---
type: trend
created: 2026-06-01
updated: 2026-06-01
status: active
sources:
  - "[[EUSAR 2026 Programme]]"
tags: [on-board-processing, edge-computing, SAR-focusing, data-compression, AI-on-orbit]
---

# On-board SAR Processing

## Summary

**On-board SAR processing** — performing SAR image focusing, compression, and AI inference directly on the satellite — is gaining momentum as a solution to bandwidth constraints and latency requirements. At EUSAR 2026, a **dedicated session** (B.10) covered this topic, plus scattered presentations across AI processing, interplanetary missions, and cognitive SAR.

## Evidence

### Dedicated Session at EUSAR 2026
- **B.10 On-Board SAR Processing** (Invited) — Thursday afternoon
  - **Unibap SAR Loom**: Real-time, adaptable pipeline for in-orbit SAR processing (Flordal, Måhlberg, Persson, Ulfvarson, Jahnke — Unibap, Sweden)
  - SAR processing solutions enabling on-board AI applications (Mancon, Berteletti, Falcone, D'Aria, Piantanida — Aresys)

### Additional Presentations
- **C.1 Cognitive SAR** — Advanced on-board processing for cognitive payloads: CLICK project results (Amorosi et al., Thales Alenia Space, ESA)
- **C.1** — Deep learning-based pseudo-focusing for onboard applications (Rizzoli, DLR)
- **C.1** — SAR-GONAUT: Optimizing AI-BAQ for mission scenarios (Gollin, Martone, DLR)
- **C.8** — Autoencoder for on-board InSAR phase denoising and compression (Garavelli, Dell'Amore, Gollin, Martone, Rizzoli — DLR)
- **C.8** — Efficient onboard data compression for future InSAR missions (Gollin, Martone, Amao-Oliva, Krieger — DLR)
- **C.10** — Closed-loop cognitive SAR implementation (Airbus, DLR, ESA, Fraunhofer FHR)
- **A.7** — On-board processing and data compression for VISAR/VERITAS (Peral, Hensley, Amao-Oliva, Prats-Iraola, Reigber, Younis)
- **B.9 SAR Backends** — AIX-enabled SAR back-ends for autonomous monitoring and ultra-low-latency early warning (Fortunato et al., Planetek, ESA, D-Orbit, AIKO, GAP)
- **B.9** — On-board SAR processing: from focusing to AI-based product generation (Günzel, Mandapati, Wiehle, Balss, Breit — DLR)
- **P1.3** — Smart on-board processing for next-gen SAR systems: SOPHOS project final results (Martone, Gollin, Jäger, Scheiber, Taddiken, Bischoff, Smith, Flordal, Persson, Bondesson, Andersson, Kollias, Pogkas, Nolte, Naghmouchi)

### Technical Highlights
- **SAR focusing on-orbit**: Deep learning pseudo-focusing, full pipeline implementation
- **Data compression**: AI-BAQ, autoencoder for InSAR, efficient InSAR mission compression
- **AI inference**: On-board object detection, change detection, early warning
- **Real-time pipelines**: Unibap SAR Loom — adaptable, real-time processing
- **Ultra-low latency**: Autonomous monitoring and early warning services
- **Interplanetary**: VISAR data compression for bandwidth-limited Venus downlink
- **SOPHOS project**: Smart on-board processing — European collaboration (DLR, Unibap, DSI, Teletel, Uni Lübeck)

### Key Organizations
- DLR — On-board processing, AI compression, SOPHOS
- Aresys — Processing solutions for on-board AI
- Unibap — SAR Loom real-time pipeline
- Airbus — Cognitive SAR closed-loop
- Thales Alenia Space — CLICK project on-board processing
- ESA — SOPHOS coordination, cognitive SAR
- Fraunhofer FHR — Deep learning for on-board
- Planetek — AIX-enabled back-ends
- JPL — VISAR on-board processing

### Interpretation
On-board processing is transitioning from concept to implementation. The SOPHOS project represents a major European investment, and the closed-loop cognitive SAR demonstration shows end-to-end feasibility. Bandwidth constraints (especially for interplanetary missions) and latency requirements (early warning, maritime surveillance) are key drivers.

## Open Questions
- What compute hardware is available on current SAR satellites?
- How does on-board processing affect calibration traceability?
- Can on-board AI models be updated in orbit?
- What is the energy budget for on-board AI processing?

## Connections
- [[AI and Machine Learning in SAR]] — On-board AI inference
- [[Cognitive SAR]] — Requires on-board processing
- [[SOPHOS]] — European on-board processing project
- [[VERITAS VISAR]] — On-board compression for interplanetary bandwidth
