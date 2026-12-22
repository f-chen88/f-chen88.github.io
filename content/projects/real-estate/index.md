---
title: Real Estate Price Prediction
date: 2024-11-01
theme: Predictive Modeling
context: B.S. · ChallengeData (ENS) · 2024
tech: [XGBoost, scikit-learn, Imputation]
links:
  - {name: Code, url: "https://github.com/f-chen88/real-estate-price-prediction-challenge"}
  - {name: Slides, url: "https://github.com/f-chen88/real-estate-price-prediction-challenge/blob/main/presentation.pdf"}
tagline: "Estimating French property prices from their listings."
figure_caption: "Schematic: prices rise with the features of the property."
summary: >-
  Estimates French property prices from 27 listing features (location, size, rooms, energy performance, amenities).
  Missing values are filled with KNN and iterative imputation, and linear models, random forests and a tuned XGBoost are compared.
  XGBoost on tabular data alone reaches a MAPE of 29.7%.
---

## Problem

Estimate French property prices from 27 listing features: location, size, rooms, energy performance and amenities.

## Method

Missing values are filled with KNN and iterative imputation. Linear models, random forests and a tuned XGBoost are then compared.

## Result

XGBoost on tabular data alone reaches a **MAPE of 29.7%**.
