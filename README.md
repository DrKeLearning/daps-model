<p align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner_GitHub_DAPS-Model_dark1.jpg">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner_GitHub_DAPS-Model_light1.jpg">
    <img alt="OQRA Logo" src="images/oqra-logo-light.png" width="100%">
  </picture>
</p>

# The Dual-Axis Progressive Sequence (DAPS) Model & Two-Tier AI Scaffolding Layer

[![Version](https://img.shields.io/badge/version-1.0-003040.svg)](manual/DAPS_Model_and_Two_Tier_AI_Scaffolding_v1.0.pdf)
[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC_BY--NC_4.0-1070A0.svg)](LICENSE.md)
[![Open Educational Resource](https://img.shields.io/badge/OER-Higher_Ed_Instructional_Design-B07B23.svg)](#open-use-adaptation--feedback)
[![DOI](https://zenodo.org/badge/github/1513039638.svg)](https://doi.org/10.5281/zenodo.25670338)

**A Modular, Open-Access Reference Manual & Implementation Toolkit for Instructional Designers and Higher Education Faculty**

*By Koichi Sato, Ed.D. (Dr. eLearning) — Learning Designer, Innovative Education, University of South Florida (St. Petersburg Campus)*

---

## Overview

Online and hybrid courses routinely face two structural bottlenecks: **disconnected weekly assignments** that never build toward major deliverables, and **mid-semester "cold starts"** where capstone projects launch too late for meaningful iteration. Layering generative AI onto a fragmented course structure pushes instructors toward either unenforceable bans or unstructured permissions that reward passive copy-pasting.

This repository hosts the complete **v1.0 Reference Manual**, standalone figures, copy-paste LMS templates, and pre-launch QA checklists for a modular architecture that **separates how a course is structured from how AI is used**:

1. **Layer 1 — The Dual-Axis Progressive Sequence (DAPS) Model *(Tool-Agnostic Structural Core)*:** Pairs within-module **Frame → Apply → Integrate (FAI)** sequencing along the horizontal axis with **Cross-Module Milestone Accumulation** along the vertical axis—including a deliberate **Late-Semester Phase Pivot** (`Apply → Integrate → Peer Critique`) for prototyping and capstone showcases.
2. **Layer 2 — The Two-Tier AI Scaffolding Layer *(Pedagogical Overlay)*:** Maps **Raw**, **Assistive**, and **Augmented Mastery** tiers onto DAPS assignments, pairing required **Tier 1 Core Embedded AI Workflows** (*Proficient*, 80–90%) with optional **Tier 2 Linked Mastery Pathways** (*Exemplary*, 95–100%) anchored by mandatory human-in-the-loop verification.

---

## Quick Access: Repository Contents

| Resource | Path | Purpose |
| :--- | :--- | :--- |
| **Complete Reference Manual (PDF, 15 pp.)** | [`manual/DAPS_Model_and_Two_Tier_AI_Scaffolding_v1.0.pdf`](manual/DAPS_Model_and_Two_Tier_AI_Scaffolding_v1.0.pdf) | Full theoretical framework, 6-step conversion blueprint, FIN 6515 case study, and companion toolkits |
| **Universal LMS Assignment Template** | [`templates/universal-assignment-template.md`](templates/universal-assignment-template.md) | Discipline-agnostic Canvas/LMS assignment skeleton with Tier 1 & Tier 2 AI callouts |
| **3-Tier Mastery Rubric & Governance** | [`templates/3-tier-mastery-rubric.md`](templates/3-tier-mastery-rubric.md) | 100-point analytic rubric, point-scaling guide, verification notes, and anti-siloing rules |
| **Pre-Launch QA Checklist** | [`checklists/pre-launch-qa-checklist.md`](checklists/pre-launch-qa-checklist.md) | Interactive conversion & Quality Matters / USF Green & Gold compliance checklist |
| **Standalone Diagrams (300 DPI PNG)** | [`assets/`](assets/) | Slide- and manuscript-ready exports of Figure 1 (DAPS Model) and Figure 2 (Two-Tier AI Layer) |

---

## Visual Architecture

### Figure 1 — Layer 1: The Dual-Axis Progressive Sequence (DAPS) Model

![Figure 1: Dual-Axis Progressive Sequence (DAPS) Model](assets/fig1-daps-model.png)

* **Horizontal Axis (FAI Loop):** Core modules flow sequentially from **Frame** (`Discussion #`) → **Apply** (`Hands-On Activity #` / `Domain Lab #`) → **Integrate** (`Project Milestone #`). Every phase produces an input consumed by the next phase inside the same week.
* **Vertical Axis (Milestone Spine):** Eliminates mid-semester cold starts by launching a low-stakes `Project Milestone 1` in Week 1 and scaling cleanly across 16-week semesters or accelerated 8–10 week terms.
* **Late-Semester Phase Pivot:** During prototyping (Week 14 / Module 7) and capstone showcase delivery (Week 16 / Module 8), the loop pivots to **Apply → Integrate → Peer Critique** so peer discussions evaluate working prototypes and final presentations (asynchronous video, live presentation, or Shark Tank–style pitch).

---

### Figure 2 — Layer 2: Two-Tier AI Scaffolding & Mastery Architecture

![Figure 2: Two-Tier AI Scaffolding and Mastery Architecture](assets/fig2-two-tier-ai-scaffolding.png)

| Mastery Tier | Permitted AI Role | DAPS Mapping | Verification Requirement |
| :--- | :--- | :--- | :--- |
| **Raw Mastery** | Strictly prohibited | Knowledge Checks, midterms, proctored exams | Closed-resource / proctored settings |
| **Assistive AI** | Sparring, counterexamples, red-teaming, clarity checks | **Frame** (`Discussions`) & Peer Critique | Human-first draft + **3-Line AI Verification Note** |
| **Augmented AI** | Code/formula skeletons, debugging, synthesis, visuals, Q&A sims | **Apply** (`Hands-On / Labs`) & **Integrate** (`Milestones`) | Primary cross-check + **½-Page Verification Debrief** |

---

## Worked Institutional Applications

* **FIN 6515: Quantitative Investments *(Graduate Online Redesign, USF)*** — Full 8-module DAPS transformation matrix and Modules 1–3 horizontal micro-sequence (`Discussion` → `Finance Lab` → `Project Milestone`) culminating in a constrained 20-stock portfolio optimization pitch, with Module 9 preserved as a Raw Mastery exam. *(See Section 8 of the PDF manual.)*
* **CCJ 4933: AI in Criminal Justice System *(Undergraduate New Course Development, USF)*** — Parallel DAPS implementation pairing scaffolded project milestones with a Shark Tank–style final pitch showcase.

---

## Companion Open-Access EdTech Ecosystem

This manual integrates with a broader suite of open-access instructional design and AI pedagogy resources developed by Dr. Koichi Sato:

| Tool / Resource | Description | Link |
| :--- | :--- | :--- |
| **OQRA v3 (Online Quality Review Assistant)** | 1-click Canvas REST API extraction & 50-standard USF Green & Gold / QM AI diagnostic co-pilot | [GitHub Repository](https://github.com/DrKeLearning/online-quality-review-assistant) |
| **ClassMatch** | Agentic no-code student project team matchmaking web app blueprint built in Google AI Studio | [GitHub Repository](https://github.com/DrKeLearning/ClassMatch) |
| **Multimodal Video Evaluator (MVE)** | Open AI-driven workflow & 126-guideline knowledgebase for automated instructional video QA | [GitHub Repository](https://github.com/DrKeLearning/multimodal-video-evaluator) |
| **Student AI Guide (SAIG)** | 24-workflow Canvas module spanning Research, Study Aids, AI Coaching, Writing, Presentation, & Media Creation | Contact `ksato@usf.edu` |
| **eLearning Expert (Substack)** | Centralized publication for EdTech frameworks, pedagogical AI articles, and practitioner toolkits | [elearningexpert.substack.com](https://elearningexpert.substack.com/) |

---

## Citation

If you use or adapt the DAPS Model, Two-Tier AI Scaffolding Layer, or templates in your courses, workshops, or scholarship, please cite:

### APA 7th Edition

> Sato, K. (2026). *The Dual-Axis Progressive Sequence (DAPS) Model: Combining Within-Module Frame–Apply–Integrate (FAI) Sequencing, Cross-Module Milestone Accumulation, and a Two-Tier AI Scaffolding Layer for AI-Infused Course Design* (Version 1.0). Innovative Education, University of South Florida. [Insert DOI / Repository URL]

### BibTeX

```bibtex
@manual{sato2026daps,
  author       = {Sato, Koichi},
  title        = {The Dual-Axis Progressive Sequence (DAPS) Model: Combining Within-Module Frame-Apply-Integrate (FAI) Sequencing, Cross-Module Milestone Accumulation, and a Two-Tier AI Scaffolding Layer for AI-Infused Course Design},
  year         = {2026},
  month        = dec,
  version      = {1.0},
  organization = {Innovative Education, University of South Florida},
  url          = {[https://github.com/DrKeLearning/daps-model](https://github.com/DrKeLearning/daps-model)}
}
```

---

## Open Use, Adaptation & Feedback

Licensed under **Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)**. Faculty, instructional designers, and Centers for Teaching and Learning are welcome to fork, adapt, and deploy these templates for non-commercial educational use with attribution.

* **Questions, Pilot Collaborations, or SAIG Access:** Contact **Koichi Sato, Ed.D.** at `ksato@usf.edu`
* **Publication & Updates:** [eLearning Expert on Substack](https://elearningexpert.substack.com/)
