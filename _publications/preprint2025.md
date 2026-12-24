---
title: "Domain-Invariant Representation Learning of Bird Sounds"
collection: publications
date: 2026-05-04
authors: "Ilyass Moummad, Romain Serizel, Emmanouil Benetos, Nicolas Farrugia"
venue: "ICASSP 2026"
topic: bioacoustics
selected: true
paperurl: "https://arxiv.org/abs/2409.08589"
code: "https://github.com/ilyassmoummad/ProtoCLR"
model: "https://huggingface.co/ilyassmoummad/ProtoCLR"
---

Passive acoustic monitoring (PAM) is crucial for bioacoustic research, enabling non-invasive species tracking and biodiversity monitoring. Citizen science platforms like Xeno-Canto provide large annotated datasets from focal recordings, where the target species is intentionally recorded. However, PAM requires monitoring in passive soundscapes, creating a domain shift between focal and passive recordings, which challenges deep learning models trained on focal recordings. To address this, we leverage supervised contrastive learning to improve domain generalization in bird sound classification, enforcing domain invariance across same-class examples from different domains. We also propose ProtoCLR (Prototypical Contrastive Learning of Representations), which reduces the computational complexity of the SupCon loss by comparing examples to class prototypes instead of pairwise comparisons. Additionally, we present a new few-shot classification evaluation based on BIRB, a large-scale bird sound benchmark to evaluate bioacoustic pre-trained models.
