---
layout: page
title: Brain graph sparsification with reinforcement learning
description: A deep reinforcement learning agent that prunes brain connectivity graphs to improve cognitive prediction and interpretability
importance: 2
---

**Course:** ECE1508 Reinforcement Learning, University of Toronto (PhD) · In progress, manuscript in preparation

## Background

Resting-state functional connectivity can be represented as a graph, with brain networks as nodes and their connections as edges. Graph neural networks can predict cognition from these graphs, but the graphs are dense, and it is hard to tell which connections drive the predictions. In [our earlier work](/projects/1_gnn_cognition/), removing any connections from the functional connectivity graphs made graph neural network predictions worse. A previous study used reinforcement learning to remove whole nodes from brain connectivity graphs before graph neural network classification and observed better classification of mild cognitive impairment, although in a small sample.

We use deep reinforcement learning to remove individual edges instead, with two aims: improving graph neural network prediction of cognition, and producing sparser graphs that are easier to interpret.

## Approach

- **Agent:** a proximal policy optimization agent decides, for each participant's functional connectivity graph, which edges to keep or remove
- **Predictor:** a graph neural network predicts cognitive performance from the pruned graph
- **Reward:** prediction accuracy, plus an optional sparsity term to study the trade-off between accuracy and graph size
- **Data:** UK Biobank resting-state functional connectivity and four cognitive tests, starting with 21-node graphs on a subset of participants before scaling to 55-node graphs and the full cohort
- **Baselines:** random edge removal, edge-weight thresholding, and an existing learning-based sparsification method

## Expected outputs

A sparsification framework, a comparison of prediction accuracy and graph sparsity across methods, and the brain networks that are consistently kept across participants, compared with the neuroimaging literature.

**Tools:** Python, PyTorch, PyTorch Geometric, Optuna
