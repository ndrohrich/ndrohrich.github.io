---
title: "Preserve the Hard, Regenerate the Rest: Uncertainty-Guided Diffusion Augmentation for Semantic Segmentation"
collection: publications
category: conferences
permalink: /publication/2027-uncertainty-guided-diffusion-augmentation
date: 2027-01-04
teaser: publications/uncertainty-guided-augmentation.jpg
teaser_caption: "Fig. 1: real image, per-pixel uncertainty of the segmenter, mask of the most uncertain regions, regenerated context."
selected: true
authors: '**Nikolai Röhrich**, J. Gleißner, A. H. A. Ibrahim, S. Mertes, T. Huber'
venue: 'WACV 2027'
track: 'Algorithms Track'
tldr: 'Uses segmentation-model uncertainty to decide which image regions a diffusion model preserves and which it regenerates when synthesizing training data.'
paperurl: 'https://arxiv.org/pdf/2606.31603'
arxiv: '2606.31603'
citation: 'N. Röhrich, J. Gleißner, A. H. A. Ibrahim, S. Mertes, T. Huber. (2027). &quot;Preserve the Hard, Regenerate the Rest: Uncertainty-Guided Diffusion Augmentation for Semantic Segmentation.&quot; <i>IEEE/CVF Winter Conference on Applications of Computer Vision (WACV)</i>. To appear.'
bibtex: |
  @inproceedings{roehrich2027preserve,
    title     = {Preserve the Hard, Regenerate the Rest: Uncertainty-Guided Diffusion Augmentation for Semantic Segmentation},
    author    = {R{\"o}hrich, Nikolai and Glei{\ss}ner, J. and Ibrahim, A. H. A. and Mertes, S. and Huber, Tobias},
    booktitle = {Proceedings of the IEEE/CVF Winter Conference on Applications of Computer Vision (WACV)},
    year      = {2027},
    note      = {To appear}
  }
---

An uncertainty-guided framework for generating synthetic semantic segmentation data with diffusion models. The segmentation model's uncertainty is the control signal: regions the model finds hard are preserved, the rest of the image is regenerated.
