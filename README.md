# OpenNatureAI

**AI for predicting species distributions in data-poor regions.**

OpenNatureAI is an experimental development project by [Vizzuality](https://www.vizzuality.com) (Simbiótica S.L.). It builds open, reproducible AI methods to estimate where species occur when there are only a few records. It also measures how confident those estimates are, so they can support conservation and planning decisions.

This repository is the project's entry point. It describes the project and links to the repositories where the work happens.

> Official title: *OpenNatureAI: Desarrollo de una tecnología de Inteligencia Artificial para la predicción de biodiversidad y optimización de la conservación en regiones con vacíos de información.*

## Why

Biodiversity data are fragmented, scattered and often hard to access. Demand for reliable nature information keeps growing, from conservation and public policy to corporate reporting (TNFD, SBTN, the Global Biodiversity Framework). Yet many places still have no reliable answer to three basic questions: which species are present, how their habitats are changing, and where action would have the most impact.

## Objectives

1. **Data pipeline:** a reproducible pipeline that integrates and validates biodiversity records (GBIF, BIEN, iNaturalist, PREDICTS) and environmental variables.
2. **Model comparison:** traditional species distribution models (Maxent, logistic regression) compared with machine-learning and deep-learning approaches under data scarcity, all with the same data, splits and metrics.
3. **Uncertainty:** quantified confidence for every prediction (ROC-AUC, PR-AUC, TSS, calibration, bootstrap and ensembles), shown as uncertainty maps.
4. **Language layer:** large language models that extract ecological knowledge (habitats, threats, conditions) from text and explain predictions in plain language.

## Approach

The work is organised in two lines:

- **InteractiveSDMs:** fit or refine a species range map in the browser from a few records and/or a text description, with an uncertainty band that updates on every edit. It builds on SINR-family models (SINR, FS-SINR, LE-SINR) as a global prior, plus satellite embeddings (TESSERA, AlphaEarth Foundations) as local covariates.
- **OpenRanges Map:** an open comparison of existing species range and habitat products: where they agree, where they differ, and why.

The project is experimental, so methods evolve as the field moves. Changes from the original plan are documented and justified.

## Work packages

| WP | Topic |
|---|---|
| PT1 | Project management and technical coordination |
| PT2 | Data acquisition and quality control |
| PT3 | Feature engineering and spatial validation design |
| PT4 | Comparative modelling |
| PT5 | Uncertainty quantification, prediction and mapping |
| PT6 | Synthesis, reporting and scalability |

## Repositories

Some repositories are private while work is in progress; the links only work for members of the Vizzuality organisation.

### Active

| Repository | What | WP |
|---|---|---|
| [opennatureai_sinr_experiments](https://github.com/Vizzuality/opennatureai_sinr_experiments) | Main research repository: interactive refitting around a SINR prior with satellite embeddings and uncertainty; Swiss, English and New South Wales pilots; baselines against Maxent and other standard methods; demo apps | PT2–PT5 |
| [sdm-webgpu](https://github.com/Vizzuality/sdm-webgpu) | SINR running on WebGPU inside a deck.gl-raster map: species ranges computed in the browser as the map renders | PT4, PT5 |
| OpenRanges Map | *Planned:* comparison pipeline and website for species range products | PT2, PT4, PT6 |

### Earlier project work (Oct–Nov 2025)

| Repository | What | WP |
|---|---|---|
| [open-nature-ai-poc](https://github.com/Vizzuality/open-nature-ai-poc) | Training and evaluation of FS-SINR and LE-SINR on AWS SageMaker, and an active-learning module that selects where new records would help most | PT4, PT5 |

### Background (prior work, before the project)

These repositories predate OpenNatureAI and are not part of the funded work. They are listed because they shaped the project's direction.

| Repository | What | Date |
|---|---|---|
| [sinr_testing](https://github.com/Vizzuality/sinr_testing) | Fork of the original SINR code (Cole et al., ICML 2023): Vizzuality's first hands-on tests of global species range models | Mar 2024 |
| [Prototype-Nature-AI](https://github.com/Vizzuality/Prototype-Nature-AI) | Notebooks exploring current LLMs as a prototype "foundational nature AI" for biodiversity and conservation questions | Sep 2024 |

## Collaboration

OpenNatureAI works alongside the [Open Nature](https://open-nature.org) network, drawing on its work and ideas.

## Licence

To be defined for each repository before public release.

## Funding

<!-- Replace this comment with the logo strip: EU emblem with "Cofinanciado por la Unión Europea", Fondo Europeo de Desarrollo Regional (FEDER), Gobierno de España / Ministerio, Red.es, RedIA. Use the official files from the Red.es communication kit. -->

**[LOGOS PLACEHOLDER]**

This project is co-funded by the European Union through the European Regional Development Fund (Fondo Europeo de Desarrollo Regional, FEDER) and Red.es, under the 2025 call for research and development projects in artificial intelligence and other dual technologies and their integration into value chains (C003/25-ED).

Beneficiary: Simbiótica S.L. (Vizzuality), NIF B85781052 · File no. 2025/0325/00288015
