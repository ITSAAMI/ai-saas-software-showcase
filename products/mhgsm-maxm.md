# MHGSM MAXM — Experimental Machine Learning Source Code Security Model

> **Category:** Machine Learning Research · AI Application Security (AppSec) · Vulnerability Detection  
> **Tech Stack:** Python 3.12, `uv`, Dataset Versioning & Deduplication, Leakage-Safe ML Pipelines, Pytest, FastAPI (Roadmap)

---

## Executive Overview

**MHGSM MAXM** is an experimental applied Machine Learning research project by **Syed Amir Hayat Kakakhel** focused on automated source code security risk estimation. Rather than relying on external black-box LLM APIs, MHGSM MAXM trains local, explainable models to classify **Python** and **JavaScript** code snippets as **safe**, **potentially vulnerable**, or **high-risk** with calibrated confidence scores.

> **Research Integrity Disclaimer:** MHGSM MAXM is an active ML research prototype — not a commercial production security scanner. All evaluation metrics are strictly governed by leakage-safe splits and near-duplicate filtering.

---

## Research & Engineering Milestones
- **Dataset Ingestion & Versioning (`M1`):** Reproducible YAML-driven dataset ingestion, schema validation, and immutable versioned dataset snapshots.
- **Leakage-Safe Data Preparation (`M2`):** Near-duplicate code deduplication, strict train/validation/test leakage prevention, and explainable static feature extraction.
- **Upcoming Research Roadmap (`M3–M6`):** Baseline classifiers with transparent evaluation reports, model versioning & local inference CLI, FastAPI prediction UI, Docker packaging, and academic research documentation.

---

## Research Collaboration & Inquiries
- **LinkedIn:** [linkedin.com/in/itsaami](https://linkedin.com/in/itsaami)
- **Email:** [itsaami42@gmail.com](mailto:itsaami42@gmail.com)
- **Portfolio:** [syedamir.com](https://syedamir.com/)
- **Back to Catalog:** [Main Showcase README](../README.md)
