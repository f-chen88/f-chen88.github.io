---
title: Greedy Norm Selection in Dual-Norm Adversarial Training
date: 2026-12-03
theme: Adversarial Robustness
context: M.S. IASD · Data Science Lab · 2026
team: with Rim Boughanmi and Linduo Li
tech: [PyTorch, Adversarial training, PGD, APGD, CIFAR-10]
links:
  - {name: Code, url: "https://github.com/f-chen88/datalab-a3"}
  - {name: Report, url: "https://github.com/f-chen88/datalab-a3/blob/main/report.pdf"}
  - {name: Slides, url: "https://github.com/f-chen88/datalab-a3/blob/main/slides.pdf"}
tagline: "Does always picking the strongest attack step make a model more robust?"
figure_caption: "Schematic: ℓ∞ and ℓ2 threat models around one image. The attack picks a step from either norm on its way to the decision boundary."
summary: >-
  Asks whether Multi Steepest Descent (MSD), which picks the higher-loss ℓ∞ or ℓ2 step at every attack iteration, is worth its cost when training a CIFAR-10 PreAct ResNet-18 to resist both threat models.
  Greedy selection is compared under one controlled protocol with a random per-step ablation, a fixed-norm mixture, single-norm PGD and natural training, and evaluated with APGD and paired per-image analyses.
  The greedy attack is clearly stronger on frozen models, but the greedy-trained model shows no clear robustness gain over the fixed mixture, which trains 38.8% faster.
---

## Problem

Multi Steepest Descent (MSD) picks the higher-loss ℓ∞ or ℓ2 step at every attack iteration. The project asks whether this greedy choice is worth its cost when training a CIFAR-10 PreAct ResNet-18 to resist both threat models.

## Method

Greedy selection is compared under one controlled protocol with:

- a random per-step ablation;
- a fixed-norm mixture;
- single-norm PGD;
- natural training.

Models are evaluated with APGD and paired per-image analyses.

## Result

The greedy attack is clearly stronger on frozen models. The greedy-trained model, however, shows no clear robustness gain over the fixed mixture, which trains **38.8% faster**.
