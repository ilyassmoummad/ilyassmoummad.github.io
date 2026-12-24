---
permalink: /
title: "Ilyass Moummad"
author_profile: true
description: "Ilyass Moummad, researcher at Pl@ntNet in Montpellier. Foundation models for biodiversity monitoring and agriculture."
redirect_from: 
  - /about/
  - /about.html
---

I am a researcher at [Pl@ntNet](https://plantnet.org), in Montpellier. I work on foundation models for biodiversity monitoring and agriculture. These models learn from millions of plant images, mostly without labels. The same model can then help identify wild species, survey the plants growing in a plot, tell crop varieties apart or recognise plant diseases.

Since March 2025 I have been a postdoctoral researcher at [Inria](https://www.inria.fr), in the IROKO team, working with Alexis Joly and with colleagues at CIRAD and AMAP. My postdoc ends in December 2026, and I will soon join [CIRAD](https://www.cirad.fr) as a permanent researcher, where I will continue to work on Pl@ntNet.

Before that, I did my PhD at [IMT Atlantique](https://www.imt-atlantique.fr) in Brest, in the [BRAIn team](https://www.imt-atlantique.fr/en/research-innovation/teams/brain), on recognising species from their sounds when only a few examples are available.

## Latest post

{% for post in site.posts limit:1 %}{% include post-item.html %}{% endfor %}

## Research topics

- **Foundation models for plants.** Self-supervised learning on large citizen science collections, and what these models bring to species, crop variety and disease identification, within the French project [Pl@ntAgroEco](https://www.cirad.fr/en/cirad-news/news/2026/identifying-plant-diseases).
- **Compact and efficient models.** Distilling large models into small ones that can run on a phone, and binary codes for searching millions of observations.
- **Multimodal learning for biodiversity monitoring.** Bringing together plant images, camera traps, bioacoustics, environmental DNA (eDNA) and other sources, within the European project [BEAGLE](https://beagle-project.eu/).

## News

<ul class="news">
{% for item in site.data.news %}<li><span class="news__date">{{ item.date }}</span><span class="news__text">{{ item.text | markdownify | remove: "<p>" | remove: "</p>" | strip }}</span></li>
{% endfor %}</ul>

## Selected publications

{% assign pubs = site.publications | where: "selected", true | sort: "date" | reverse %}
<ul class="pub-list">
{% for pub in pubs %}{% include publication-item.html compact=true %}{% endfor %}
</ul>

[All publications](/publications/)
