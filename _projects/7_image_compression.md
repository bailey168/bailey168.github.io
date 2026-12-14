---
layout: page
title: Text-guided image compression with large language model captions
description: Using GPT-generated captions and BERT embeddings to improve neural image compression
importance: 8
---

**Course:** CSC2210 Visual and Mobile Computing Systems, University of Toronto (MSc)

## Background

TACO, a neural image compression model, improves quality by feeding a text caption of the image into the encoder. However, it relies on scarce human-written captions, and no one had tested how a caption's level of detail affects compression.

## Approach

We built **TACO-BITE**, an extension of TACO:

- GPT-4o mini captions at three levels of detail: low, medium, and high
- BERT as the text encoder in place of CLIP, and a lightweight convolutional neural network as the image encoder
- 8 variants trained on MS-COCO and tested on MS-COCO, Kodak, and CLIC

## Findings

- BERT generally outperformed CLIP
- With BERT, GPT captions beat human-written captions on both file size and perceived quality
- Medium-detail captions gave the best image quality, and high-detail captions gave the smallest files
- The caption detail used in training mattered more than the detail used at test time

**Tools:** Python, PyTorch, OpenAI application programming interface (GPT-4o mini), BERT, CLIP
