# LOCUS: Local Ordinance Corpus — Positioning & Integration Assessment

Assessment of *Freeing the Law with LOCUS: A Local Ordinance Corpus for the United States* (Peskoff, Barrow, Vu, Davenport — UC Berkeley, arXiv:2606.19334v1, Jun 2026) and what it means for Jurisdictional.

Dataset: `LocalLaws/LOCUS-v1` on HuggingFace.
Paper: https://arxiv.org/abs/2606.19334.
Dataset card verified 2026-07-01.

## TL;DR

LOCUS is the **legal-text layer** Jurisdictional does not have; Jurisdictional is the **address→governance resolution layer** LOCUS explicitly says it lacks.
They are complementary, not competitive, and LOCUS's own stated limitation — "does not determine which rule controls for a particular person, parcel, business" — is precisely Jurisdictional's genesis moat (see [[positioning_resolver]]).

**Two hard constraints found on the dataset card (both load-bearing):**
1. **License is CC-BY-NC-4.0 (NonCommercial).** Jurisdictional has commercial dimensions (resolver-as-product, bitcoin payouts, tax data as product, `/shop`). Re-serving LOCUS text inside a commercial surface would violate NC. This gates *how* we can use it — likely research/non-commercial context or an explicit license conversation with the authors, not silent import into the product.
2. **The join is by NAME, not GEOID/FIPS.** LOCUS keys on `state` + `city` + `county` *names* (no FIPS), so linking to our GEOID-keyed jurisdictions is a **fuzzy name+state match**, not a clean key join. `source_jurisdiction_type` does flag city-vs-county.

Recommendation: treat LOCUS as a **collaboration + research** opportunity first (where NC is fine and the resolver substrate is our contribution), and scope any product integration only after the license question is resolved.

## What LOCUS is

A machine-readable corpus of U.S. **local ordinance codes** — the law layer governing zoning, housing, licensing, nuisance, public health, noise, animal control.
Previously public (per *Georgia v. Public.Resource.Org*, 2020) but not available as a national research object, because codes are fragmented across vendor platforms (Municode, American Legal, etc.) built for human browsing, not bulk access.

- **Raw corpus:** codes from **9,239 cities and counties** (~80 GB, ~7M PDF pages OCR'd with LightOnOCR-2-1B).
- **County-harmonized access layer:** for each county, the longest available code among {county code, largest-city code}, by page length. Covers **2,309 of 3,144 counties ≈ 94% of US population**.
- **Structured annotations** (2,211,516 chunks) via ModernBERT classifiers trained on GPT-5.4-nano labels:
  - `function`: Rules / Enforcement / Context / Process / Structural (structural dropped from release)
  - `topic`: Buildings / Business / Zoning / Nuisance / Other
  - four continuous scored dimensions (ModernBERT regressors, TrueSkill-derived): **opacity, enforcement discretion, paternalism, problem salience**.
- Additional 7,000 documents available to researchers under signed release (MIMIC-style).

## Why it matters to Jurisdictional

The two projects hold opposite halves of the same problem:

| LOCUS holds | Jurisdictional holds |
|---|---|
| Ordinance **text**, county-harmonized | The **jurisdictions**: TIGER geometry, place/county/state hierarchy, bodies, agencies, positions, people |
| County-level unit (its stated simplification) | Address-level resolution: juricode `ST_Intersects` returns every containing jurisdiction |
| Text without a controlling-authority model | The layered authority stack — the thing LOCUS names as unsolved |

LOCUS states its central open problem repeatedly: a useful system "must not only retrieve text, but identify the relevant jurisdictional layer and reason about overlap, delegation, and conflict among sources of authority," and its harmonization "does not determine which rule controls."
That resolution — standing *above* every jurisdiction to resolve the stack — is exactly the Jurisdictional wedge and moat ([[positioning_resolver]]).
**LOCUS corroborates the resolver thesis from the academic side.**

## The join is by name, not key (correction)

An earlier read assumed LOCUS was GEOID-keyed. **It is not.** The verified dataset card exposes geography as:
- `state` (abbr), `city` (municipality name), `county` (county name), `source_jurisdiction_type` ("cities" vs other) — **no FIPS / GEOID**.

Jurisdictional's `Jurisdiction` is GEOID-keyed (`geoid`, `level`, `state_abbr`, computed `jid = "#{level}:#{geoid}"`).
So linking LOCUS → our jurisdictions is a **fuzzy name+state match**, not a key join — and it hits exactly the failure mode LOCUS itself documents ("filename collisions among non-unique municipality names," multi-county consolidated cities).
This is tractable (we have canonical county/place names + state, and can normalize), but it is real matching work with an error rate, not a `JOIN ON geoid`.

Silver lining: `source_jurisdiction_type` gives us the city-vs-county flag the paper stresses matters ("jurisdiction type is not merely provenance metadata; it is part of the substantive representation of local law"), so we can preserve which layer a record came from.

Full column set (verified): `header`, `content`, `is_substantive`, `function`, `topic`, `source_jurisdiction_type`, `state`, `city`, `county`, and numeric `enforcement_discretion`, `opacity`, `paternalism`, `problem_salience`.

## How it fits our existing architecture (claims, not raw data)

LOCUS ordinance text is OCR'd + LLM-classified — i.e. an *interpretation* of a source PDF, with the authors openly noting LLM-as-judge limits.
This is exactly the shape of [[civic_documents_pattern]]: **extracted content from a government document is a claim with provenance, not authoritative data.**
So LOCUS should enter as claims anchored to the source PDF hash, with `source_type` identifying the extractor (here, "LOCUS-v1"), flowing through the same change_events / claim-graph spine as other contributions.
This also means it composes with corroboration: a future independent extraction agreeing with LOCUS on an ordinance strengthens the claim.

No ordinance/document schema exists yet, so this is net-new capability, not a merge into current tables.

## What integration unlocks

- **Juricode result enrichment:** an address resolves to its county → attach that county's LOCUS code + topic/dimension metadata. The `/map` and juricode stack gain a "what does the law here actually say" layer.
- **Beachhead value (journalists/researchers):** "here is the ordinance text governing this address, with provenance" is directly the citable artifact the chosen beachhead needs.
- **Coverage scoreboard extension:** LOCUS coverage-by-county overlays onto the existing coverage scoreboard — legible gaps become bounties (the flywheel in [[positioning_resolver]]).
- **Dimensional overlays:** opacity/paternalism per county are ready-made map layers (cf. the `/promo` and activity-heatmap infrastructure).

## Collaboration angle

- The authors are UC Berkeley (School of Information) + independent; the dataset is openly released and they explicitly invite the "LLM and law communities" to improve annotations, and want "direct evaluation by lawyers and judges."
- Jurisdictional offers something they lack and want: the **geographic + authority substrate** to move from county-harmonized text toward controlling-authority resolution — their stated "next generation of benchmarks."
- Concrete openings: (a) contribute the address→jurisdiction resolution layer as the substrate for their overlap/conflict benchmarks; (b) co-develop a city-vs-county authority signal (they flag the Northeast town/county inversion as unresolved — our per-jurisdiction structure speaks to it); (c) cite/leverage LOCUS-v1 as the ordinance-text source in Jurisdictional, crediting the corpus.

## Risks / honest caveats

- **License = CC-BY-NC-4.0 (the big one).** NonCommercial. Jurisdictional's commercial surfaces (resolver-as-product, bitcoin payouts, tax data, `/shop`) mean we cannot simply import + re-serve LOCUS text in the product. Options: (a) use it only in clearly non-commercial / research contexts; (b) get written permission / a dual-license from the authors (plausible given they invite community involvement); (c) link to LOCUS rather than redistribute. The dataset card also warns it "should not be treated as legal advice." The extra 7k docs additionally need a signed release.
- **Name-based join, not key join.** No FIPS/GEOID in LOCUS; matching is fuzzy on state+city+county names, with the collision failure modes LOCUS itself documents. Budget for a match step with an error rate, plus manual reconciliation for the priority counties.
- **County-harmonization mismatch:** their unit is "longest code per county," not "the code controlling at this address." Never present a LOCUS record as authoritative for a specific parcel — same limitation they flag. Attach as *reference text for the county/city*, provenance-tagged (see [[civic_documents_pattern]]), not as resolved law.
- **Active thread:** full government coverage, [COVERAGE.md](COVERAGE.md).
  Juricode stack coverage stays in PLAN.md under Full TIGER coverage.
  LOCUS enriches a resolved stack and waits until that brief's active pass is done.
- **Staleness:** LOCUS-v1 is a snapshot; ordinances change. Any attached text needs a captured-at date and a re-fetch story.

## Suggested next steps (not yet committed)

1. **Resolve the license question first** — it gates everything downstream. Decide whether the near-term use is research/non-commercial (NC is fine) or product (needs author permission / dual license / link-only). This is also the natural first contact with the authors.
2. Prototype the **name match**, not a key join: for the priority-coverage counties (Vacaville→Solano, Seattle→King, SF, Austin→Travis…), normalize state+county/city names and confirm LOCUS has a matching record; measure the match/miss rate.
3. Decide storage: reference-link to LOCUS vs. import text as provenance-tagged claims (the latter only if license permits).
4. Draft an outreach note to the authors: lead with the **resolver-substrate collaboration** (our address→authority layer for their next-gen overlap/conflict benchmarks) — this is both the collaboration and the natural venue to resolve licensing.
