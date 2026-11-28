# Which Local Law Governs Here? Attributing US Ordinance Text to the Controlling Jurisdiction at an Address

> **Draft outline, in progress, open to feedback.**
> Not a manuscript.
> Nothing here is published, and the LOCUS authors have not been contacted.
> Every claim below is either cited or listed under "Measure first".

*Working author: Ryan Wold, Civic Studio · Research project: Jurisdictional Research · Outline started 2026-11-10*

Source memo: [`LOCUS_ASSESSMENT.md`](LOCUS_ASSESSMENT.md), a positioning and integration memo written in jurisdictional on 2026-07-01 and moved here on 2026-11-03.
The memo argues; this paper measures.
Sibling papers: [`../JURICODE_WHITEPAPER.md`](../JURICODE_WHITEPAPER.md) (source of truth: `../juricode_whitepaper.tex`, 0.3.0), [`../geowebdns_service_location_whitepaper/`](../geowebdns_service_location_whitepaper/).

## Working question

From an address, how much of US local law can be attributed to the jurisdiction that controls there?
Where does county-level harmonization give the wrong layer?

## Stance

Methodology first and neutral, following jurisdictional's `docs/RESEARCH.md`.
- Describe how local law is organized; take no policy position on it.
- LOCUS's opacity, enforcement discretion, paternalism and problem salience scores are the authors' model outputs, reported as such, never as facts about a place.
- Absence is a dated claim: "no LOCUS record matched as of <date>, here is what we checked".
- The same method runs on every sampled county; no hand-picked examples.
- Publish the method, the match table and the code with the result.

## What the paper can claim now (cited)

### LOCUS: coverage and stated limits

Source: Peskoff, Barrow, Vu, Davenport, *Freeing the Law with LOCUS: A Local Ordinance Corpus for the United States*, arXiv:2606.19334 (submitted 2026-06-17; abstract page checked 2026-11-10).
Dataset: `LocalLaws/LOCUS-v1` on Hugging Face (dataset card checked 2026-07-01; licence tag `cc-by-nc-4.0` re-checked 2026-11-10).

- Raw corpus: ordinance codes from 9,239 cities and counties, about 7M OCR'd PDF pages.
- County-harmonized layer: for each county, the longest code among the county's own code and its largest city's code, by page length.
  It covers 2,309 of 3,144 counties, about 94% of the US population.
- Annotations: 2,211,516 chunks labeled by ModernBERT classifiers trained on GPT-5.4-nano labels (`function`, `topic`), plus four continuous scored dimensions.
- Geography fields: `state`, `city`, `county` (names) and `source_jurisdiction_type`; no FIPS or GEOID.
- The authors' stated limit: the harmonization "does not determine which rule controls for a particular person, parcel, business", and a useful system must "identify the relevant jurisdictional layer and reason about overlap, delegation, and conflict among sources of authority".
- The dataset card says it should not be treated as legal advice.

To do before drafting: re-quote each figure and phrase from the paper itself, with page or section numbers.
The figures above are carried from the 2026-07-01 memo.

### Juricode: what the stack returns

Source: the Juricode paper (0.3.0) and the live API.
- `GET https://jurisdictional.org/api/v1/juricode?lat=&lng=` returns an ordered list of jurisdictions containing the point, each with `name`, `level`, `geoid` and `ocd_id`.
- Example, 2026-11-10, for 38.3566, −121.9877 (central Vacaville): 11 layers, including county `06095` (Solano), place `0681554` (Vacaville), city council district 3 and Vacaville Unified.
- Stated limits (Juricode 0.3.0 §Limits): boundary errors and geocoding errors carry through; special districts are listed but not yet in the stack; boundaries change over time.

### The structural point

Both claims together: LOCUS keys law text to names at county grain; juricode keys jurisdictions to GEOIDs at point grain.
The paper's contribution is the join between them, and a measure of what is lost at county grain.
That much is a description of two cited systems, not a finding.

## Measure first (no claim until measured)

### M1. Name-match rate, LOCUS ↔ GEOID-keyed places and counties

- Sample: Solano County CA, King County WA, San Francisco CA (consolidated city-county), Travis County TX.
- Method: normalize state + county/city names; match each LOCUS record to a jurisdictional place or county GEOID; classify each as exact, normalized, ambiguous (several candidates) or unmatched.
- Report: the match rate per county and per `source_jurisdiction_type`, with every ambiguous and unmatched record listed.
- Expected failure modes to test, as the LOCUS authors document them: non-unique municipality names and multi-county cities.
- Output: a published crosswalk (LOCUS record key → GEOID → OCD-ID), dated.

### M2. Controlling code vs. county-harmonized code

- For a sample of addresses in each county, compare:
  - the code juricode would attribute (the incorporated place's code inside a city; the county code in unincorporated areas);
  - the code the county-harmonized layer serves for that county.
- Report: the share of sampled addresses where the two differ, by county.
- Sampling: addresses drawn with the same method in each county (for example, a random sample of address points), stratified incorporated vs. unincorporated.
  Method to be fixed and written down before any run.
- Do not assume which code Solano's harmonized layer picked; read it from the data.

### M3. Layers with no code in the corpus

- Per sampled address, count the juricode layers that can hold local law (place, county) and those that can hold rules but are out of LOCUS's scope (school districts, special districts).
- Report it as coverage, not as a gap to blame anyone for.

### M4 (stretch). The Northeast town/county inversion

The LOCUS authors flag it as unresolved.
Whether juricode's structure speaks to it is a question for a later pass, not this paper's claim.

## Proposed paper structure

1. Abstract
2. Introduction: law is geographic, ordinance text is not keyed to geography
3. Background
   - 3.1 Local ordinance codes and their publication (vendor platforms; *Georgia v. Public.Resource.Org*, 590 U.S. ___ (2020), to cite from the opinion)
   - 3.2 LOCUS (cited, above)
   - 3.3 Juricode (cited, above)
   - 3.4 Related work: OCD division ids, Census TIGER, polycentric governance (Ostrom, Tiebout, Warren 1961), all to be verified from primary sources
4. Method: the name match (M1), the address sample and the attribution rule (M2), coverage (M3)
5. Results: match rates; controlling vs. harmonized disagreement; coverage
6. Discussion: where county grain is enough and where it isn't; what an address-level ordinance index would need
7. Limits: name matching has an error rate; OCR and model classification; snapshot dates; geocoding and boundary error; special districts
8. Data and code availability: the crosswalk and sample, under terms compatible with CC-BY-NC-4.0
9. Acknowledgements and licence statement

## Constraints

- **Licence.** LOCUS is CC-BY-NC-4.0.
  A non-commercial Civic Studio research paper that cites, attributes and quotes it is fine.
  Republishing LOCUS text inside a paid product (jurisdictional's commercial surfaces included) is not.
  The published crosswalk should carry LOCUS record keys and our GEOIDs, not ordinance text.
- **Provenance.** LOCUS text is OCR plus model classification: a claim with provenance, not law.
  The paper never presents a LOCUS record as legal advice or as controlling for a parcel.
  Juricode attribution says which jurisdiction's code applies at a point, not which rule controls.
- **Restricted documents.** The extra ~7,000 documents need a signed release; out of scope unless Ryan signs one.
- **Snapshot dates.** Every LOCUS and juricode figure carries the date it was read.

## Outreach (Ryan sends; the session does not)

- To the LOCUS authors: offer the address-to-jurisdiction layer (and the M1 crosswalk) as a substrate for their overlap and conflict benchmarks.
- Ask about licence terms for any use beyond research, and whether they'd like the crosswalk contributed back.
- Timing: after M1 runs, so the note can carry a real match table.
- @ryan: approve and send.

## Open questions for Ryan

1. Is Jurisdictional Research the right home on the website, beside Juricode?
2. Sample counties: keep the four, or add one Northeast county for M4?
3. Who runs M1/M2: a jurisdictional session (it has the GEOID data and `Jurisdictional.Juricode.at_point/3`), or here?

## Next steps

1. Re-verify the LOCUS figures and quotes against the paper.
2. Run M1 on the four counties; write the crosswalk.
3. Fix the M2 sampling method in writing, then run it.
4. Draft sections 3–5 from the results.
