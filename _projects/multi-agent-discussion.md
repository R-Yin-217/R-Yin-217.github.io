---
layout: page
title: What gets lost when AI agents agree?
permalink: /projects/multi-agent-discussion/
subtitle: University of Tokyo · IIS Lab
description: I’m building a visualization tool to follow arguments across turns and see whether agents address a dissenting view before reaching consensus.
importance: 0
ongoing: true
show_on_projects: true
details_label: Explore the research question
img: /assets/img/discussion.svg
img_alt: A schematic discussion where three agents converge on a proposal and one concern drops out.
---

In the Polyphonic AI project at the [Interactive Intelligent Systems Lab](https://iis-lab.org/), we study how interacting with multiple AI agents might help people think critically. My part of the project asks what we can learn by following the discussion that leads to a decision.

## One decision, two paths

Imagine three agents deciding whether to spend a city budget on libraries or public transit. All three eventually choose transit. In one discussion, they weigh the loss of library services before deciding. In another, one agent mentions library access early on, but no one responds. A tally of final votes makes the two discussions look identical.

## Following an idea through a discussion

I built a pipeline that extracts ideas from messages, represents them with text embeddings, and clusters related ideas across rounds. I’m developing a visualization that lets me compare alternative continuations of a conversation and return to the original messages. I use it to explore three questions.

- Who first introduced a concern, and did anyone else pick it up?
- When did the agents start agreeing, and what evidence had they shared by then?
- If the order of speakers changes, does the same concern survive?

Two agents can discuss the same topic and take opposite sides. I use embedding similarity to find passages worth comparing, then read them to see where the agents disagree.

## What changes when a person joins?

An open question is how much these patterns tell us about human deliberation. I want to study what happens when a person challenges a group of agents. Does a new argument change the discussion, or do the agents simply adopt the person’s position?
