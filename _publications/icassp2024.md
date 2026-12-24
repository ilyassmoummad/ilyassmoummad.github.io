---
title: "Regularized Contrastive Pre-training for Few-shot Bioacoustic Sound Detection"
collection: publications
date: 2024-04-15
authors: "Ilyass Moummad, Romain Serizel, Nicolas Farrugia"
venue: "ICASSP 2024"
topic: bioacoustics
paperurl: "https://arxiv.org/abs/2309.08971"
code: "https://github.com/ilyassmoummad/RCL_FS_BSED"
---

Bioacoustic sound event detection allows for better understanding of animal behavior and for better monitoring biodiversity using audio. Deep learning systems can help achieve this goal. However, it is difficult to acquire sufficient annotated data to train these systems from scratch. To address this limitation, the Detection and Classification of Acoustic Scenes and Events (DCASE) community has recasted the problem within the framework of few-shot learning and organize an annual challenge for learning to detect animal sounds from only five annotated examples. In our study, we introduce a regularization to supervised contrastive loss, to learn non redundant features that exhibit effective transferability to few-shot tasks involving the detection of animal sounds not encountered during the training phase. Our method achieves a high F-score of 61.52%±0.48 when no feature adaptation is applied, and an F-score of 68.19%±0.75 when we further adapt the learned features for each new target task. This work aims to lower the entry bar to few-shot bioacoustic sound event detection by proposing a simple and yet effective framework for this task, and by providing open-source code.
