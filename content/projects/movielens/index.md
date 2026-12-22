---
title: Bayesian Recommender System on MovieLens
date: 2026-10-21
theme: Bayesian & Probabilistic Machine Learning
context: M.S. IASD · Data Science Lab · 2026
team: with Omar Bargach and Nourcène Brahem
tech: [myFM, Factorization machines, Gibbs sampling]
links:
  - {name: Code, url: "https://github.com/f-chen88/movielens-recommender"}
  - {name: Report, url: "https://github.com/f-chen88/movielens-recommender/blob/main/report.pdf"}
  - {name: Slides, url: "https://github.com/f-chen88/movielens-recommender/blob/main/slides.pdf"}
tagline: "Predicting missing movie ratings with Bayesian factorization machines."
figure_caption: "Schematic: a sparse user × movie matrix. Coloured cells are known ratings; the outlined one has to be predicted."
summary: >-
  Completes a sparse user × movie rating matrix with a flipped Bayesian SVD++ written as a factorization machine and learned by Gibbs sampling.
  Movie genres and release period are added as side features, which mainly helps movies with very few ratings.
  Predictions average 8 independent chains; seven methods are compared, and the final model reaches an RMSE of 0.793.
---

## Problem

Complete a sparse user × movie rating matrix.

## Method

The model is a flipped Bayesian SVD++, written as a factorization machine and learned by Gibbs sampling. Movie genres and release period are added as side features, which mainly helps movies with very few ratings. Predictions average 8 independent chains.

## Result

Seven methods are compared, and the final model reaches an **RMSE of 0.793**.
