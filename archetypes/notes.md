---
title: "{{ replace .File.ContentBaseName "-" " " | title }}"
summary: "One sentence shown on the card."
date: {{ .Date }}
# Category (colored badge + filter): robotics | xr | agents | math | tools
note_category: agents
tags:
  - Keyword 1
  - Keyword 2
# Optional: folder names of related papers under content/publication/, e.g. [intent-score]
related_publications: []
math: true   # enables $...$ and $$...$$ (KaTeX)
toc: true    # "On this page" sidebar on wide screens
draft: true  # remove (or set false) to publish
---

## TL;DR

- What the reader will know after reading, in 2–3 bullets.

## Motivation

The problem, and why I looked into it.

## Core Idea

Intuition first, then the formula, e.g. $\mathcal{L} = -\log \frac{e^{s(x, y^+)}}{\sum_{y} e^{s(x, y)}}$.

## Details

Derivation, code, figures. Put images next to this file and embed with `![caption](figure.png)`.

## Pitfalls

What broke and what surprised me.

## References

- Papers and links.
