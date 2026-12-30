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

{% include figure.liquid path="assets/img/projects/rl_design.jpg" class="img-fluid" zoomable=true alt="Diagram of the three steps: training the predictor, training the reinforcement learning agent, and evaluating with a new predictor" caption="Study design. (a) We train a graph convolutional network to predict fluid intelligence. (b) With that network frozen, the agent learns which edges to remove and when to stop. (c) We train and test a new network on the pruned graphs." %}

## Findings

- The agent did slightly better than random edge removal, but did not outperform top-K thresholding at any sparsity level
- It learned a largely shared set of edges rather than a personalized one, and the edges it kept changed between training runs
- It often removed frontoparietal network connections, which are known to support fluid intelligence
- Removing edges generally lowered accuracy for every method, which suggests that predictive information is spread across many connections
- Adding residual connections to the graph convolutional network improved prediction more than any sparsification method

Next, we plan to try smaller removal steps, so that each reward gives a clearer signal about individual edges. We also plan to use larger graphs with 360 nodes. Our 55-node graphs have only 1,485 edges, and the results suggest that many of them carry useful information, which leaves little noise for the agent to remove. A 360-node graph has more than 64,000 edges, and many more of them may be noisy, so it could benefit more from reinforcement learning sparsification.

**Tools:** Python, PyTorch, PyTorch Geometric, Optuna
