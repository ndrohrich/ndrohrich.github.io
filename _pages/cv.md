---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
======
* **Ph.D. Computer Science** (incoming, from 02/2027), Technical University of Munich & Helmholtz Munich
  * Supervisor: Prof. Zeynep Akata, Chair of Interpretable and Reliable Machine Learning (TUM) and Institute for Explainable Machine Learning (Helmholtz Munich)
* **M.Sc. Computer Science, AI Track** (04/2025 – 01/2027), LMU Munich
  * Master's thesis (upcoming): *Data Selection for Diffusion Model Training*, Computer Vision & Learning Group, supervised by Felix Krause and Prof. Björn Ommer
  * Current GPA: 1.02
* **B.Sc. Computer Science plus Mathematics** (10/2021 – 04/2025), LMU Munich
  * Thesis: *Masked Autoencoder Self Pre-Training for Defect Detection in Microelectronics* (grade 1.0)
  * Final GPA: 1.35
* **B.A. Philosophy** (10/2016 – 10/2021), LMU Munich
  * Thesis: *Going Beyond Proportionality: Stability, Specificity and Causal Exclusion* (grade 1.0)
  * Final GPA: 1.08
* **Erasmus exchange, Philosophy** (08/2019 – 02/2020), Trinity College Dublin
  * Multiple First Class Honours; best essay in a course on philosophy of mind

Research experience
======
* **Research Intern**, Computer Vision & Learning Group, LMU Munich (10/2025 – 04/2026)
  * Concept-aware guidance for text-to-image diffusion models: measuring where semantic concepts are represented across layers and turning that analysis into a training-free control mechanism
  * Supervisors: Felix Krause, Prof. Björn Ommer. Resulted in the GCPR 2026 paper (oral, Best Paper Award)
* **Research Intern**, Database Systems, Data Mining, and AI Group, LMU Munich (10/2025 – 04/2026)
  * Tool-based verification in agentic LLM systems to improve test-time reinforcement learning
  * Supervisors: Ruotong Liao, Prof. Volker Tresp (LMU), Prof. Serena Yeung-Levy (Stanford). Resulted in the NeurIPS 2026 paper
* **Member, Research Team**, TUM.ai (11/2025 – present)
  * LLM sycophancy project with IBM Research (supervisor: Nathalie Baracaldo); built a synthetic dataset for inference-time intervention against sycophancy
* **Student Researcher, Machine Learning & Computer Vision**, XITASO GmbH (11/2023 – present)
  * Applied computer vision research with academic and industry partners (e.g., automotive manufacturing, autonomous flight)
  * Self-supervised ViT pre-training for microelectronics reliability analysis (ECML PKDD 2025 workshop paper)
  * Uncertainty-guided diffusion augmentation for semantic segmentation, supervised by Prof. Tobias Huber (WACV 2027 paper)

Other experience
======
* **Working Student, Software Engineering**, XITASO GmbH (03/2023 – 11/2023)
* **Tutor for Linear Algebra**, Department of Mathematics, LMU Munich (10/2022 – 03/2023)
* **Journalist**, Augsburger Allgemeine (08/2020 – 11/2021)

Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

Honors and awards
======
* GCPR 2026 Best Paper Award, for *Concept Guidance* (09/2026)
* Zuse School of Excellence in Reliable AI Graduate Fellowship, DAAD (09/2025)
* Max Weber Scholarship, Bavarian State Ministry of Science and the Arts (10/2021)

Talks and service
======
* Oral presentation, *Concept Guidance: Precise, Training-Free Latent Control for Text-to-Image Generation*, GCPR 2026, Siegen
* Oral presentation, *Masked Autoencoder Self Pre-Training for Defect Detection in Microelectronics*, ECML PKDD 2025 Learning from Small Data Workshop, Porto
* Reviewer, IJCAI-ECAI 2026 Workshop on Explainable Artificial Intelligence (XAI)

Skills
======
* **Deep learning**: PyTorch, Hugging Face Diffusers & Transformers, timm, distributed/multi-GPU training, mixed precision
* **Models & methods**: latent diffusion (SD/SDXL, DiT), ControlNet, DINO, MAE, CLIP, ViT, LoRA fine-tuning, RLHF/test-time RL
* **Infrastructure**: SLURM, Docker, Linux, Weights & Biases, Git
* **Programming**: Python, C#, Java, Haskell, SQL
* **Languages**: German (native), English (C2)
