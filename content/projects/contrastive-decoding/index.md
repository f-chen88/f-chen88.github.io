---
title: "Contrastive Decoding: Asking the Amateur What Not to Say"
date: 2026-12-22
theme: Large Language Models
context: M.S. IASD · Large Language Models · 2026
team: with Nourcène Brahem and Omar Bargach
tech: [PyTorch, Transformers, GPT-2, Beam search, SimCSE]
links:
  - {name: Code, url: "https://github.com/f-chen88/contrastive-decoding"}
  - {name: Report, url: "https://github.com/f-chen88/contrastive-decoding/blob/main/report.pdf"}
  - {name: Slides, url: "https://github.com/f-chen88/contrastive-decoding/blob/main/slides.pdf"}
tagline: "Using a small language model to show a large one what not to write."
figure_caption: "Next-token probabilities after “Barack Obama was born in Honolulu, Hawaii. He was born in”, for the expert (blue) and the amateur (grey). Contrastive decoding picks 1961, which the expert finds plausible and the amateur does not. Selected tokens, values from Figure 1 of Li et al. (2023)."
summary: >-
  A close reading and from-scratch re-implementation of Contrastive Decoding (Li et al., ACL 2023), which picks the tokens a large expert model prefers much more than a small amateur model.
  Experiments on GPT-2 study the plausibility threshold and what the amateur is allowed to read.
  Hiding the prompt from the amateur, more than the size gap, is what makes the text coherent.
---

## Problem

Always following a language model's most likely tokens gives repetitive text, while sampling tends to drift off topic. Contrastive Decoding (Li et al., ACL 2023) takes another road, without any training: among the tokens that a large *expert* model finds plausible, it picks the one the expert prefers much more than a small *amateur* does. The project asks why this works, and which part of the method really matters.

## Method

The method is re-implemented from scratch in PyTorch with beam search, using GPT-2 Large as the expert and GPT-2 small as the amateur. Two factors are studied:

- the plausibility threshold α, which decides which tokens the contrast can choose from;
- the amateur's context: only the last token of the prompt, or the full prompt.

A larger run with GPT-2 XL on 128 prompts then separates the effect of the amateur's size from the effect of its context. Texts are scored on diversity (unique n-grams) and coherence (SimCSE similarity with the prompt).

## Result

- On 20 prompts, contrastive decoding reaches a coherence of **0.73, against 0.61 for nucleus sampling**, with a slightly lower diversity (0.95 against 0.98).
- If the amateur reads the full prompt, coherence falls from 0.73 to 0.59 and the gain disappears.
- With GPT-2 XL, the most coherent texts come from using the expert itself as the amateur, blind to the prompt.

On GPT-2, hiding the prompt from the amateur therefore matters more than the size gap. Part of this coherence is an echo of the prompt, which the report measures.
