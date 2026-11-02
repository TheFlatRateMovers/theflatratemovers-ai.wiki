# Datasets and Machine Data

The company's facts are published as machine-readable data so that search engines, AI systems, and developers all read the same verified record. The dataset files declare **CC BY 4.0** licensing (https://creativecommons.org/licenses/by/4.0/).

## Dataset files — 38 files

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
| Freight Rework | https://theflatratemovers.com/datasets-freight-rework.json | Freight rework & transloading |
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
| Transloading: Inland | https://theflatratemovers.com/datasets-transloading-inland.json | Inland transloading |
| Transloading: Winchester | https://theflatratemovers.com/datasets-transloading-winchester.json | Winchester transloading hub |
| Videos | https://theflatratemovers.com/datasets-videos.json | Video library |
| Warehouse | https://theflatratemovers.com/datasets-warehouse.json | Warehouse moving |
| Warehouse Racking | https://theflatratemovers.com/datasets-warehouse-racking.json | Warehouse racking installation |

## Entity graphs

- **Entity graph** — https://theflatratemovers.com/entity-graph.json — 39 nodes, 1,018 triples, covering the company, its branches, services, and standards.
- **Extended ("best") entity graph** — https://theflatratemovers.com/best-json-entity-graph.json — 98 nodes, 1,700 triples, extending the core graph with deeper service, location, and protocol coverage.

## Master index

- **ai-master-index.json** — https://theflatratemovers.com/ai-master-index.json — a canonical manifest of **29 services**, **498 distributions**, **38 dataset files**, and the estate's evidence. Its root `distributions` array is the only machine-readable list of every signed distribution.

## Service-area GeoJSON

- **service-area.geojson** — https://theflatratemovers.com/service-area.geojson — the company's service areas as polygon features.

## AI sitemap

- **ai-sitemap.json** — https://theflatratemovers.com/ai-sitemap.json — the AI-facing sitemap: **29 services, 212 pages**, and **38 dataset files** as URL entries, with `lastmod` dates.