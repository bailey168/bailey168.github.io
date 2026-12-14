---
layout: page
title: Mental health disorder detection from tweets
description: A multi-stream deep learning model that predicts mental health conditions from Twitter activity
importance: 7
---

**Course:** CSC2516 Neural Networks and Deep Learning, University of Toronto (MSc, 2024)

## Background

People often talk about their mental health on social media, so posting activity could help flag those who might benefit from support. Most earlier work classifies posts one at a time, which misses cues spread across a person's posting history.

## Approach

Using Twitter-STMHD (users who self-reported one of eight DSM-5 disorders, plus controls):

- **Symptom scoring:** a distilled MentalBERT model scores each tweet on 38 DSM-5 symptoms, 50× faster than the original zero-shot classifier
- **Risky posts stream:** a transformer attends across each user's 25 most symptom-heavy tweets
- **Symptom stream:** a multilayer perceptron over symptom scores across the user's whole history
- **Combined model:** a projection layer fuses the two streams

## Findings

On 9-way classification (eight disorders and controls), the risky posts stream reached **45%** test accuracy and the combined model **40%**, compared with **20%** for a prompted Llama 3.3 70B baseline. Images were not informative, so we left them out of the final model.

**Tools:** Python, PyTorch, MentalBERT, CLIP, Llama 3.3
