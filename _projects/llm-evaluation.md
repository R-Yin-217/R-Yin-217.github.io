---
layout: page
title: When should an AI judge be consistent?
permalink: /projects/llm-evaluation/
subtitle: Preferred Networks · Post-training
description: I study why an LLM judge can reverse its verdict after a small change in wording, and how those reversals affect the feedback a model learns from.
importance: 3
ongoing: true
show_on_projects: true
details_label: Research overview
img: /assets/img/judges.svg
img_alt: Two rankings of the same set of answers lead to different top choices.
---

## Two kinds of disagreement

Suppose a judge prefers one answer until someone rephrases it without changing its meaning. That reversal raises a question about the judge’s reliability. Now suppose two people read the same pair of answers. One prefers a direct recommendation, while the other wants space to make their own decision. Both preferences may be worth learning.

At Preferred Networks, I investigate how much LLM judgments vary and whether rewriting the content being evaluated can make those judgments more stable.

## Learning from a conversation

A person might initially ask for a direct answer and later push back when an assistant makes a decision for them. A single rating at the end leaves us guessing which part of the interaction mattered.

My work on post-training has led me to ask how a learning algorithm could use feedback scattered across several turns. I’m particularly interested in when to combine judgments into one training signal and when to preserve several reasonable preferences.
