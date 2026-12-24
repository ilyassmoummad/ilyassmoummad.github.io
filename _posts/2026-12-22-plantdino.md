---
title: "Pl@ntDINO: a foundation model for plant images"
date: 2026-12-22
permalink: /posts/plantdino/
description: "We continued the self-supervised training of DINOv3 on 289 million Pl@ntNet images, without any labels. What it does well, what we learned, and how to use it."
social_image: /images/posts/plantdino/cover.jpg
tags:
  - foundation models
  - self-supervised learning
  - plants
---

Pl@ntDINO is a vision model for plant images. We took DINOv3, a general-purpose model trained on web images, and continued its training on 289 million images from [Pl@ntNet](https://plantnet.org), without using any labels. The paper, the code and the weights are available.

[Paper](https://arxiv.org/abs/2612.30777){: .btn} [Code](https://github.com/ilyassmoummad/plantdino){: .btn} [Weights](https://huggingface.co/PlantNet/plantdino-vitl-290m){: .btn} [Project page](/plantdino/){: .btn}

<figure class="figure-pair">
  <img src="/images/posts/plantdino/plot-photo.webp" alt="Photo of a vegetation plot with grasses, small flowers and rocks" width="800" height="800">
  <img src="/images/posts/plantdino/plot-features.webp" alt="The same plot coloured by Pl@ntDINO features: the rocks stand out clearly from the vegetation" width="800" height="800">
  <figcaption>A vegetation plot, and what Pl@ntDINO sees in it. Colours show the first three principal components of the patch features. Rocks and plants separate without any labels.</figcaption>
</figure>

## Why train without labels?

Labelling a plant photo takes a botanist, or a community of them. Pl@ntNet has 19 million observations validated this way, covering 85,155 species. It also has 270 million images that people sent to the app to find out what a plant was, with no validated answer.

A supervised model cannot use that second group. A self-supervised one can, and it makes up 93% of our training images. These photos are also far more varied: insects on flowers, plants growing on walls, artificial plants, whole plantations.

<figure>
  <img src="/images/posts/plantdino/curated-vs-queries.webp" alt="Top row: close-up photos of single plants. Bottom row: varied photos sent by users" width="2400" height="689" loading="lazy">
  <figcaption>Top: validated observations, mostly close-ups of one plant. Bottom: identification queries.</figcaption>
</figure>

## How well does it work?

We froze the model and tested its features on 17 plant datasets. Each row below is an average over a group of tasks.

<div class="table-wrap" markdown="1">

| Task | Pl@ntDINO | DINOv3 | BioCLIP-2 | Pl@ntNet* |
|:--|--:|--:|--:|--:|
| Species identification (%) | **75.8** | 69.8 | 72.8 | 66.1 |
| Disease identification (%) | **64.7** | 64.4 | 62.2 | 62.5 |
| Variety identification (%) | **75.7** | 73.9 | 64.7 | 66.3 |
| Segmentation (IoU, %) | 64.9 | **65.1** | 55.6 | 61.4 |
| Plant and leaf detection (mAP, %) | **45.4** | 43.9 | 9.9 | 12.9 |
| Plant counting (error, lower is better) | **17.05** | 20.62 | 22.38 | 22.97 |

</div>

\* The supervised model used by the Pl@ntNet app.

BioCLIP-2 and the Pl@ntNet model were both trained with labels, and Pl@ntDINO still does better than them on species identification on average. Segmentation is the one group where it does not improve on DINOv3: the two are on par. On disease identification the gain is small.

The largest gains over DINOv3 are on species: +25 points of mAP for retrieval on iNaturalist, +17 points when only one example per species is given, and +8 points of F1 for finding every species in a vegetation plot.

## What we learned

**The domain of the images matters most.** At equal training budget, replacing ImageNet with plant images improves species identification by 22 to 23 points. Segmentation barely changes.

**Unvalidated images are worth using.** Adding the 270 million queries, with a longer schedule, helps most on images that look least like a close-up: herbarium sheets and vegetation plots.

**Rebalancing the data did not help.** We tried two ways of giving rare content more weight. Neither beat plain uniform sampling. This was a preliminary study on about a million images, and we want to look at it again at full scale.

**Long training has a cost, and it can be repaired.** Recognition keeps improving, but the local features degrade, which hurts segmentation and counting. Gram anchoring, a technique from DINOv3, fixes this by keeping the similarities between patches close to those of a model trained for less time.

## Using it

Pl@ntDINO is a ViT-L/16 with about 0.3 billion parameters. It is a feature extractor, not a ready-made plant identifier: it gives one vector for the image and one per patch, and you add a classifier, a nearest-neighbour search or a task head on top.

```python
import torch
from transformers import AutoImageProcessor, AutoModel
from transformers.image_utils import load_image

model_id = "PlantNet/plantdino-vitl-290m"
processor = AutoImageProcessor.from_pretrained(model_id)
model = AutoModel.from_pretrained(model_id).eval()

image = load_image("my_plant.jpg")
inputs = processor(images=image, return_tensors="pt")

with torch.inference_mode():
    outputs = model(**inputs)

image_embedding = outputs.pooler_output  # (1, 1024)
patches = outputs.last_hidden_state[:, 1 + model.config.num_register_tokens:]  # (1, N, 1024)
```

The weights are released under the [DINOv3 License](https://ai.meta.com/resources/models-and-libraries/dinov3-license/). The [project page](/plantdino/) has the full results and an interactive comparison of the features. If you try the model on your own plant data, I would be glad to hear how it goes.

## Credits

This is joint work with Hervé Goëau (equal contribution), Jean-Christophe Lombardo, Pierre Bonnet and Alexis Joly. We thank Oriane Siméoni for her review and for the discussions that led us to Gram anchoring. The work was funded by ANR (Pl@ntAgroEco) and the European Commission (BEAGLE, Horizon Europe), with computing resources from GENCI–IDRIS on Jean Zay.

```bibtex
@misc{plantdino,
  title={Pl@ntDINO: Learning from Crowdsourced Plant Images at Global Scale},
  author={Ilyass Moummad and Hervé Goëau and Jean-Christophe Lombardo and Pierre Bonnet and Alexis Joly},
  year={2026},
  eprint={2612.30777},
  archivePrefix={arXiv},
  primaryClass={cs.CV},
  url={https://arxiv.org/abs/2612.30777},
}
```
