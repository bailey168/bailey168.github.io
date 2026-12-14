---
layout: page
title: Natural language processing for clinical injury data
description: Automating injury case detection and summarization from emergency department records at SickKids
importance: 6
---

**Affiliation:** Canadian Hospitals Injury Reporting and Prevention Program (CHIRPP), The Hospital for Sick Children (SickKids) · Summer internships 2023–2024 · Presented at T-CAIREM 2023

## Background

CHIRPP is the Public Health Agency of Canada's surveillance system for injuries, poisonings, and mental health cases seen in emergency departments. Cases were extracted from medical records by hand, which had left more than 18 months of data unreported.

## Approach

We built a pipeline that processes SickKids emergency department records:

1. A rule-based step keeps the relevant sections of each record
2. A fine-tuned BERT model flags cases that need reporting (trained on about 120,000 notes)
3. A T5 model summarizes the flagged cases for human review

## Findings

The case classifier reached **94% precision** and **87% recall**, and the summaries were close to human-written ones. The first version cut the time spent on this work by **50%**.

**Tools:** Python, PyTorch, BERT, T5
