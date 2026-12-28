<p align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner_GitHub_DAPS-Model_dark1.jpg">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner_GitHub_DAPS-Model_light1.jpg">
    <img alt="The DAPS Model: Dual-Axis Progressive Sequence & Two-Tier AI Scaffolding" src="assets/banner_GitHub_DAPS-Model_light1.jpg" width="100%">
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

This repository hosts the finalized **17-page v1.0 Reference Manual**, standalone diagrams, copy-paste LMS templates, pre-launch QA checklists, and a **semi-automated DAPS + OQRA v3 assignment design workflow** for a modular architecture that **separates how a course is structured from how AI is used**:

1. **Layer 1 — The Dual-Axis Progressive Sequence (DAPS) Model *(Tool-Agnostic Structural Core)*:** Pairs within-module **Frame → Apply → Integrate (FAI)** sequencing along the horizontal axis with **Cross-Module Milestone Accumulation** along the vertical axis—including a deliberate **Late-Semester Phase Pivot** (`Apply → Integrate → Peer Critique`) for prototyping and capstone showcases.
2. **Layer 2 — The Two-Tier AI Scaffolding Layer *(Pedagogical Overlay)*:** Maps **Raw**, **Assistive**, and **Augmented Mastery** tiers onto DAPS assignments, pairing required **Tier 1 Core Embedded AI Workflows** (*Proficient*, 80–90%) with optional **Tier 2 Linked Mastery Pathways** (*Exemplary*, 95–100%) anchored by mandatory human-in-the-loop verification.

---

## Quick Access: Repository Contents

| Resource | Path | Purpose |
| :--- | :--- | :--- |
| **Complete Reference Manual (PDF, 17 pp.)** | [`manual/DAPS_Model_and_Two_Tier_AI_Scaffolding_v1.0.pdf`](manual/DAPS_Model_and_Two_Tier_AI_Scaffolding_v1.0.pdf) | Full 10-section framework, 6-step conversion blueprint, FIN 6515 case study, DAPS–OQRA v3 workflow, and adaptation toolkits |
| **Universal LMS Assignment Template** | [`templates/universal-assignment-template.md`](templates/universal-assignment-template.md) | Discipline-agnostic Canvas/LMS assignment skeleton with Tier 1 & Tier 2 AI callouts |
| **3-Tier Mastery Rubric & Governance** | [`templates/3-tier-mastery-rubric.md`](templates/3-tier-mastery-rubric.md) | 100-point analytic rubric, point-scaling guide, verification notes, and anti-siloing rules |
| **Pre-Launch QA Checklist** | [`checklists/pre-launch-qa-checklist.md`](checklists/pre-launch-qa-checklist.md) | Interactive conversion & Quality Matters / USF Green & Gold compliance checklist |
| **Standalone Diagrams (300 DPI PNG)** | [`assets/`](assets/) | Slide- and manuscript-ready exports of Figure 1 (DAPS Model), Figure 2 (Two-Tier AI Layer), and light/dark banners |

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

## AI-Assisted DAPS Assignment Design Workflow (DAPS + OQRA v3)

### Figure 3 — Three Step DAPS-OQRA Workflow

![Figure 1: Dual-Axis Progressive Sequence (DAPS) Model](assets/fig3-three-step-daps-oqra-workflow.png)

New in the finalized manual (**Section 9, pp. 15–17**), you can move from a blank page—or an existing 16-week Canvas shell—to a complete, content-grounded DAPS assignment blueprint in minutes by pairing this manual with [**OQRA v3 (Online Quality Review Assistant)**](https://github.com/DrKeLearning/online-quality-review-assistant):

1. **Step 1 — One-Click Canvas Course Content Extraction:** Run the `Run_OQRA_Extractor.bat` Canvas REST API script in OQRA v3 to export your live course structure, modules, pages, and syllabus into clean, AI-ready Markdown (`.md`) files in under a minute.
2. **Step 2 — Feed Course Content & DAPS Framework to OQRA:** Upload both your extracted Canvas course `.md` file(s) and [`DAPS_Model_and_Two_Tier_AI_Scaffolding_v1.0.pdf`](manual/DAPS_Model_and_Two_Tier_AI_Scaffolding_v1.0.pdf) together into OQRA.
3. **Step 3 — Generate a DAPS-Aligned Assignment Blueprint:** Use the ready-to-copy prompts below to generate a course-specific blueprint and expand any module into student-facing Canvas pages and 3-tier rubrics while keeping the instructor firmly in the driver's seat.

<details>
<summary><strong>Click to Copy: Ready-to-Use DAPS–OQRA Blueprint & Module Expansion Prompts (Section 9.1)</strong></summary>

#### Prompt 1 — Full-Course DAPS Assignment Blueprint

```text
Act as an instructional designer applying the attached DAPS Model & Two-Tier AI Scaffolding Manual to the attached Canvas course Markdown file(s).

First, analyze all uploaded course content—including syllabus details, module topics, readings, and learning objectives—to ground every recommendation strictly in this course. Then, generate a complete DAPS Assignment Blueprint containing:
1. Cross-Module Milestone Spine (Vertical Axis): Map a cumulative project sequence across all course modules, including the late-semester phase pivot and final showcase.
2. Within-Module FAI Loop (Horizontal Axis): For each module, propose a sequenced Frame (discussion), Apply (hands-on lab or activity), and Integrate (project milestone) task explicitly aligned to that module's extracted content and objectives.
3. Two-Tier AI Scaffolding: Specify where students should demonstrate Raw, Assistive, or Augmented Mastery, and indicate where to link core Student AI Guide (SAIG) workflows.
4. Draft Assessment Criteria: Provide a concise 3-tier rubric outline aligned to the module objectives and visible-learning evidence.

Present the blueprint in a structured module-by-module table, flag any content-to-objective alignment gaps you detect, and finish by asking which module I want to expand into a Canvas-ready assignment page and full 3-tier rubric first.
```

#### Prompt 2 — Expand a Specific Module into Canvas-Ready Pages

```text
Expand Module 1 from the blueprint above into complete, student-facing Canvas assignment pages for the Frame, Apply, and Integrate tasks, each with step-by-step instructions, explicit AI-use boundaries, and a 3-tier rubric.
```

</details>

---

## Worked Institutional Applications

* **FIN 6515: Quantitative Investments *(Graduate Online Redesign, USF)*** — Full 8-module DAPS transformation matrix and Modules 1–3 horizontal micro-sequence (`Discussion` → `Finance Lab` → `Project Milestone`) culminating in a constrained 20-stock portfolio optimization pitch, with Module 9 preserved as a Raw Mastery exam. *(See Section 8 of the PDF manual.)*
* **CCJ 4933: AI in Criminal Justice System *(Undergraduate New Course Development, USF)*** — Parallel DAPS implementation pairing scaffolded project milestones with a Shark Tank–style final pitch showcase.

---

## Companion Open-Access EdTech Ecosystem

This manual integrates with a broader suite of open-access instructional design and AI pedagogy resources developed by Dr. Koichi Sato *(see Section 10 of the PDF manual)*:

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

> Sato, K. (2026). *The Dual-Axis Progressive Sequence (DAPS) Model: Combining Within-Module Frame–Apply–Integrate (FAI) Sequencing, Cross-Module Milestone Accumulation, and a Two-Tier AI Scaffolding Layer for AI-Infused Course Design* (Version 1.0). Innovative Education, University of South Florida. https://doi.org/10.5281/zenodo.25670338

### BibTeX

```bibtex
@manual{sato2026daps,
  author       = {Sato, Koichi},
  title        = {The Dual-Axis Progressive Sequence (DAPS) Model: Combining Within-Module Frame-Apply-Integrate (FAI) Sequencing, Cross-Module Milestone Accumulation, and a Two-Tier AI Scaffolding Layer for AI-Infused Course Design},
  year         = {2026},
  month        = dec,
  version      = {1.0},
  organization = {Innovative Education, University of South Florida},
  doi          = {10.5281/zenodo.25670338},
  url          = {https://github.com/DrKeLearning/daps-model}
}
```

---

## Open Use, Adaptation & Feedback

Licensed under **Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)**. Faculty, instructional designers, and Centers for Teaching and Learning are welcome to fork, adapt, and deploy these templates for non-commercial educational use with attribution.

* **Questions, Pilot Collaborations, or SAIG Access:** Contact **Koichi Sato, Ed.D.** at `ksato@usf.edu`
* **Publication & Updates:** [eLearning Expert on Substack](https://elearningexpert.substack.com/)
