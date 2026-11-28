# Changelog

## 0.3.1 - 2026-11-10 (draft for review)

- Subtitle: dropped "Practical" and changed "Framework" to "Approach".
- Abstract: the work started with the question "who is my government?" and the unified mental model behind it; Juricode is the result. Election districts lead the list of existing systems, and the lookup returns "an" ordered set.
- Removed the copyright line under the abstract.
- Purpose: the closing question now reads "who is (all) my government at this address?"
- Working Definition: a Juricode requires a geocode and a boundary dataset; an address is a precursor, not a requirement.
- Working Definition: the result is "a set of jurisdictional layers and their public entities".
- Why a Jurisdiction Index Is Needed: rewritten around the singular mental model of Government, the federated reality and its coordination costs; Table 1 moved to the Related Work appendix.
- Data Sources: separated the requirement (authoritative, accurate sources) from the implementation (Census TIGER/Line); "corrections" became "contributions".
- Jurisdiction Record: reordered to name, level, identifier, shape, parent, with the shape described in plain language.
- Identifiers: named the Open Civic Data repository instead of "upstream", attributed keying to Jurisdictional, and removed the plan to propose OCD-IDs (tracked as a Jurisdictional issue).
- API and Output Shape: the eleven layers are a numbered list, the response is undated, and the closing "important point" sentences became one direct statement.
- Visualization: captions now say what the two figures show (early-build views of two addresses); production captures are still to come.
- Practical Uses: "Journalism and research" replaces "Data interoperability" (and in the abstract's list of uses).
- Limits and Conclusion: plainer wording ("it has limitations", "a practical civic use case", "across federated governments").
- Related Work: reordered from Census sources through precedents to commercial services; credited James Turk (OpenStates) and James McKinney (Popolo).
- Added a Data Maintenance section after Limits: the requirement (sourced, re-checked, reviewed changes) and how Jurisdictional meets it.
- Moved the set-notation equation to a new appendix, Formal Statement, credited as an AI-contributed formalization and restated over a point.

## 0.3.0 - 2026-11-10 (draft for review)

- Added an Identifiers section: Census GEOID plus level, the Open Civic Data division id wherever one exists, and Census of Governments unit ids for special districts.
- Added a Coverage section against the 2022 Census of Governments, checked 2026-11-10 from production.
- Replaced the example response with the live `/api/v1/juricode` shape (eleven layers, each with a GEOID and OCD-ID) and linked the civic.bot Explorer.
- Said plainly that special districts are listed but have no boundaries yet, and softened "complete" claims to match.
- Noted that the ordering is partial, and ordered the SQL by a numeric level rank.
- Related work: added Open Civic Data, Cicero and the Census of Governments; recorded the April 2025 retirement of Google's Representatives API.
- Added the copyright line; removed two unused references.

## 0.2.0 - 2026-03-25

- Rewrote the Juricode paper in a plainer, more utilitarian policy-document style.
- Compressed the structure around definition, lookup model, practical uses, limits, and related work.
- Kept the layered screenshots in the body while reducing promotional and explanatory padding.

## 0.1.5 - 2026-03-15

- Moved the Juricode screenshots deeper into the Visualization narrative so they read as part of the body text.
- Reduced the image width to fit more naturally inside the two-column layout.

## 0.1.4 - 2026-03-15

- Replaced the floating full-width figure block with inline figures so the screenshots appear inside the Visualization section instead of floating to the end of the PDF.
- Updated the paper version after the figure placement fix.

## 0.1.3 - 2026-03-15

- Added two layered Juricode screenshots to the Visualization section of the paper.
- Copied the provided screenshots to stable ASCII filenames under `figures/` for use in source and PDF builds.
- Updated the paper version after the figure insertion.

## 0.1.2 - 2026-03-15

- Added precedent references for DemocracyMap and Your Own Democracy (YOD) in the appendix.
- Expanded the bibliography and source list to support those references.
- Updated the draft version after the new citations and related-work edits.

## 0.1.1 - 2026-03-15

- Reframed the paper around the user-centered design question "who is my government?"
- Moved `Related Work` from the main narrative into an appendix.
- Updated the application framing and conclusion to better match the user-facing narrative.

## 0.1.0 - 2026-03-15

- Established the initial public-draft version for the Juricode whitepaper.
- Removed `Civic Studio` from the front matter and aligned author metadata across the Markdown and LaTeX sources.
- Added publication-oriented version, status, and PDF metadata to the LaTeX build.
