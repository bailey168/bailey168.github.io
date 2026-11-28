---
layout: page
title: Predicting depression treatment response
description: Brain connectivity biomarkers that predict response to brain stimulation and serotonergic medication
importance: 3
---

**Affiliation:** TIGRlab, Centre for Addiction and Mental Health (CAMH) · Manuscript in preparation · Presented at the 2025 U of T IMS Summer Research Day (Best Poster), CCNP 2025, and SOBP 2026

## Background

More than a third of people with major depression don't respond to frontline treatments, and there is no reliable way to know in advance which treatment will work for whom. Brain imaging collected before treatment may predict who will respond, and to which treatment.

## Brain stimulation (CARTBIND trial)

In 174 participants who received repetitive transcranial magnetic stimulation (rTMS), we trained elastic net logistic regression models to predict treatment response. The models used clinical features plus either whole-brain MIND structural similarity networks or functional connectivity of the left dorsolateral prefrontal cortex (dlPFC), the stimulation target.

Both types of brain connectivity greatly improved prediction over clinical features alone. MIND structural similarity performed best, closely followed by left-dlPFC functional connectivity. Lower left-dlPFC connectivity with the posterior insula, anterior cingulate, and occipital regions, and higher connectivity with the anterior insula, parietal, and prefrontal regions, predicted better response.

## Across trials and treatments

We trained elastic net logistic regression models on clinical features and seed-based functional connectivity of the dorsal anterior cingulate cortex and dlPFC, pooled across clinical trials:

- a **serotonergic medication** model, trained across EMBARC and CAN-BIND-1
- a **brain stimulation** (rTMS) model, trained across CARTBIND and THREE-D

The models generalized well across trials, and the medication model held up in an independent medication trial. For the same patients, the two models' predictions were unrelated, which suggests each captures treatment-specific information that could help choose between treatments. We are now adding more trials.

**Tools:** Python, scikit-learn
