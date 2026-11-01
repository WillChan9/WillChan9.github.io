---
title: 'PlaceReasoner-Pro: An 8B Open-Weight Reasoning Model for Frontier-Level VLSI Macro Placement'

# Authors
authors:
  - Qiufeng Li
  - Chengxuan Wang
  - Quan Cheng
  - admin
  - Yihui Ren
  - Chia-Tung Ho
  - David Z. Pan
  - Tian Lan
  - Weidong Cao

date: '2026-12-17T00:00:00Z'

publishDate: '2026-12-17T00:00:00Z'

publication_types: ['paper-conference']

publication: "**ICLR 2027**"
publication_short: "**ICLR 2027**"

abstract: 'Reasoning-driven agents have substantially advanced VLSI (i.e., chip) macro placement, but their reliance on proprietary frontier models raises severe concerns on confidentiality, specialization, and inference cost. We present PlaceReasoner-Pro, an 8B open-weight vision-language model for macro placement, trained with supervision that moves step by step from cheap geometric checks to the true objective: post-route power, performance, and area (PPA). Because real designs are proprietary and each place-and-route (P&R) run is expensive, we first build a circuit-agnostic synthetic environment that generates realistic floorplans (core outlines, macro sizes, and pin sides) and automatically verifies that a placement is complete, inside the core, and overlap-free; it yields 10K verified, reasoning-annotated placements for supervised fine-tuning. Two-stage reinforcement learning then refines the model: 1) Stage-I uses this verifier as the reward to make placements geometrically legal, raising overlap-free placement from 78.1% to 90.9%; and 2) Stage-II runs every candidate through a full OpenROAD P&R flow and uses the measured PPA as the reward, improving total negative slack (TNS) over Stage-I on 13 of 16 benchmark tasks. On these 16 tasks, PlaceReasoner-Pro achieves timing comparable to Claude Opus 4.8 in the same harness (7 vs. 7 wins on worst negative slack, 7 vs. 9 on TNS) while running entirely on premises. Our results show that compact, domain-specialized small models can approach frontier-level macro placement without relying on proprietary inference.'

summary: 'Accepted at ICLR 2027. An 8B open-weight VLM for VLSI macro placement, trained with SFT and two-stage RL that moves from geometric verifier rewards to real post-route PPA, approaching frontier-model timing while running fully on premises.'

research_areas:
  - agents

tags:
  - VLM Agents
  - VLSI Physical Design
  - Macro Placement
  - Reinforcement Learning

featured: false

url_pdf: ''
url_code: ''
url_dataset: ''
url_poster: ''
url_project: ''
url_slides: ''
url_source: ''
url_video: ''

projects: []
slides: ""
---

## TL;DR

**PlaceReasoner-Pro** (accepted at **ICLR 2027**) is an **8B open-weight** vision-language model for VLSI macro placement. It reaches timing comparable to a proprietary frontier model on the same harness while running **entirely on premises**, so design data never leaves the company.

**Key contributions:**

- A **circuit-agnostic synthetic environment** that generates realistic floorplans (core outlines, macro sizes, pin sides) and automatically verifies placements, yielding **10K verified, reasoning-annotated** placements for supervised fine-tuning.
- **Two-stage RL** that moves supervision step by step toward the true objective:
  - **Stage I** uses the geometric verifier as the reward, raising overlap-free placement from **78.1% to 90.9%**.
  - **Stage II** runs every candidate through a full **OpenROAD place-and-route** flow and rewards measured PPA, improving TNS over Stage I on **13 of 16** benchmark tasks.
- On 16 tasks, timing comparable to Claude Opus 4.8 in the same harness: **7 vs. 7** wins on WNS and **7 vs. 9** on TNS.

This builds on [PlaceReasoner-Beta](/publication/place-reasoner/), which used proprietary frontier models as the planner.

## BibTeX

```bibtex
@inproceedings{li2027placereasonerpro,
      title={PlaceReasoner-Pro: An 8B Open-Weight Reasoning Model for Frontier-Level VLSI Macro Placement},
      author={Qiufeng Li and Chengxuan Wang and Quan Cheng and Rongqian Chen and Yihui Ren and Chia-Tung Ho and David Z. Pan and Tian Lan and Weidong Cao},
      booktitle={International Conference on Learning Representations (ICLR)},
      year={2027},
}
```
