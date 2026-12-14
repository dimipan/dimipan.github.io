---
layout: archive
title: "Projects"
permalink: /projects/
author_profile: true
---

{% include base_path %}

Each paper in my PhD has its own project page with the main figures, results and links to the paper and code. The four pages sit together at [dimipan.github.io/projects-pages-dimi](https://dimipan.github.io/projects-pages-dimi/).

### [LUCIFER: a shared middleware for interpreting evidence](https://dimipan.github.io/projects-pages-dimi/lucifer/)

Reports from people in the field are turned into typed signals that different decision-makers can use without being rebuilt. In a search-and-rescue study, the same signals guided a learning agent and a planner, and a shared safety constraint stopped hazard collisions in successful missions for both.

### [Acquisition-State Telemetry: how is acquisition unfolding?](https://dimipan.github.io/projects-pages-dimi/ast/)

A system can stay busy without learning what its task needs. AST takes the task's declared requirements as the reference and records, as the system runs, how far each requirement has been resolved. Progress and friction are then measured from that record. Across dialogue, grid exploration, robot manipulation and intent estimation, acquisition turns out to have different temporal shapes, and those shapes depend on how the evidence is interpreted. The page has recorded runs you can replay.

### [The resolver: learning to spot stalls from hindsight](https://dimipan.github.io/projects-pages-dimi/resolver/)

Once an episode is over, its answer is known. The resolver learns from such episodes how much each observation moved the system's belief about the answer, and raises an alarm when information stops arriving while the question is still open.

### [Reachable information: is this action keeping evidence within reach?](https://dimipan.github.io/projects-pages-dimi/reachable/)

Some useful actions reveal nothing straight away. Learned offline from logged experience, this monitor looks ahead and tells delaying actions apart from ones that keep useful evidence reachable in time.
