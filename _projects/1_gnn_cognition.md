---
layout: page
title: Predicting cognition from brain connectivity
description: Machine learning, autoencoders, and graph neural networks on UK Biobank brain imaging (65,000+ participants)
importance: 1
---

**Affiliation:** Translational Imaging-Genetics Laboratory (TIGRLab), Centre for Addiction and Mental Health (CAMH) · MSc project, continuing in my PhD · Manuscript under review · Presented at ARIA 2025 (featured presenter) and SOBP 2026<br>
**Code:** [github.com/bailey168/MIND_models](https://github.com/bailey168/MIND_models)<br>
**Preprint:** [Research Square](https://doi.org/10.21203/rs.3.rs-11825410/v1)

## Background

Cognitive ability varies widely between adults, and cognitive deficits are common across psychiatric and neurological disorders. It is still unclear which brain imaging features, and which kinds of models, best predict cognition. We compared classical machine learning and deep learning models side by side in the UK Biobank imaging cohort, with more than 65,000 participants.

## Approach

- **Targets:** four cognitive tests: fluid intelligence, paired associate learning, symbol digit substitution, and trail making
- **Predictors:** demographics alone, or combined with cortical thickness, Morphometric INverse Divergence structural similarity (regional averages or full networks), or resting-state functional connectivity from 21 or 55 independent component analysis components
- **Models:** elastic net linear regression, partial least squares regression, and XGBoost; age-guided autoencoders with multilayer perceptron regression; and graph neural networks, interpreted with regression coefficients, SHAP, and GNNExplainer

**Structural similarity pipeline.** We built a parallel Python pipeline, run on a SLURM cluster, that computes Morphometric INverse Divergence structural similarity networks for UK Biobank participants. It uses five FreeSurfer features: volume, surface area, cortical thickness, sulcal depth, and curvature.

{% include figure.liquid path="assets/img/publication_preview/gnn.jpg" class="img-fluid" zoomable=true alt="Diagram of the predictor sets, model types, cognitive targets, and interpretation methods" caption="Study overview. (A) Predictors, models, cognitive tests, and interpretation methods. (B) Graph neural network. (C) Age-guided autoencoder." %}

## Findings

- Functional connectivity predicted cognition best, and the finer-grained 55-component independent component analysis functional connectivity performed best on all four tests
- Elastic net linear regression achieved the strongest overall performance, with partial least squares regression and XGBoost close behind. The autoencoders and graph neural networks did not improve on these classical models
- Most feature sets plateaued after several thousand participants, while 55-component independent component analysis functional connectivity kept improving with more data
- Predictive features were spread across large-scale brain networks, including the default mode, attention, and frontoparietal networks

In a follow-up project, we used [reinforcement learning to sparsify these brain graphs](/projects/2_rl_graph_sparsification/).

**Tools:** Python, PyTorch, PyTorch Geometric, scikit-learn, XGBoost, Optuna, SHAP, FreeSurfer, SLURM
