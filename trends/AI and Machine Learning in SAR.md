---
type: trend
created: 2026-06-01
updated: 2026-06-01
status: active
sources:
  - "[[EUSAR 2026 Programme]]"
tags: [AI, machine-learning, deep-learning, foundation-models, cognitive-SAR]
---

# AI and Machine Learning in SAR

## Summary

AI and machine learning have become a **dominant trend** across the SAR community, as noted by the EUSAR 2026 conference organizers. At this edition, AI/ML topics span **two dedicated invited sessions** (C.5 and C.6 on Next-Gen AI for SAR), appear in processing sessions (C.8), and permeate applications, evaluation, and on-board processing topics. A dedicated keynote by Prof. Michael Schmitt addressed "AI for SAR — Trends, Challenges, and Perspectives."

## Evidence

### Invited Sessions at EUSAR 2026
- **Keynote III**: [[Michael Schmitt]] — "AI for SAR — Trends, Challenges, and Perspectives" (UniBwM)
- **C.5 Next-Gen AI for SAR: Multi-Modal Learning, Generative Models, and Earth Observation Insights I**
  - Sea-state-aware wake segmentation for maritime surveillance
  - **Maya4**: Novel large-scale multi-level SAR representation dataset for ML (ESA)
  - Cryo2S1: Sea ice thickness estimation from Sentinel-1 using deep learning
  - Does Sentinel-1 super-resolution improve building semantic segmentation?
  - Multi-sensor adaptation of foundation generative models for SAR image generation
- **C.6 Next-Gen AI for SAR II**
  - **OpenSAR Insight**: AI-ready datasets for dark vessel, flood, and RFI detection in raw Sentinel-1 data
  - End-to-end SAR raw data handling: RCMC data compression using hyper-prior autoencoders
  - **ZeroFlood**: Flood hazard mapping from single-modality SAR using geo-foundation models
  - Hidden Scars in Green: Label-efficient artisanal mining mapping with generative foundation models
  - Bridging vision and language for SAR imagery (vision-language models)
- **C.8 AI in SAR Processing**
  - Deep learning for speckle removal in dual-polarimetric SAR
  - AI4TDX: AI leveraging TanDEM-X data for science and future missions
  - Beyond MERLIN: Multi-scale self-supervised framework for despeckling
  - Quantum-inspired robust and scalable SAR object classification
  - Adaptive interference removal in InSAR applications

### Supporting Signals
- **Keynote III**: Prof. Michael Schmitt — "AI for SAR — Trends, Challenges, and Perspectives"
- **C.4 SAR Meets Foundation Models** (Invited) — Prompting foundation models for zero-shot ship segmentation, benchmarking for flood mapping, Segment Anything Model for landslide detection, FM4CS for sea ice to flood mapping, OceanSAR-2 universal feature extractor
- **On-board AI**: Autoencoder for InSAR denoising/compression, efficient onboard data compression, on-board AI applications enabled by SAR processing solutions
- **Tutorial 4**: SAR image analysis using deep learning (Simon Wagner, Francescopaolo Sica, Nicolas Trouvé)
- **Poster session**: 20+ posters on deep learning, ML, quantum computing for SAR
- **3D-ABC Foundation Model**: Global terrestrial 3D carbon stock mapping (BIOMASS-related)
- **Cognitive SAR**: Perception-action cycles, on-board processing, adaptive waveforms (CLICK project)

### Affected Organizations
- ESA — Maya4 dataset, OpenSAR Insight, driving AI-ready data initiatives
- DLR — AI4TDX, despeckling, on-board processing, foundation models, quantum-inspired classification
- ONERA — Generative models, vision-language models for SAR
- University of the Bundeswehr Munich — Despeckling, foundation models, segmentation
- Politecnico di Milano — Ice thickness estimation, despeckling
- University of Alicante — Speckle removal, land cover classification
- Aresys — On-board AI processing solutions
- ETH Zurich — Sea ice estimation, flood mapping
- Norwegian Computing Center — FM4CS foundation model
- IFREMER/CLS — Wind retrieval (WindFormerV2), wave spectra
- Galeio — OceanSAR-2 feature extractor

### Counter-Signals
- Traditional physics-based processing still dominates many sessions (calibration, interferometry, tomography, geocoding)
- Quantum computing for SAR still exploratory (few presentations, early stage)
- Some sessions question whether heavyweight DL models justify their cost vs. lightweight architectures (P3.30)

## Open Questions
- Are foundation models actually outperforming task-specific models in operational settings?
- What is the path from research AI to operational on-board AI?
- How do AI-ready datasets (Maya4, OpenSAR Insight) compare and can they be unified?
- What are the compute requirements for training SAR foundation models?

## Connections
- [[Cognitive SAR]] — AI enables perception-action cycles
- [[Foundation Models for SAR]] — Maya4, OpenSAR Insight, FM4CS, ZeroFlood
- [[On-board SAR Processing]] — AI compression, real-time inference
- [[BIOMASS]] — 3D-ABC foundation model for carbon stock mapping
- [[Sentinel-1]] — Primary data source for many AI applications
