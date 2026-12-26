---
layout: page
title: Towards Scalable Oversight via Partitioned Human Supervision
permalink: /projects/scalable-oversight/
subtitle: RIKEN AIP · ICLR 2026
description: I developed estimators of model accuracy that combine answers experts rule out with a small number of verified answers.
importance: 2
show_on_projects: true
img: /assets/img/publication_preview/iclr2026.png
img_alt: Overview of scalable oversight via partitioned human supervision
badge: Published
details_label: Overview
resources:
  - label: Read paper on arXiv
    url: https://arxiv.org/abs/2510.22500
  - label: Code on GitHub
    url: https://github.com/R-Yin-217/Towards-Scalable-Oversight-via-Partitioned-Human-Supervision
---

![Overview of scalable oversight via partitioned human supervision]({{ page.img | relative_url }})

## Can we measure accuracy without the correct answer?

An expert may be able to rule out an option even if they cannot identify the correct one. We call the ruled-out option a _complementary label_. If the model picks that option, we know it made a mistake.

Under uniform sampling from the incorrect options, the frequency of those matches tells us how often the model is wrong. We derive an unbiased estimate of accuracy, analyze its variance, and show how to combine complementary labels with a smaller set of ordinary labels.

## How close can we get to a fully labeled evaluation?

We combined the two estimates by giving more weight to the one with lower variance. Across five benchmark settings, the mean absolute difference from a fully labeled evaluation fell from **1.92 percentage points** with ordinary labels alone to **1.42** with the combined estimator.

[See the comparison in Table 3](https://arxiv.org/html/2510.22500v2)

## Publication

**Towards Scalable Oversight via Partitioned Human Supervision**  
Ren Yin, Takashi Ishida, and Masashi Sugiyama.  
International Conference on Learning Representations (ICLR), 2026.

[Read paper on arXiv]({{ page.resources[0].url }})

[Code on GitHub]({{ page.resources[1].url }})
