---
layout: page
title: Brain graph sparsification with reinforcement learning
description: Testing whether a deep reinforcement learning agent can prune brain connectivity graphs while preserving cognitive prediction (65,000+ participants)
importance: 2
---

**Course:** ECE1508 Reinforcement Learning, University of Toronto (PhD) · Manuscript in preparation

## Background

Resting-state functional connectivity can be represented as a graph, with brain networks as nodes and their connections as edges. These graphs predict cognition, but they are dense and noisy, so it is hard to tell which connections matter. A common fix is to keep only the strongest edges, which assumes that strength reflects relevance to cognition. We tested whether deep reinforcement learning could instead learn which edges to remove for each person, building on [our earlier work](/projects/1_gnn_cognition/) and on a previous study that removed whole brain regions.

## Approach

- **Data:** fluid intelligence scores and 55-component independent component analysis functional connectivity from more than 65,000 UK Biobank participants
- **Agent:** a proximal policy optimization agent removes 5% of the edges at a time and decides when to stop
- **Reward:** the reduction in prediction error of a frozen graph convolutional network, plus a bonus for removing edges
- **Evaluation:** a new graph convolutional network, trained on the pruned graphs and tested on held-out participants
- **Baselines:** top-K thresholding, which keeps the strongest edges, and random edge removal

## Findings

- The agent did slightly better than random edge removal, but did not outperform top-K thresholding at any sparsity level
- It learned a largely shared set of edges rather than a personalized one, and the edges it kept changed between training runs
- It often removed frontoparietal network connections, which are known to support fluid intelligence
- Removing edges generally lowered accuracy for every method, which suggests that predictive information is spread across many connections
- Adding residual connections to the graph convolutional network improved prediction more than any sparsification method

Next, we plan to try smaller removal steps and larger 360-node graphs.

**Tools:** Python, PyTorch, PyTorch Geometric, Optuna
