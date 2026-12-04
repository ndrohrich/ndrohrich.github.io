---
title: "Concept Guidance: Precise, Training-Free Latent Control for Text-to-Image Generation"
collection: publications
category: conferences
permalink: /publication/2026-concept-guidance
date: 2026-09-22
teaser: publications/concept-guidance.jpg
teaser_caption: "Fig. 1: CFG (top) vs. Concept Guidance (bottom) for text rendering, aesthetics and hands."
selected: true
authors: '**Nikolai Röhrich**\*, I. Hans\*, Felix Krause\*, Björn Ommer'
equal_contribution: true
venue: 'GCPR 2026'
track: 'Main Track'
badges: ['Oral', 'Best Paper Award']
tldr: 'Measures where semantic concepts are represented across the layers of a text-to-image diffusion model and turns this into a training-free guidance mechanism.'
paperurl: 'https://arxiv.org/pdf/2608.14172'
arxiv: '2608.14172'
code: 'https://github.com/CompVis/concept_guidance'
citation: 'N. Röhrich*, I. Hans*, F. Krause*, B. Ommer. (2026). &quot;Concept Guidance: Precise, Training-Free Latent Control for Text-to-Image Generation.&quot; <i>DAGM German Conference on Pattern Recognition (GCPR)</i>. Springer LNCS. To appear. (*equal contribution)'
bibtex: |
  @inproceedings{roehrich2026concept,
    title     = {Concept Guidance: Precise, Training-Free Latent Control for Text-to-Image Generation},
    author    = {R{\"o}hrich, Nikolai and Hans, I. and Krause, Felix and Ommer, Bj{\"o}rn},
    booktitle = {DAGM German Conference on Pattern Recognition (GCPR)},
    series    = {Lecture Notes in Computer Science},
    publisher = {Springer},
    year      = {2026},
    note      = {To appear}
  }
---

Concept-aware guidance for text-to-image diffusion models with skipped layers. We measure where semantic concepts are represented across the network's layers and convert that analysis directly into a precise, training-free control mechanism in latent space. Presented as an oral at GCPR 2026 in Siegen, where it received the Best Paper Award.
