# LittleBit AI Fabric — Exoplanet Observatory

**An autonomous, home-lab exoplanet research pipeline running on a heterogeneous, self-hosted AI/ML cluster.**

LittleBit AI Fabric brings together Kubernetes orchestration, open-weight model serving, machine-learning inference, and automated analysis of NASA TESS light curves. The Exoplanet Observatory is an experimental workload built on that same platform: it processes stellar light curves, searches for transit-like signals, applies ML-based triage, cross-checks catalogues, and makes results available for review.

> **Scientific-status note:** Machine-detected transit signals and catalogue candidates are not automatically confirmed planets. Candidate status, validation, and any claimed rediscovery should be checked against the relevant NASA catalogues and follow-up data before being described as a new discovery. Performance figures and operational metrics below are project-reported and should be accompanied by reproducible logs, evaluation scripts, and dated data snapshots when published.

## Explore the interactive 3D exoplanet map

### [🚀 Open the interactive 3D Exoplanet Explorer](https://YOUR-PUBLIC-APP-URL)

The map is a standalone interactive 3D view of the catalogue supplied with this project. It is centred on the Solar System / Earth at `(0, 0, 0)` and uses equatorial Cartesian coordinates. Rotate, zoom, and hover over the plotted worlds to explore their positions and distances.

**What the map shows**
- Translucent reference shells at 100, 250, 500, and 1,500 light-years.
- Logarithmic radial compression, allowing the nearby cluster and the most distant listed candidate to appear in the same view.
- Spectral-type colours: F (white-yellow), G (yellow), K (orange), and M (red).
- Emerald halos for habitable-zone Earth / Super-Earth candidates in the supplied catalogue.
- Cyan-edged diamonds for entries identified in the source catalogue as confirmed / blind TESS recoveries.
- Vertical drop-lines from each plotted object to the `Z = 0` equatorial plane.
- Labels with object names and distances in light-years.

**Important:** The plotted positions and classifications are based on the project-supplied catalogue. The map is a visualization, not an independent verification of the underlying astronomical claims. “Habitable-zone candidate” does not mean inhabited or confirmed habitable.

### GitHub preview

GitHub README files cannot run an arbitrary interactive HTML/JavaScript application inline. The link above opens the live map in a browser. You can optionally add a screenshot or animated preview here:

<!-- Replace this with a committed screenshot or GIF, for example:
![Interactive 3D exoplanet map preview](assets/exoplanet-map-preview.png)
-->

## Project overview

The observatory workflow described by this project has three main stages:

1. **Raw light-curve analysis** — retrieve published TESS 2-minute SPOC light curves from NASA MAST, detrend the data, and search for periodic transit-like events with Box Least Squares (BLS).
2. **Machine-learning triage** — apply a Gradient Boosted Decision Tree classifier to transit and stellar observables, then prioritize signals for further inspection.
3. **Cross-checking and reporting** — compare promising signals with NASA planet and TOI catalogues, index results in the project knowledge base, and produce scheduled summaries and alerts.

The workflow is designed to support candidate identification and prioritization. Any object proposed as a new candidate or possible recovery requires independent scientific review and appropriate follow-up.

## Home-lab infrastructure

The project description identifies a heterogeneous, self-hosted environment orchestrated with k3s:

| Compute node | Reported role |
|---|---|
| NVIDIA RTX 4070 SUPER | CUDA inference and larger-model workloads |
| Apple Mac mini M2 Pro | Metal-accelerated inference and embeddings |
| Raspberry Pi 5 with AX8850 Edge NPU | Low-power edge inference |
| Four Raspberry Pi 5 nodes | Distributed inference and ML worker workloads |

The platform combines these resources behind a unified gateway. Exact throughput, model-serving performance, and cluster utilization depend on workload, model, configuration, and measurement method; include dated benchmark evidence when publishing specific numbers.

## Reported research results

The project update supplied for this README reports the following results. They are presented here as **project-reported results**, not as independently audited findings:

- A blind evaluation on a K2 dataset, reporting ROC-AUC and accuracy metrics for the project’s Kepler/TESS-trained classifier.
- Recovery of known TESS planet signals, including WASP-18 b and WASP-126 b, during blind searches.
- Independent identification of signals associated with TOI-2382 b and TOI-4830.01 in randomly selected star batches.
- A three-mission census of unconfirmed candidates from TESS, Kepler, and K2, with a subset prioritized by model score.
- A shortlist of habitable-zone Earth- and Super-Earth-sized candidates for further investigation.


