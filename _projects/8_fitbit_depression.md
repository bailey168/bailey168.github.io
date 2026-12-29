---
layout: page
title: Forecasting depression episodes from Fitbit data
description: Using longitudinal wearable data from the All of Us cohort (17,000+ participants) to forecast major depressive disorder episodes
importance: 4
---

**Course:** Mobile and Digital Health, University of Toronto (PhD) · Manuscript in preparation

## Background

Forecasting major depressive disorder episodes before they are diagnosed could allow earlier support. Consumer wearables track activity, sleep, and heart rate every day, so they may pick up changes that come before a diagnosis. However, people wear their devices irregularly, and the gaps themselves may carry information.

## Approach

We used Fitbit data linked to electronic health records in the National Institutes of Health _All of Us_ Research Program to study two questions:

- **Who receives a first diagnosis?** We matched people with a first recorded diagnosis in time to people without one (more than 17,000 participants in total). Elastic net logistic regression used demographics and the mean and standard deviation of each daily Fitbit feature over the 5 to 180 days before diagnosis
- **When is depression next recorded?** In more than 7,800 people with a recorded diagnosis at any time, long short-term memory networks used 180 days of daily data to predict a depression record in the following 90 days. We compared versions with and without information about missing data

We interpreted the models with regression coefficients and GradientSHAP.

## Findings

- Wearable data added a small but consistent gain over demographics alone for both questions
- Sleep was the most informative type of Fitbit data. More irregular sleep from night to night was linked to higher odds of a first diagnosis
- The long short-term memory network did best when it also received the timing of missing data and each person's own baseline, although the gain was small
- It relied mostly on the last month of data, which may reflect how depression develops or the model's bias toward recent days
- Overall performance was modest and not yet sufficient for clinical screening. The models also predict recorded diagnoses, not the onset of symptoms

Next, we plan to compare against Transformer models, which can use earlier days more directly.

**Tools:** Python, scikit-learn, PyTorch, Optuna, HyperImpute, Captum, _All of Us_ Researcher Workbench
