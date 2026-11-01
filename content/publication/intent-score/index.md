---
title: 'COMPASS: Cross-OS Modeling of Plan-Aware State–Action Geometry for Computer-Use Agents'

# Authors
authors:
  - admin
  - Yu Li
  - Zeyu Fang
  - Sizhe Tang
  - Weidong Cao
  - Tian Lan

date: '2026-04-06T00:00:00Z'

publishDate: '2026-04-06T00:00:00Z'

publication_types: ['paper-conference']

publication: "**AAAI 2027**"
publication_short: "**AAAI 2027**"

abstract: 'Computer-Use Agents (CUAs) use large language models to execute GUI operations on desktop environments, yet a single wrongly committed action may cascade through the rest of the task. Existing work to boost CUA performance often requires additional language models or environment copies to evaluate multiple candidate actions. We propose COMPASS, which casts action evaluation as learning a bipartite state-action coupling geometry over state and action encodings, from 398K offline GUI interaction steps spanning three operating systems. A relevance loss (symmetric InfoNCE) builds the global structure of the geometry, placing actions near the states in which they apply, and a correctness loss (margin ranking) locally separates correct actions from plausible alternatives. Each candidate’s planning intent enters the action encoder, so candidates with similar surface actions but different rationales receive different scores. At deployment, the coupling weight tilts the planner’s proposal toward higher-scoring candidates, optimally balancing estimated reward against fidelity to the planner; taking the top candidate is the limit of this tilt. Deployed as a 13M-trainable-parameter re-ranker on OSWorld, whose tasks are unseen during training, COMPASS raises task success for every planner backbone and agent framework we evaluate.'

summary: 'Accepted at AAAI-27. A lightweight plan-aware action scorer that learns a cross-OS state–action coupling geometry and re-ranks candidate GUI actions for computer-use agents, validated on OSWorld.'

research_areas:
  - agents

tags:
  - Computer-Use Agents
  - Reward Model
  - GUI Agents

featured: false

url_pdf: 'uploads/intentScore.pdf'
links:
  - name: arXiv
    url: https://arxiv.org/abs/2604.05157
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

**COMPASS** (accepted at **AAAI-27**) is a lightweight, plan-aware action scorer that evaluates candidate GUI actions *before* they are executed — catching the wrongly committed actions that computer-use agents would otherwise cascade through the rest of a task, without extra language models or environment copies. Trained on **398K** offline GUI interaction steps across three operating systems.

**Key contributions:**

- Casts action evaluation as learning a bipartite **state–action coupling geometry**: a relevance loss (**symmetric InfoNCE**) builds its global structure, and a correctness loss (**margin ranking**) locally separates correct actions from plausible alternatives.
- A plan-aware action encoder that embeds each candidate's **planning intent**, so candidates with similar surface actions but different rationales receive different scores.
- A principled deployment rule: the coupling weight **tilts the planner's proposal** toward higher-scoring candidates, optimally trading off estimated reward against planner fidelity (top-1 re-ranking is its limit).
- Deployed as a **13M-trainable-parameter** re-ranker on OSWorld (tasks unseen during training), raising task success for **every planner backbone and agent framework** evaluated.

## BibTeX

```bibtex
@inproceedings{chen2027compass,
      title={COMPASS: Cross-OS Modeling of Plan-Aware State--Action Geometry for Computer-Use Agents},
      author={Rongqian Chen and Yu Li and Zeyu Fang and Sizhe Tang and Weidong Cao and Tian Lan},
      booktitle={Proceedings of the AAAI Conference on Artificial Intelligence},
      year={2027},
      url={https://arxiv.org/abs/2604.05157},
}
```
