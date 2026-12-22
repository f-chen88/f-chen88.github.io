---
title: Predicting Organic Virality on TikTok
date: 2026-04-01
theme: Predictive Modeling
context: M.S. · Machine Learning project · 2026
team: with Ziyang Chen
tech: [XGBoost, LightGBM, CatBoost, Stacking, MiniLM, PyTorch]
links:
  - {name: Code, url: "https://github.com/f-chen88/ml-project-dauphine"}
  - {name: Report, url: "https://github.com/f-chen88/ml-project-dauphine/blob/main/ML_Project_report.pdf"}
  - {name: Slides, url: "https://github.com/f-chen88/ml-project-dauphine/blob/main/ML_Project_Slides.pdf"}
tagline: "Predicting, before posting, how far a video will travel."
figure_caption: "Schematic: the dashed circle is the creator's own audience; the coloured dots are viewers beyond it."
summary: >-
  Predicts, before posting, how far a video will travel beyond its creator's audience, on a self-collected dataset of 9,320 videos from 466 small creators in six niches.
  The pipeline uses leakage-safe temporal features, stacked gradient-boosting ensembles, caption, subtitle and thumbnail signals, and niche- and speech-aware expert routing.
  A multimodal network and creator-relative classification complete the study.
---

## Problem

Predict, before posting, how far a video will travel beyond its creator's audience, on a self-collected dataset of 9,320 videos from 466 small creators in six niches.

## Method

The pipeline uses leakage-safe temporal features, stacked gradient-boosting ensembles, caption, subtitle and thumbnail signals, and niche- and speech-aware expert routing.

## Result

A multimodal network and creator-relative classification complete the study. The full comparison is in the report.
