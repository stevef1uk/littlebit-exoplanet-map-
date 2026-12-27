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

For reproducibility, the project should publish the dataset versions, target-selection procedure, train/test split, feature definitions, evaluation code, confusion matrix, threshold-selection method, and per-target diagnostic plots alongside these headline metrics.

## Reproduce or inspect the workflow

Before attempting to reproduce results, record:

- NASA MAST query parameters and retrieval dates.
- TESS sector, cadence, product type, and FITS provenance for each light curve.
- Detrending and quality-flag handling.
- BLS search ranges and detection thresholds.
- Stellar and transit features supplied to the classifier.
- Training data provenance, split strategy, class balance, and model version.
- Cross-match catalogue versions and the criteria used to label recoveries or candidates.

Do not treat a model score alone as a planet confirmation. Review the light curve, odd/even transit depths, secondary eclipses, centroid information, stellar parameters, and relevant follow-up evidence.

## Deploy the interactive map

This repository can be deployed as a static site using DigitalOcean App Platform:

1. Commit the map HTML file to the repository as `index.html` (the site entry point).
2. Push the repository to GitHub.
3. In DigitalOcean App Platform, create an app and connect the GitHub repository.
4. Select the repository branch and configure the component as a **Static Site**.
5. Set the source directory to the repository root (`/`). Use `/` as the output directory if the deployment setup asks for one.
6. Deploy, then use the generated public URL in the **Explore the interactive 3D exoplanet map** link near the top of this README.
7. Optionally connect a custom domain.

If you keep the map file under a subdirectory, update the static-site configuration and README link accordingly. The HTML map generated for this project includes its Plotly JavaScript dependency inline, so it can be served as a static page without a Python or Node.js backend.

## LinkedIn announcement

The following copy is intended for a LinkedIn post. Replace the map URL with the public deployment URL before publishing.

---

While I sleep, a Raspberry Pi cluster in my home office hunts for exoplanets in NASA space-telescope data. 🔭🪐

I built **LittleBit AI Fabric** as an open-weights, self-hosted AI and ML platform running on k3s across four different compute architectures behind one unified gateway.

The platform started with practical workloads in my alpine chalet. Then I asked a more ambitious question: could the same home cluster help analyse exoplanet signals in NASA TESS light curves?

The Exoplanet Observatory brings together:

- **Automated light-curve analysis:** retrieve TESS 2-minute SPOC FITS products, detrend stellar light curves, and search for periodic transit-like signals with Box Least Squares.
- **ML-assisted triage:** use a Gradient Boosted Decision Tree trained on archived Kepler and TESS examples to help prioritize signals for review.
- **Catalogue cross-checking:** compare promising signals with NASA planet and TOI catalogues, then index results for search and reporting.
- **A 3D view of the results:** explore the project’s exoplanet catalogue around Earth, from nearby candidates to objects thousands of light-years away.

🌌 **Explore the interactive 3D map:**  
[INSERT YOUR PUBLIC MAP URL]

The map includes spectral-type colours, distance shells, depth drop-lines, and visual markers for habitable-zone candidates and entries flagged as confirmed or blind recoveries in the project catalogue.

These are research candidates and reported recoveries—not a claim that every signal is a confirmed planet. The aim is to make the pipeline, evidence, and follow-up process inspectable.

You don't need a hyperscaler to build interesting AI infrastructure—or to explore the universe from home.

#AI #MachineLearning #RaspberryPi #Kubernetes #k3s #EdgeAI #Homelab #SelfHosted #NASA #TESS #Exoplanets #Astrophysics #CitizenScience #DataScience #LittleBitAIFabric

---

## Project status and contribution

This is an evolving research and engineering project. Issues, reproducibility feedback, scientific review, and suggestions for improving the pipeline are welcome.

When reporting a result, please include the target identifier, source data product, processing configuration, and diagnostic evidence so that it can be independently reviewed.
