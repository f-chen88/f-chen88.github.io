---
title: Office Relocation Planning with LP, MILP and SDP Relaxations
date: 2026-01-28
theme: Optimization
context: M.S. · Mathematics of Data Science · 2026
team: with Clémence Jin
tech: [CVXPY, Linear programming, Semidefinite programming, Duality]
links:
  - {name: Code, url: "https://github.com/f-chen88/ProjectMDS"}
  - {name: Report, url: "https://github.com/f-chen88/ProjectMDS/blob/main/MDSProject_FranckCHEN_ClemenceJIN.pdf"}
build: {render: never, list: local}
summary: >-
  Plans the moves of 18 people across 12 offices while building wings close one after the other, so that each service ends in its assigned offices with as few relocations as possible.
  The problem is solved as a linear relaxation with its dual and strong-duality check, as a MILP with a separation constraint, and as a penalised variant.
  A semidefinite relaxation gives a lower bound, and randomized rounding with repair and local search turns it into a feasible plan.
---
