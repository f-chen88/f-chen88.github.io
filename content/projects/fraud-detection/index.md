---
title: Fraud Detection for BNP Paribas
date: 2024-12-01
theme: Predictive Modeling
context: B.S. · ChallengeData (ENS) · 2024
team: with Clémence Jin, Cameron Mouangue and Julien Bernardi
tech: [scikit-learn, Gradient boosting, Imbalanced learning]
links:
  - {name: Code, url: "https://github.com/f-chen88/bnp-paribas-fraud-detection-challenge"}
  - {name: Report, url: "https://github.com/f-chen88/bnp-paribas-fraud-detection-challenge/blob/main/project_report.pdf"}
tagline: "Finding the 1.4% of fraudulent baskets in consumer-credit purchases."
figure_caption: "Each dot is a basket: 4 out of 286 are highlighted, about the 1.4% fraud rate of the dataset."
summary: >-
  Detects fraudulent baskets among 115,988 consumer-credit purchases, where only 1.4% are fraud.
  Basket items, brands and models are cleaned, encoded and aggregated, then several classifiers are compared on the precision–recall AUC.
  A tuned gradient-boosting model reaches a test PR-AUC of 0.351.
---

## Problem

Detect fraudulent baskets among 115,988 consumer-credit purchases, where only 1.4% are fraud.

## Method

Basket items, brands and models are cleaned, encoded and aggregated. Several classifiers are then compared on the precision–recall AUC.

## Result

A tuned gradient-boosting model reaches a test **PR-AUC of 0.351**.
