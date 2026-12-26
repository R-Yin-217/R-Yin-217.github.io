---
layout: page
title: Learning from Partially Corrected Labels
permalink: /projects/human-corrections/
subtitle: SB Intuitions · Preprint, 2026
description: I study when we can learn how people correct model predictions, even if they review only a small fraction of examples.
importance: 1
show_on_projects: true
img: /assets/img/publication_preview/pcl.svg
img_alt: An original label is retained alongside its correction for reviewed examples.
details_label: Study results
resources:
  - label: arXiv
    url: https://arxiv.org/abs/2612.37605
  - label: PDF
    url: https://arxiv.org/pdf/2612.37605
---

**Ren Yin**, Katsuhiko Ishiguro, Masaharu Hirose, and Keita Higuchi · SB Intuitions

[Paper on arXiv]({{ page.resources[0].url }}) · [PDF]({{ page.resources[1].url }})

## Why keep the original label?

Imagine a reviewer changes a model's answer from B to D. Storing only D loses a useful piece of information about the model's mistake. We ask what we can learn by saving both answers, even when reviewers can check only a fraction of the data.

I formalized this problem as learning from partially corrected labels. We established when the correction process is identifiable and derived bounds on estimation error for a finite sample. Two important conditions are that every relevant type of example has a chance of review and that, given the observed input and original label, review selection is independent of the corrected label.

## Which questions should reviewers see first?

We trained a model on past decisions to accept, edit, or reject multiple-choice questions. On held-out historical data, the **top 10%** of questions by predicted rejection risk accounted for **27.39%** of the total rejection weight. The average rejection rate in this group was **2.69 times** that of the full set.

## What happened in the user study?

Eight participants tried both workflows. The baseline showed randomly selected questions without recommendations. The model-guided workflow ranked questions and suggested review actions.

| Workflow       | Correct answers among accepted questions |
| -------------- | ---------------------------------------: |
| Random order   |                        197 / 210 (93.8%) |
| Model guidance |                         193 / 193 (100%) |

These figures describe the questions participants accepted in this study. We tested ranking and recommendations together, so the comparison cannot separate their individual effects.

[Read the study online](https://arxiv.org/html/2612.37605v1) · [Full paper](https://arxiv.org/abs/2612.37605)
