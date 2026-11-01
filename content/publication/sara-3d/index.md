---
title: 'Onboard 3D Spatial Reasoning for Safe and Interactive Language-Guided UAV Planning'

authors:
  - admin
  - Beomyeol Yu
  - Jingshuo Li
  - Ruijie Li
  - Zeyu Fang
  - Yiwen Liang
  - Chuchu Chen
  - Weidong Cao
  - Taeyoung Lee
  - Mahdi Imani
  - Tian Lan

date: '2026-12-18T00:00:00Z'

publishDate: '2026-12-18T00:00:00Z'

publication_types: ['paper-preprint']

publication: "**arXiv preprint**"
publication_short: "**arXiv preprint**"

abstract: 'We present SARA-3D, a single language model that lets an indoor drone follow natural-language requests: it understands the room in 3D, plans its own flight, and asks when a request is ambiguous. Its 3D encoder captures the room''s occupied and free space, and every object''s shape, appearance, extent, and the places from which it can be approached, landed on, or viewed. Given an instruction, it reasons before it acts, writing the target object and the waypoints of each flight leg as a short chain that the drone then flies. When a request is ambiguous, several candidate plans receive similar probability from the planner; a small calibration head reads these probabilities, and SARA-3D asks the user to choose among the plans, one question per open decision, until the plan is unique, and then flies it. The model is trained in four stages: spatial question answering, imitating expert plans, waypoint-level reinforcement learning with geometric rewards, and fitting the calibration head on the frozen planner. The planning model runs on a Jetson Orin Nano Super that is deployable on the drone. On held-out scenes, it completes 87.2% of flight tasks, and clarification helps it follow the user''s intended plan. In 41 real flights across three scanned scenes, it completes 73.2% of tasks.'

summary: 'SARA-3D, a single onboard language model that lets an indoor drone understand the room in 3D, plan its own flight from natural-language requests, and ask when a request is ambiguous.'

research_areas:
  - robotics
  - agents

tags:
  - Drone Planning
  - 3D Spatial Reasoning
  - Language-Guided Navigation

featured: false

url_pdf: ''
links:
  - name: arXiv
    url: https://arxiv.org/abs/2612.30970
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

**SARA-3D** is a single language model that lets an indoor drone follow natural-language requests: it understands the room in 3D, plans its own flight, and asks when a request is ambiguous — all running onboard on a Jetson Orin Nano Super.

**Key contributions:**

- A **3D encoder** capturing occupied/free space plus each object's shape, appearance, extent, and approach/landing/viewing affordances.
- **Reason-then-act planning** that writes the target object and per-leg waypoints as a short chain the drone flies.
- A **calibration head** that detects ambiguity from plan probabilities and asks one clarifying question per open decision until the plan is unique.
- Four-stage training: spatial QA, expert-plan imitation, waypoint-level RL with geometric rewards, and calibration fitting.
- **87.2%** task completion on held-out scenes and **73.2%** across 41 real flights in three scanned scenes.

<figure>
  <img src="flights.png" alt="Real and simulated SARA-3D flights" />
  <figcaption>Real flights in a motion-capture lab (left) and simulated flights in held-out scenes (right).</figcaption>
</figure>

## BibTeX

```bibtex
@misc{chen2026onboard,
  title={Onboard 3D Spatial Reasoning for Safe and Interactive Language-Guided UAV Planning},
  author={Rongqian Chen and Beomyeol Yu and Jingshuo Li and Ruijie Li and Zeyu Fang and Yiwen Liang and Chuchu Chen and Weidong Cao and Taeyoung Lee and Mahdi Imani and Tian Lan},
  year={2026},
  eprint={2612.30970},
  archivePrefix={arXiv},
  url={https://arxiv.org/abs/2612.30970},
}
```
