---
title: Pac-Man Agent with AND-OR Search over Belief States
date: 2025-12-15
theme: Search & Planning
context: Course project · Java
tech: [Java, AND-OR search, Belief states, Heuristics]
links:
  - {name: Code, url: "https://github.com/f-chen88/ProjectPacman"}
build: {render: never, list: local}
summary: >-
  An autonomous Pac-Man agent that only sees the ghosts in its line of sight, so it reasons over belief states: the sets of positions the ghosts may occupy.
  At each step it runs a depth-limited AND-OR search, where AND nodes weight the possible percepts by their probability, and scores leaves with a heuristic built on BFS distances to pellets, ghost danger, and penalties against looping.
---
