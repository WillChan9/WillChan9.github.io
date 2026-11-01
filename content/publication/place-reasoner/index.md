---
title: 'PlaceReasoner-Beta: Reasoning-Driven Macro Placement and Benchmarking'

# Authors
authors:
  - Qiufeng Li
  - Chengxuan Wang
  - admin
  - Quan Cheng
  - Yihui Ren
  - Chia-Tung Ho
  - David Z. Pan
  - Tian Lan
  - Weidong Cao

date: '2026-09-18T00:00:00Z'

publishDate: '2026-09-18T00:00:00Z'

publication_types: ['paper-preprint']

publication: "**arXiv preprint**"
publication_short: "**arXiv preprint**"

abstract: 'Automated macro placement remains a fundamental challenge in VLSI physical design. Despite decades of research, existing approaches predominantly optimize hand-crafted proxy objectives, such as estimated wirelength, and typically produce placements through one-shot numerical optimization, limiting their ability to incorporate visual layout context, codified design expertise, and downstream physical-design feedback in a unified loop. We present PlaceReasoner-Beta, a verifier-guided multi-agent framework that reformulates macro placement as a closed-loop reasoning problem rather than black-box optimization. A vision-language model (VLM) planner generates candidate placements from the floorplan image, macro specifications, and connectivity structure; a geometric verifier enforces physical legality and expert placement principles; a physical verifier refines candidates using early implementation feedback; and a post-route optimizer further improves promising layouts using final PPA. To enable reproducible evaluation, we introduce PlaceReasoner-Bench, a fully open end-to-end benchmark built from open RTL designs, EDA tools, and technology libraries. It comprises 8 designs at two aspect ratios, yielding 16 tasks with fixed floorplans and I/O assignments, so methods differ only in macro positions and orientations and are evaluated using routed PPA and DRC rather than pre-route proxies. Across the benchmark, PlaceReasoner-Beta achieves the best timing among DRC-clean methods on all square tasks, reducing post-route TNS by 61.2% at 1:1 and 53.0% at 2:1 relative to the classical baseline field. It also shortens routed wirelength on most designs despite never explicitly optimizing it, demonstrating that reasoning over spatial structure under physical-design feedback can improve end-to-end layout quality beyond proxy-objective optimization.'

summary: 'A verifier-guided multi-agent framework that treats VLSI macro placement as closed-loop VLM reasoning, plus PlaceReasoner-Bench, an open end-to-end benchmark evaluated on routed PPA and DRC.'

research_areas:
  - agents

tags:
  - VLM Agents
  - VLSI Physical Design
  - Macro Placement
  - Benchmark

featured: false

url_pdf: 'https://arxiv.org/pdf/2609.21263'
links:
  - name: arXiv
    url: https://arxiv.org/abs/2609.21263
url_code: 'https://github.com/fenggev56/PlaceReasoner-Beta'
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

**PlaceReasoner-Beta** reformulates VLSI macro placement as a **closed-loop reasoning problem** rather than black-box proxy optimization: a VLM planner proposes placements from the floorplan image, macro specs, and connectivity, and a chain of verifiers feeds real physical-design results back into the loop.

**Key contributions:**

- A **verifier-guided multi-agent framework**: a VLM planner, a geometric verifier (legality and expert placement principles), a physical verifier (early implementation feedback), and a post-route optimizer (final PPA).
- **PlaceReasoner-Bench**, a fully open end-to-end benchmark — 8 designs × 2 aspect ratios = **16 tasks** with fixed floorplans and I/O — scored on **routed PPA and DRC** instead of pre-route proxies.
- Best timing among DRC-clean methods on all square tasks, cutting post-route **TNS by 61.2% (1:1) and 53.0% (2:1)** versus the classical baseline, and shorter routed wirelength on most designs without optimizing it explicitly.

## BibTeX

```bibtex
@misc{li2026placereasoner,
      title={PlaceReasoner-Beta: Reasoning-Driven Macro Placement and Benchmarking},
      author={Qiufeng Li and Chengxuan Wang and Rongqian Chen and Quan Cheng and Yihui Ren and Chia-Tung Ho and David Z. Pan and Tian Lan and Weidong Cao},
      year={2026},
      eprint={2609.21263},
      archivePrefix={arXiv},
      url={https://arxiv.org/abs/2609.21263},
}
```
