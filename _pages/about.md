---
permalink: /
title: "About"
excerpt: ""
author_profile: true
redirect_from:
 - /about/
 - /about.html
---

I'm a PhD researcher at the [Digital Aviation Research and Technology Centre (DARTeC)](https://www.cranfield.ac.uk/centres/digital-aviation-research-and-technology-centre), [Cranfield University](https://www.cranfield.ac.uk/), supervised by [Prof. Weisi Guo](https://www.weisiguo.com) and Dr Adolfo Perrusquía. My PhD is funded by an EPSRC iCASE award with Thales UK (EP/X52475X/1). I'm in its final weeks, and the thesis goes in for examination in January 2027.

Before Cranfield I studied at the University of West Attica and then worked in the [Extreme Robotics Laboratory](https://www.birmingham.ac.uk/research/activity/metallurgy-materials/robotics/index.aspx) at the [University of Birmingham](https://www.birmingham.ac.uk/), first as an undergraduate intern and later as a Research Associate with [Dr Manolis Chiou](http://manolischiou.com/). There I built probabilistic methods for robots that share control with a human operator in hazardous environments.

## What I work on

Autonomous systems usually need information before they can do their job well. A search robot needs to know where people were last seen, a dialogue agent needs answers to its questions, and a robot arm needs to find out whether its grasp has worked. I study how a system takes in that information while it acts, and how we can tell whether it is actually learning what the task needs.

A system can look busy and still learn nothing new, by circling the same room or asking the same question again. It can also take a step that pays off only later. Both are hard to see from the outside. Most methods bury these functions inside the decision-maker, so a failed mission doesn't tell you whether the evidence was misread, never gathered, or used badly.

My thesis, *Representation and Assessment of Task-Relevant Information for Autonomous Decision-Making*, pulls these functions out into separate pieces that can be inspected, reused or swapped. It brings together four papers.

- **[LUCIFER](https://dimipan.github.io/projects-pages-dimi/lucifer/)** turns incoming reports into shared signals that both a learning agent and a planner can use, while each keeps control of its own decisions.
- **[Acquisition-State Telemetry](https://dimipan.github.io/projects-pages-dimi/ast/)** is one fixed monitor that tracks progress and stalling across dialogue, games, robot manipulation and more.
- **[The resolver](https://dimipan.github.io/projects-pages-dimi/resolver/)** learns from finished episodes to tell an informative observation from a stall while the agent is still running.
- **[Reachable information](https://dimipan.github.io/projects-pages-dimi/reachable/)** looks ahead and asks whether an action keeps useful evidence within reach or delays it.

My motivating setting is search and rescue, where a misread report or a wasted minute has real consequences. The same questions come up wherever an AI system gathers information over time, from robots and interactive agents to language-model assistants that search, ask and plan.

## How I work

I use reinforcement learning, planning, language models, information theory and runtime monitoring, with experiments in simulation, on dialogue corpora and in closed-loop control. Each paper comes with its code and data, so the results can be checked and rerun.

<!-- Optional line for the job search. Uncomment if wanted.
I'm looking for research roles from spring 2027, in industry or academia, on monitoring, evaluation and decision-making in autonomous and AI systems.
-->
