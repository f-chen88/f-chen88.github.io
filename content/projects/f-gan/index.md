---
title: f-GANs and the Precision–Recall Trade-off
date: 2025-01-03
theme: Generative Models
context: B.S. · Deep Learning project · 2025
tech: [PyTorch, f-divergences, GANs]
links:
  - {name: Code, url: "https://github.com/f-chen88/mnist-f-gans-project"}
  - {name: Report, url: "https://github.com/f-chen88/mnist-f-gans-project/blob/main/project_report.pdf"}
  - {name: Slides, url: "https://github.com/f-chen88/mnist-f-gans-project/blob/main/slides_presentation.pdf"}
tagline: "How the choice of divergence trades sample quality for diversity."
figure_caption: "Schematic: a two-mode data density (grey), a model that covers both modes (recall) and a model that concentrates on one (precision)."
summary: >-
  Trains GANs on MNIST through the variational form of f-divergences (f-GAN) and compares divergences such as KL and Jensen–Shannon.
  The study looks at how the choice of divergence moves the balance between sample quality (precision) and diversity (recall).
  A pretrained generator is included, so 10,000 samples can be generated in one command.
---

## Problem

A GAN can produce sharp samples and still miss part of the data. The study looks at how the choice of divergence moves the balance between sample quality (precision) and diversity (recall).

## Method

GANs are trained on MNIST through the variational form of f-divergences (f-GAN), and divergences such as KL and Jensen–Shannon are compared.

## Result

The repository includes a pretrained generator, so 10,000 samples can be generated in one command. The comparison of divergences is in the report.
