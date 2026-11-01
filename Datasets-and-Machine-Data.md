# Datasets and Machine Data

The company's facts are published as machine-readable data so that search engines, AI systems, and developers all read the same verified record. The dataset files declare **CC BY 4.0** licensing (https://creativecommons.org/licenses/by/4.0/).

## Dataset files — 37 files

Each file is a JSON dataset — the per-category datasets plus the estate's registry and evidence datasets — served live from the website and held in the [theflatratemovers-ai](https://github.com/TheFlatRateMovers/theflatratemovers-ai) repository under `data/`:

| Dataset | Live file | Subject |
|---|---|---|
| Answer Evidence | https://theflatratemovers.com/datasets-answer-evidence.json | Answer-engine evidence: questions, fragments, observations |
| Archive Registry | https://theflatratemovers.com/datasets-archive-registry.json | Archive targets, captures, deposits and verification runs |
| Commercial | https://theflatratemovers.com/datasets-commercial.json | Commercial moving |
| Crating | https://theflatratemovers.com/datasets-crating.json | Custom crating |
| Crawl Presence | https://theflatratemovers.com/datasets-crawl-presence.json | Crawl-presence registry: captures, robots posture, signal log |
| Data Center Relocation | https://theflatratemovers.com/datasets-data-center-relocation.json | Data center relocation, physical layer |
| FF&E Logistics | https://theflatratemovers.com/datasets-ffe-logistics.json | FF&E logistics |
| Final Mile | https://theflatratemovers.com/datasets-final-mile.json | Final-mile delivery |
| Government | https://theflatratemovers.com/datasets-government.json | Government moving |
| Gun Safe | https://theflatratemovers.com/datasets-gun-safe.json | Gun safe moving (18 nodes) |
| Industrial & Commercial | https://theflatratemovers.com/datasets-industrial-commercial.json | Industrial & commercial services taxonomy |
| Industrial Offices | https://theflatratemovers.com/datasets-industrial-offices.json | Industrial office settings and site types |
| Intent Coverage | https://theflatratemovers.com/datasets-intent-coverage.json | Intent coverage: query rubric and outcome evidence |
| ISPM 15 | https://theflatratemovers.com/datasets-ispm15.json | ISPM 15 export packing |
| IT | https://theflatratemovers.com/datasets-it.json | IT relocation and data-center logistics |
| Junk Removal | https://theflatratemovers.com/datasets-junk-removal.json | Junk removal |
| Local & Regional | https://theflatratemovers.com/datasets-local-regional.json | Local and regional moving |
| Local Graph Registry | https://theflatratemovers.com/datasets-local-graph-registry.json | Local-business graph registry: third-party records and corrections |
| Long-Distance | https://theflatratemovers.com/datasets-long-distance.json | Long-distance moving |
| Medical & Lab Relocation | https://theflatratemovers.com/datasets-medical-lab-relocation.json | Medical & laboratory equipment relocation |
| Military | https://theflatratemovers.com/datasets-military.json | Military moving |
| Moving & Storage | https://theflatratemovers.com/datasets-moving-and-storage.json | Moving and storage |
| Ocean Container | https://theflatratemovers.com/datasets-ocean-container.json | Ocean container work |
| Office | https://theflatratemovers.com/datasets-office.json | Office moving |
| Packing | https://theflatratemovers.com/datasets-packing.json | Packing and unpacking |
| Piano & Antique | https://theflatratemovers.com/datasets-piano-antique.json | Piano, antique and white-glove moving |
| Residential | https://theflatratemovers.com/datasets-residential.json | Residential moving |
| Route 81 | https://theflatratemovers.com/datasets-route81.json | Route 81 corridor dispatch |
| Search Index | https://theflatratemovers.com/datasets-search-index.json | Search-index supply and observation registry |
| Senior | https://theflatratemovers.com/datasets-senior.json | Senior moving |
| SIR Heavy | https://theflatratemovers.com/datasets-sir-heavy.json | SIR heavy-asset relocation |
| Transloading | https://theflatratemovers.com/datasets-transloading.json | Transloading |
| Transloading — Inland Port | https://theflatratemovers.com/datasets-transloading-inland-port.json | Virginia Inland Port transloading |
| Transloading — Winchester | https://theflatratemovers.com/datasets-transloading-winchester.json | Winchester transloading and container services |
| Videos | https://theflatratemovers.com/datasets-videos.json | The company's six published job videos (VideoObject records) |
| Warehouse | https://theflatratemovers.com/datasets-warehouse.json | Warehouse relocation |
| Warehouse Racking | https://theflatratemovers.com/datasets-warehouse-racking-relocation.json | Warehouse racking relocation |

## Entity graphs

- **Entity graph** — 38 nodes: the organization, both branch Places with their full service-area footprints, addresses, hours, and ratings. Live: https://theflatratemovers.com/entity-graph.json · Repo: `data/entity-graph-full.json`
- **Extended ("best") entity graph** — 97 nodes. Live: https://theflatratemovers.com/best-json-entity-graph.json · Repo: `data/best-json-entity-graph-full.json`
- A compact 2,486-byte snapshot of the entity graph is also held at `data/entity-graph.json` in the repository — same name, smaller file; the full graph is the `-full` file above.

## Indexes and maps

- **Master index** — `data/ai-master-index.json`: the discovery index of the estate, with 492 signed distributions, CC BY 4.0 license, and a `dateModified` stamp.
- **AI sitemap** — https://theflatratemovers.com/ai-sitemap.json: 28 services, 210 pages, 92 keywords.
- **Service-area GeoJSON** — https://theflatratemovers.com/service-area.geojson: the 53-area footprint (Winchester 32, Martinsburg 35, 14 shared). Its per-area summary is `data/footprint.json` in the repository — a full, verified dataset (CC BY 4.0).
- **llms.txt** — https://theflatratemovers.com/llms.txt: the plain-language summary of the company for language models.
- **Capabilities matrix** — `data/capabilities-matrix.json`: the operational capabilities layer.

See also: [[The Company and Branches]] · [[Services]]