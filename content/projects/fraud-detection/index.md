---
title: Fraud Detection for BNP Paribas
date: 2024-12-01
theme: Predictive Modeling
context: B.S. · ChallengeData (ENS) · 2024
team: with Clémence Jin, Cameron Sedjangue and Julien Bernardi
tech: [scikit-learn, Gradient boosting, Imbalanced learning]
links:
  - {name: Code, url: "https://github.com/f-chen88/bnp-paribas-fraud-detection-challenge"}
  - {name: Report, url: "https://github.com/f-chen88/bnp-paribas-fraud-detection-challenge/blob/main/project_report.pdf"}
build: {render: never, list: local}
summary: >-
  Detects fraudulent baskets among 115,988 consumer-credit purchases, where only 1.4% are fraud.
  Basket items, brands and models are cleaned, encoded and aggregated, then several classifiers are compared on the precision–recall AUC.
  A tuned gradient-boosting model reaches a test PR-AUC of 0.351.
---
