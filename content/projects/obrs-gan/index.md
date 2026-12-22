---
title: Optimal Budgeted Rejection Sampling for GANs
date: 2026-11-11
theme: Generative Models
context: M.S. IASD · Data Science Lab · 2026
team: with Olaf Kwiatkowski and Aissata Guindo
tech: [PyTorch, GANs, Rejection sampling, Slurm]
links:
  - {name: Code, url: "https://github.com/f-chen88/gan-obrs-mnist"}
  - {name: Report, url: "https://github.com/f-chen88/gan-obrs-mnist/blob/main/report.pdf"}
  - {name: Slides, url: "https://github.com/f-chen88/gan-obrs-mnist/blob/main/slides.pdf"}
tagline: "Improving a GAN by choosing which samples to keep."
figure_caption: "Schematic: generated digits, where only the most realistic samples are kept."
summary: >-
  Improves a fixed MLP GAN on MNIST at sampling time with Optimal Budgeted Rejection Sampling (Vérine et al., AISTATS 2024).
  The discriminator estimates the density ratio, and a bisection sets the acceptance constant so that one sample in K is kept.
  The generator is then retrained with the OBRS loss, a spectrally normalised discriminator and weight averaging (EMA).
  Ranked 3rd of 39 groups.
---

## Problem

Improve a fixed MLP GAN on MNIST at sampling time, with Optimal Budgeted Rejection Sampling (Vérine et al., AISTATS 2024).

## Method

The discriminator estimates the density ratio, and a bisection sets the acceptance constant so that one sample in K is kept. The generator is then retrained with the OBRS loss, a spectrally normalised discriminator and weight averaging (EMA).

## Result

Ranked **3rd of 39 groups**.
