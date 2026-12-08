---
title: A Blueprint for Mapping Rooftop Solar in Europe
subtitle: "DeepPVMapper v2 maps rooftop PV across France. Open aerial imagery makes it a building block for the rest of Europe."
description: "DeepPVMapper v2 is the first release that anyone can run: one Docker image maps rooftop PV over a French département. How it works, where open aerial imagery makes it reusable in Europe, and what comes next."
date: 2026-12-08
tags:
  - Photovoltaics
  - DeepPVMapper
---

<figure class="blog-figure">
  <img src="{{ '/blog/img/blueprint-rooftop-solar-europe/asset.webp' | relative_url }}" alt="Illustration: a blueprint-style map of Europe on which France is filled with houses carrying solar panels, while arrows lead to the outlined countries where figures place new houses with solar panels">
</figure>

In [my last post](../../../10/10/rooftop-solar-needs-an-open-registry/), I argued that rooftop solar needs an open registry: a place where rooftop PV systems are gathered, curated and disseminated, outside of paywalls. I also wrote that academic works have shown that detection is feasible, and that what is now needed is to make it usable.

To sum up the argument: distributed PV, a category dominated by rooftop systems, accounted for about 41% of the PV installed worldwide in 2025 ([IEA PVPS](https://iea-pvps.org/wp-content/uploads/2026/04/Snapshot-of-Global-PV-Markets-2026.pdf)), and yet nobody knows precisely how much of it there is, nor where it is. Small systems and self-consumed generation are hard to track, even in mature markets, and official figures can be far off when adoption accelerates.

Fortunately, rooftop PV is visible from the sky, and open aerial imagery makes it possible to map it. What is missing is a tool that does it reliably, at scale, and that anyone can run. This post is about that tool, and about how it could be used beyond France.

## 1. Chasing panels, 101

### From duct tape to Docker

I started coding DeepPVMapper in 2021, or 4 BVC (Before Vibe Coding). Back then, the code was mostly based on the source code of [An Enriched Automated PV Registry](https://arxiv.org/abs/2012.03690) by Rausch et al. (Tackling Climate Change with Machine Learning workshop, NeurIPS 2020), which later became the [3D-PV-Locator](https://doi.org/10.1016/j.apenergy.2021.118469). It was the best openly available resource at the time, and my pipeline owes them a lot: the model weights on which I fine-tuned my models, the two-step procedure (classification, then segmentation), and the idea of providing a comprehensive characterization of the PV systems, not only a segmentation mask.

Once I had running code, two challenges remained: making it work at scale, and making it fully reproducible. It took some time, but we are finally there. Last week, I released [DeepPVMapper v2](https://github.com/gabrielkasmi/deeppvmapper/releases/tag/v2.0.1). Despite its number, this version is the first one I'm comfortable shipping to anybody, without having to worry that a dependency will not install or that some paths will not work. To run it, you now only have to pull a Docker image, specify your département and your year, and wait for 60 to 90 minutes.

Speed is the second thing I'm now fully satisfied with. Mapping a département used to take up to 10 hours. Moving the decoding of the input image tiles to the GPU shrank it from 6 minutes to a mere 5 seconds per tile.

The only drawback is that the requirements went up: you need a 24 GB GPU to run it at full speed. If you'd like to help reduce the computational requirements, or if you spot an issue (there are necessarily some left), feel free to open an [issue](https://github.com/gabrielkasmi/deeppvmapper/issues) or a [pull request](https://github.com/gabrielkasmi/deeppvmapper/pulls).

### A waltz in four steps

The Docker image downloads the model weights (available on [Hugging Face](https://huggingface.co/gabrielkasmi/bdappv-models)) and the imagery of the département of your choice. All you have to do is to specify a département by its code and a year, for instance the Bouches-du-Rhône in 2026 and Corse-du-Sud in 2024:

```bash
docker run --gpus all -v "$PWD/workspace:/workspace" \
    -e DEPTS="013:2026 02A:2024" ghcr.io/gabrielkasmi/deeppvmapper:latest
```

The available years depend on the IGN: see the [BD ORTHO catalogue](https://geoservices.ign.fr/bdortho) for the full list.

![DeepPVMapper pipeline: classification, segmentation, characterization, post-processing]({{ '/blog/img/blueprint-rooftop-solar-europe/pipeline.svg' | relative_url }})

Then, mapping is done in four steps:

1. **Classification.** The IGN orthophotos (20 cm) are cut into patches, and a classifier flags the patches that contain solar panels. Most of the territory has none, so this step is a filter.
2. **Segmentation.** A segmentation model draws the outline of the panels on the positive patches. The outlines become polygons, and polygons cut by a tile border are merged back.
3. **Characterization.** This is where [pypvroof](https://pypi.org/project/pypvroof/) comes in. It measures the tilt and azimuth of each installation on the IGN LiDAR HD surface model, with a robust fit of the roof plane(s) under the polygon, and splits the polygons that cover several roof planes. When the LiDAR is not available, the MNS Correl (a surface model derived from the aerial images) takes over; when neither works, the values are imputed. Each row says which method produced it. The surface and the installed capacity follow.
4. **Post-processing.** Ground-mounted, agrivoltaic and floating plants are removed (rooftop solar is the target), solar carports are recognized and merged per car park, and installations on buildings built after the LiDAR survey are measured again.

The [documentation](https://docs.deeppvmapper.fr) describes every step and every output column.

The detections of DeepPVMapper already feed [OpenPVMapper](https://deeppvmapper.fr), which cross-references them with other sources (other registries, OpenStreetMap, human verification through [PV Check](https://deeppvmapper.fr/game)) and now holds more than a million detected installations over France.

## 2. To Europe and beyond

### PV and imagery are not only available in France

When I updated `pypvroof`, I was struck by how easy it was to extend it to other countries. Many national and regional mapping agencies publish their surface models as open data, through standard web services. In practice, adding a country to `pypvroof` mostly means adding a service address, a coordinate system and a resolution. `pypvroof` now reads open surface models on the fly in the Netherlands, Switzerland, Poland, Flanders, England, two German Länder and Norway, on top of France: see the [list of covered countries](https://github.com/gabrielkasmi/pypvroof#covered-countries).

You can try it on [Hugging Face Spaces](https://huggingface.co/spaces/gabrielkasmi/pypvroof): draw a polygon on a roof in any of these countries and get its tilt and azimuth.

The surface model is a bonus, though: it refines the characterization, but the detection itself only needs aerial images. And `pypvroof` handles the cases without a surface model: the tilt is imputed, and the azimuth is estimated from the bounding box of the detection polygon.

### Where to get started?

![Map of Europe: open and downloadable high-resolution aerial imagery in France, the Netherlands, Belgium, Luxembourg, Switzerland, Austria, Spain, Denmark, Finland, Estonia, Czechia and Poland; imagery accessible with restrictions in Italy, Germany, Sweden, Norway, the United Kingdom, Portugal, Hungary, Slovakia, Slovenia and Latvia; pypvroof surface models hatched; France, mapped by DeepPVMapper, in dark green]({{ '/blog/img/blueprint-rooftop-solar-europe/europe-map.webp?v=4' | relative_url }})

*Open high-resolution aerial imagery in Europe, as of December 2026. Hatched: countries and regions where `pypvroof` reads an open surface model.*

Aerial imagery is increasingly available as open data. In fact, orthoimagery is one of the [high-value datasets](https://eur-lex.europa.eu/eli/reg_impl/2023/138/oj) that EU member states have been required to publish openly, free of charge, since 2024, even if the implementation remains uneven. Let's make good use of it.

Here is a quick survey of the open aerial imagery at 50 cm or better:

- France: [BD ORTHO](https://geoservices.ign.fr/bdortho) (IGN)
- Netherlands: [Beeldmateriaal Nederland](https://www.beeldmateriaal.nl/)
- Belgium: [Flanders](https://www.vlaanderen.be/datavindplaats/catalogus/orthofotomozaiek-middenschalig-winteropnamen-kleur-meest-recent-vlaanderen) (Digitaal Vlaanderen) and [Wallonia](https://geoportail.wallonie.be/georeferentiel/orthophotos) (SPW)
- Luxembourg: [data.public.lu](https://data.public.lu/en/organizations/administration-du-cadastre-et-de-la-topographie/) (ACT)
- Switzerland: [SWISSIMAGE 10 cm](https://www.swisstopo.admin.ch/en/orthoimage-swissimage-10) (swisstopo)
- Austria: [basemap.at orthophoto](https://basemap.at/en/orthofoto/)
- Spain: [PNOA](https://datos.gob.es/en/catalogo/e0dat0002-ortofotos-pnoa-anual-de-2024-maxima-actualidad) (IGN / CNIG)
- Denmark: [Dataforsyningen](https://dataforsyningen.dk/) (Klimadatastyrelsen)
- Finland: [NLS orthophotos](https://www.maanmittauslaitos.fi/en/maps-and-spatial-data/datasets-and-interfaces/product-descriptions/orthophotos)
- Estonia: [Maa- ja Ruumiamet](https://geoportaal.maaruum.ee/eng/spatial-data/orthophotos/download-orthophotos-p662.html)
- Czechia: [ČÚZK open data](https://www.cuzk.gov.cz/Uvod/Produkty-a-sluzby/Otevrena-data/Otevrena-data-zakladni-informace.aspx)
- Poland: [Ortofotomapa](https://www.geoportal.gov.pl/pl/dane/ortofotomapa-orto/) (GUGiK)

In other countries (Germany, Italy, Sweden, Norway, the United Kingdom...), the imagery exists, but its access is partial or comes with restrictions: it depends on the region, or downloading requires an account or specific terms. These cases have to be checked one by one.

In other words, the raw material to map rooftop solar already exists in a large part of Europe. What is missing is the pipeline that turns it into a registry, and that is the part I have built for France.

### How to get started

The biggest hurdle is to gather training data, for the classification and the segmentation models. A model trained on French roofs and French images will not transfer perfectly to Dutch or Polish ones. The PV systems already mapped in OpenStreetMap should be a good starting point to generate training data: they give the location, and often the outline, of thousands of systems in many of these countries.

If you need labeling, PV Check could be used to crowdsource the manual validation of samples, as was done back in the day with [BDAPPV](https://www.nature.com/articles/s41597-023-01951-4) for France. I'd like to turn PV Check into a platform to crowdsource labels for other mapping projects, on one condition: that the resulting data is redistributed openly.

Then, you can swap the model weights and start mapping a new country... or almost: currently, only `pypvroof` is truly country-agnostic. DeepPVMapper still relies on IGN services at several stages (the image tiles, the coordinate system, the départements, the building database), and further work remains to be done to make it fully country-agnostic. Again, PRs are welcome.

## 3. What's next for DeepPVMapper?

### A truly country-agnostic software

On the pipeline side, the first step is, as mentioned above, to make DeepPVMapper truly country-agnostic, unless a PR beats me to it. The idea is to replace the French layers with generic ones: an image source that any provider can implement, a tile index built from the images themselves, a configurable coordinate system, and a generic "zone" instead of the département. Adding a country should then mean writing an adapter, not forking the code.

### Moving away from baselines

The second, obvious step is to upgrade the models. The current classification and segmentation models were never trained to be the best; they were trained to work. They have more than served their purpose, and it is now time to move away from these baselines. This upgrade pulls in two directions.

First, pushing the accuracy as far as possible. We know the added value of more accurate detections: in [a recent preprint](https://arxiv.org/abs/2609.16294), we showed how remote sensing can be used to audit the official rooftop PV registries, and the quality of such an audit depends directly on the quality of the detections. More modern models will necessarily increase the requirements. They may even make it possible to merge the classification and segmentation steps into a single model.

Second, keeping a lightweight version. 24 GB of memory is not much by current standards, but it remains a lot of compute, and ideally, I would like DeepPVMapper to run on old or local hardware: a DeepPVMapper-lite, that runs with 4 or 8 GB of VRAM. Once the accuracy boundary is pushed, the idea is to develop frugal models. For the segmentation, this has already been done: thanks to Ojas Kasana's [contribution](https://github.com/gabrielkasmi/deeppvmapper/pull/20), a SegFormer-B0 with 3.7 million parameters matches the current DeepLabV3. A frugal classification model remains to be done.

### Open questions

A few questions remain open.

**Solar thermal collectors.** Solar water heaters look a lot like PV panels from the sky, and they are a common source of false positives. I think they should be integrated as a class of their own, which would make it possible to remove them from the PV map, and to map them as well. But this requires training data.

**Keeping track of performance.** Several years of rooftop PV mapping have made me quite aware of the traps, edge cases and countless false detections of the current models. To evaluate the progress made by new models, I'd like to build a benchmark that tracks performance across diverse situations (urban and rural areas and variety of rooftops), diverse PV systems (colors, but also sizes) and diverse rooftop types or confusing situations. It will most likely focus on France.

**Country-wise or pan-European?** Should models be trained country by country, or should we aim for a single pan-European model? I don't have a definite answer. On my side, I intend to stay focused on France, and I would be glad to see others explore this question.

**A new training dataset.** Once these questions are addressed, the next step is a new training dataset. It should contain more PV systems, but also a better signal, leveraging the experience of the past years of mapping. OpenPVMapper, with its cross-referenced detections and the labels from PV Check, is a very good starting point.

If you'd like to get involved in any of these questions, feel free to message me. Student projects are also welcome.

## 4. Closing thoughts

Mapping rooftop solar in Europe is not *mainly* a research problem anymore. The detection works, the characterization works in several countries, and the open data is there. It is an engineering and community problem: adapting the pipeline to each country's data, checking that the models hold up, and keeping the maps up to date.

I will probably map a country or two myself, if time permits. But I cannot do it for every country, and the people who know the local data, the local roofs and the local needs are better placed than me. What I can offer is a blueprint: an open pipeline to fork, a characterization library that already covers several countries, and a place to host the results.

Several people already work on the topic in their own country. I hope that this repository can serve as a starting point for their work, and that their maps end up next to the French one.

If you know the open imagery of your country, would like to map it, want to help make the pipeline country-agnostic or train models, or simply need rooftop PV data for your work, feel free to reach out to me. The code is on [GitHub](https://github.com/gabrielkasmi/deeppvmapper), the documentation on [docs.deeppvmapper.fr](https://docs.deeppvmapper.fr), and the data on [deeppvmapper.fr](https://deeppvmapper.fr).
