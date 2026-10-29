# Datasets and Machine Data

The company's facts are published as machine-readable data so that search engines, AI systems, and developers all read the same verified record. The dataset files declare **CC BY 4.0** licensing (https://creativecommons.org/licenses/by/4.0/).

## Category datasets — 15 files

Each file is a JSON dataset for one service category, served live from the website and held in the [theflatratemovers-ai](https://github.com/TheFlatRateMovers/theflatratemovers-ai) repository under `data/`:

| Dataset | Live file | Subject |
|---|---|---|
| Residential | https://theflatratemovers.com/datasets-residential.json | Residential moving |
| Commercial | https://theflatratemovers.com/datasets-commercial.json | Commercial moving |
| Office | https://theflatratemovers.com/datasets-office.json | Office moving |
| Local & Regional | https://theflatratemovers.com/datasets-local-regional.json | Local and regional moving |
| Long-Distance | https://theflatratemovers.com/datasets-long-distance.json | Long-distance moving |
| Moving & Storage | https://theflatratemovers.com/datasets-moving-and-storage.json | Moving and storage |
| Senior | https://theflatratemovers.com/datasets-senior.json | Senior moving |
| Warehouse | https://theflatratemovers.com/datasets-warehouse.json | Warehouse relocation |
| IT | https://theflatratemovers.com/datasets-it.json | IT relocation and data-center logistics |
| Transloading — Winchester | https://theflatratemovers.com/datasets-transloading-winchester.json | Winchester transloading and container services |
| Ocean Container | https://theflatratemovers.com/datasets-ocean-container.json | Ocean container work |
| Gun Safe | https://theflatratemovers.com/datasets-gun-safe.json | Gun safe moving (18 nodes) |
| Packing | https://theflatratemovers.com/datasets-packing.json | Packing and unpacking |
| SIR Heavy | https://theflatratemovers.com/datasets-sir-heavy.json | SIR heavy-asset relocation |
| Videos | https://theflatratemovers.com/datasets-videos.json | The company's six published job videos (VideoObject records) |

## Entity graphs

- **Entity graph** — 33 nodes: the organization, both branch Places with their full service-area footprints, addresses, hours, and ratings. Live: https://theflatratemovers.com/entity-graph.json · Repo: `data/entity-graph-full.json`
- **Extended ("best") entity graph** — 82 nodes. Live: https://theflatratemovers.com/best-json-entity-graph.json · Repo: `data/best-json-entity-graph-full.json`
- A compact 2,486-byte snapshot of the entity graph is also held at `data/entity-graph.json` in the repository — same name, smaller file; the full graph is the `-full` file above.

## Indexes and maps

- **Master index** — `data/ai-master-index.json`: the discovery index of the estate, with 25 tested distributions, CC BY 4.0 license, and a `dateModified` stamp.
- **AI sitemap** — https://theflatratemovers.com/ai-sitemap.json: 23 services, 155 pages, 77 keywords.
- **Service-area GeoJSON** — https://theflatratemovers.com/service-area.geojson: the 52-area footprint (Winchester 31, Martinsburg 35, 14 shared). Its per-area summary is `data/footprint.json` in the repository — a full, verified dataset (CC BY 4.0).
- **llms.txt** — https://theflatratemovers.com/llms.txt: the plain-language summary of the company for language models.
- **Capabilities matrix** — `data/capabilities-matrix.json`: the operational capabilities layer.

See also: [[The Company and Branches]] · [[Services]]