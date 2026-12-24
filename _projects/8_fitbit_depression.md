---
layout: page
title: Forecasting depression episodes from Fitbit data
description: Using longitudinal wearable data from the All of Us cohort (17,000+ participants) to forecast major depressive disorder episodes
importance: 4
---

**Course:** Mobile and Digital Health, University of Toronto (PhD) · In progress, manuscript in preparation

## Background

Forecasting major depressive disorder episodes before they are diagnosed could allow earlier support. Consumer wearables track activity, sleep, and heart rate every day, so they may pick up changes that come before a diagnosis. However, people wear their devices irregularly, so missing data is a core challenge.

## Approach

- **Data:** Fitbit data linked to electronic health records in the National Institutes of Health _All of Us_ Research Program
- **Cohort:** more than 17,000 participants: people with a recorded major depressive disorder episode, each matched in time to several people without one, after clinical exclusions and quality checks for each day of data
- **Windows:** the 5 to 180 days before diagnosis, under two rules for how complete the data must be
- **Models:** an elastic net logistic regression baseline on the mean and standard deviation of each daily feature, followed by missingness-aware long short-term memory, GRU-D, and Transformer models on the daily sequences, interpreted with GradientSHAP

## Findings so far

- Elastic net logistic regression forecasts major depressive disorder episodes better than chance
- Wearable data adds a small but consistent gain over demographics alone. Sleep helps most, followed by activity, while heart rate adds little
- Windows longer than about two weeks add little when summarized by their mean and standard deviation
- More irregular sleep from night to night is linked to higher odds of a diagnosis

Next, the sequence models will test whether day-to-day patterns carry more signal than these summaries.

**Tools:** Python, scikit-learn, PyTorch, _All of Us_ Researcher Workbench
