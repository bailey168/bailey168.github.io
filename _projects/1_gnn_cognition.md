---
layout: page
title: Predicting cognition from brain connectivity
description: Graph neural networks and ML models on UK Biobank neuroimaging (60,000+ participants)
importance: 1
category: research
related_publications: true
---

**Where:** TIGRlab, Centre for Addiction and Mental Health (CAMH) · MSc project, now continuing in my PhD

**Question.** How well can a person's brain connectivity network, measured with MRI, predict their cognitive function? And which kinds of models make the most of that information?

**What I did**

- Used neuroimaging-derived brain connectivity data from more than 60,000 UK Biobank participants
- Developed **graph neural networks** and **autoencoders** in PyTorch / PyTorch Geometric that treat each brain as a graph
- Benchmarked them against classical machine learning models (Elastic Net, PLS regression, XGBoost)
- Presented the work at ARIA 2025, where I was selected as one of 2 featured presenters out of a 120-person cohort, and at SOBP 2026

**Tools:** Python, PyTorch, PyTorch Geometric, scikit-learn, XGBoost

<!-- TODO: add a figure (save it in assets/img/ and use the figure.liquid include, see docs/CUSTOMIZE.md) -->

### Related work

{% cite ng2026gnn ng2026sobp ng2025aria %}
