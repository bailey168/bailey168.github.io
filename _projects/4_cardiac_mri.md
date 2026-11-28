---
layout: page
title: Deep learning for cardiac MRI
description: Detecting ischemic cardiomyopathy from non-contrast cine cardiac MRI
importance: 5
---

**Affiliation:** The Courtois CMR Research Group, McGill University Health Centre (2023–2025) · Presented at SCMR 2025

## Background

Detecting heart muscle damage on cardiac MRI normally requires a gadolinium contrast agent, which adds time and complexity to the scan. Cine images are part of almost every exam and need no contrast. Deep learning may be able to find signs of damage in them.

## Approach

We built a fully automated pipeline that classifies patients as having ischemic cardiomyopathy (ICMP) or being healthy, using only cine images.

- **Data:** 81 ICMP patients and 121 healthy volunteers, scanned on clinical 3T MRI
- **Preprocessing:** each patient's short-axis cine stack combined into one normalized 3D array
- **Model:** a pre-trained ResNet50 adapted to this input

## Findings

The model reached an **AUC of 0.88** using standard cine images alone. Next steps are testing it in other clinical settings and distinguishing between different heart diseases.

**Tools:** Python, TensorFlow, NumPy, SHAP, R
