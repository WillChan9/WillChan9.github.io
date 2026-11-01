---
title: "Reasoning Knowledge-Gap in Drone Planning via LLM-based Active Elicitation"

# Authors
authors:
  - Zeyu Fang
  - Beomyeol Yu
  - Cheng Liu
  - Zeyuan Yang
  - admin
  - Yuxin Lin
  - Mahdi Imani
  - Tian Lan

date: '2026-02-12'
doi: ''

# Schedule page publish date (NOT publication's date).
# Use past date so Hugo includes it (Hugo excludes future-dated content by default)
publishDate: '2026-02-14T00:00:00Z'

# Publication type.
publication_types: ['paper-conference']

# Publication name and optional abbreviated publication name.
publication: "**AAAI 2026 Spring Symposium**"
publication_short: "**AAAI 2026 Spring Symposium**"

abstract: 'Human-AI joint planning in Unmanned Aerial Vehicles (UAVs) typically relies on control handover when facing environmental uncertainties, which is often inefficient and cognitively demanding for non-expert operators. To address this, we propose a novel framework that shifts the collaboration paradigm from control takeover to active information elicitation. We introduce the Minimal Information Neuro-Symbolic Tree (MINT), a reasoning mechanism that explicitly structures knowledge gaps regarding obstacles and goals into a queryable format. By leveraging large language models, our system formulates optimal binary queries to resolve specific ambiguities with minimal human interaction. We demonstrate the efficacy of this approach through a comprehensive workflow integrating a vision-language model for perception, voice interfaces, and a low-level UAV control module in both high-fidelity NVIDIA Isaac simulations and real-world deployments. Experimental results show that our method achieves a significant improvement in the success rate for complex search-and-rescue tasks while significantly reducing the frequency of human interaction compared to exhaustive querying baselines.'

# Summary. An optional shortened abstract.
summary: 'Accepted at AAAI 2026 Spring Symposium. LLM-based active elicitation with MINT for drone planning under uncertainty; validated in Isaac Sim and real-world UAV deployments.'

research_areas:
  - robotics
  - agents

tags:
  - Drone Planning
  - Agent

# Display this page in the Featured widget?
featured: false

url_pdf: 'uploads/Reasoning_Knowledge-Gap_in_Drone_Planning_via_LLM-based_Active_Elicitation.pdf'
links:
  - name: arXiv
    url: https://arxiv.org/abs/2603.07824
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

Instead of handing over control when a drone runs into uncertainty, this work makes the drone **ask the right (minimal) questions**: the MINT tree structures its knowledge gaps, and an LLM turns them into optimal binary queries for the human operator.

**Key contributions:**

- **MINT (Minimal Information Neuro-Symbolic Tree)**: a reasoning mechanism that explicitly structures knowledge gaps about obstacles and goals into a queryable format.
- LLM-formulated **optimal binary queries** that resolve specific ambiguities with minimal human interaction.
- A complete workflow — VLM perception, voice interface, low-level UAV control — validated in **NVIDIA Isaac simulation and real-world deployments**, significantly improving search-and-rescue success rates while reducing human interaction frequency.

## BibTeX

```bibtex
@misc{fang2026reasoning,
      title={Reasoning Knowledge-Gap in Drone Planning via LLM-based Active Elicitation},
      author={Zeyu Fang and Beomyeol Yu and Cheng Liu and Zeyuan Yang and Rongqian Chen and Yuxin Lin and Mahdi Imani and Tian Lan},
      year={2026},
      eprint={2603.07824},
      archivePrefix={arXiv},
      url={https://arxiv.org/abs/2603.07824},
}
```
