---
title: Pac-Man Agent with AND-OR Search over Belief States
date: 2025-12-15
theme: Search & Planning
context: Course project · Java
tech: [Java, AND-OR search, Belief states, Heuristics]
links:
  - {name: Code, url: "https://github.com/f-chen88/ProjectPacman"}
tagline: "Playing Pac-Man when the ghosts are out of sight."
figure_caption: "Schematic: the shaded cells are positions the ghost may occupy, which together form the belief state."
summary: >-
  An autonomous Pac-Man agent that only sees the ghosts in its line of sight, so it reasons over belief states: the sets of positions the ghosts may occupy.
  At each step it runs a depth-limited AND-OR search, where AND nodes weight the possible percepts by their probability, and scores leaves with a heuristic built on BFS distances to pellets, ghost danger, and penalties against looping.
---

## Problem

The agent only sees the ghosts in its line of sight, so it has to reason over belief states: the sets of positions the ghosts may occupy.

## Method

At each step it runs a depth-limited AND-OR search, where AND nodes weight the possible percepts by their probability. Leaves are scored with a heuristic built on BFS distances to pellets, ghost danger, and penalties against looping.

## Result

The result is an autonomous agent, written in Java, that plays without knowing where every ghost is.
