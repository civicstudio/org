# Civic Studio whitepapers

Sources for the papers Civic Studio publishes.
Each paper keeps its manuscript, `VERSION`, `CHANGELOG.md` and built PDF.
The website lists them on research projects (`civic-studio-website/_data/projects.json`, `papers`).
Built PDFs live in the org bucket, not the website repo: `s3://civic-studio/assets/docs/`, served at `https://civic-studio.s3.us-west-1.amazonaws.com/assets/docs/<slug>-v<version>.pdf`.

| Paper | Research project | Version | Status | Source |
|---|---|---|---|---|
| Shared Context from Public Meetings: Distilling Public Meetings into Typed and Linked Data | GovCenter Research | 0.2.0 | Draft for review 2026-11-11 (0.1.0 "From Recording to Record" published 2026-11-02) | `govcenter_meeting_distillation_whitepaper/` |
| Reflexive Domain Modeling: An Organizational Digital Twin for Coherence Validation | Service Design Research | 0.1.0 | Published 2026-11-02 | `reflexive_domain_modeling_whitepaper/` |
| Juricode: A Spatial Index of Governance | Jurisdictional Research | 0.3.1 | Draft for review 2026-11-10 (0.2.0 published 2026-03-25) | `juricode_whitepaper.tex` (this folder) |
| Public Service Saturation | Jurisdictional Research | 0.3.0 | Draft | `public_service_saturation_whitepaper/` |
| GeoWebDNS and Service Location Resolution | Jurisdictional Research | 0.1.1 | Draft | `geowebdns_service_location_whitepaper/` |
| Refactoring Government: Inputs, Outputs, and the Work of Reaching Everyone | Service Design Research | 0.2.0 draft | Draft for review, 2026-11-10 (not for distribution: embargoed .gov figures) | `refactoring_government_whitepaper/` (manuscript `REFACTORING_GOVERNMENT.md`; direction `OUTLINE.md`) |
| Which Local Law Governs Here? (LOCUS and the controlling jurisdiction) | Jurisdictional Research | — | Outline, 2026-11-10 | `locus_controlling_authority_whitepaper/OUTLINE.md` |

## Building

The two November papers build with the Pandoc/Tectonic arXiv pipeline in `~/workspace/service-design-whitepaper`:

```sh
cd ~/workspace/service-design-whitepaper
./build.sh --meta <paper>/metadata.yaml --source <paper>/README.md --name <name>   # GovCenter
./build.sh papers/service-design                                                   # Reflexive Domain Modeling
./build.sh --meta <paper>/metadata.yaml --source <paper>/REFACTORING_GOVERNMENT.md --name refactoring-government   # Refactoring Government
```

Output lands in that repo's `dist/<name>/`; copy the PDF here, then upload it (below).
Juricode and GeoWebDNS were built from their `.tex` sources.

## Drafting in HTML

Papers are drafted and read as HTML on civic.studio, at `https://civic.studio/papers/<slug>/`; the PDF is made when a version is released.
The manuscript here stays the single source.
After editing one, regenerate its page from the website repo:

```sh
cd ~/workspace/civic-studio-website
bin/sync-papers            # all papers, or: bin/sync-papers <slug>
```

Each paper's `slug` and `source` are listed under `papers` in `civic-studio-website/_data/projects.json`.
The script takes the version from `VERSION` and the date from the top `CHANGELOG.md` entry, and links the PDF only once the bucket serves `<slug>-v<version>.pdf` (it prints the upload command when it doesn't).

## Publishing a new version

1. Bump `VERSION` and add a `CHANGELOG.md` entry.
2. Rebuild and copy the PDF here.
3. Upload it: `aws s3 cp <file>.pdf s3://civic-studio/assets/docs/<slug>-v<version>.pdf --content-type application/pdf`.
   Confirm the public URL returns 200 with `application/pdf` before linking it.
4. Run `bin/sync-papers <slug>` in the website repo; it links the PDF once the URL is live.
