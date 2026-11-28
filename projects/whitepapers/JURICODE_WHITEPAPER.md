> **Superseded.** This Markdown copy is version 0.2.0 and is no longer updated. The source is `juricode_whitepaper.tex` (0.3.0).

# Juricode: A Spatial Index of Governance

**A practical framework for resolving any U.S. address to its governing jurisdictions.**

*Ryan Wold · jurisdictional.org · Version 0.2.0 · Draft for publication · March 25, 2026*

---

## Abstract

Juricode started with a user-centered design question: **who is my government?** In practice, any address in the United States is governed by multiple overlapping jurisdictions. Existing systems usually answer only one part of that problem, such as tax jurisdiction, voting district, or Census geography. Juricode is a spatial index that resolves an address to the complete ordered set of jurisdictions that govern that point. The model combines geocoding, authoritative boundary data, and spatial intersection. The result is a reusable lookup layer for resident-facing civic tools, service routing, government data interoperability, and structured AI-assisted assistance.

## 1. Purpose

Government authority is geographic, but most civic systems expose only one layer of that authority at a time. A resident may need to know the city, county, school district, congressional district, and special districts that apply to the same address. Those layers are real, but they are usually stored and surfaced separately.

Juricode is meant to solve that lookup problem directly. It gives a single answer to a simple user question: **who is my government at this address?**

## 2. Working Definition

**Juricode** is the complete ordered set of jurisdictional boundaries that govern a specific geographic point.

A Juricode requires three inputs:

1. an address
2. a geocode for that address
3. a boundary dataset covering the jurisdiction types of interest

The lookup is a spatial containment query:

```text
Juricode(address) = { J in Jurisdictions | contains(J.boundary, geocode(address)) }
```

The result is ordered from broadest to most local, for example:

```text
federal -> state -> congressional district -> county -> county subdivision ->
municipality -> place -> school district -> special district -> neighborhood
```

For a typical U.S. residential address, the result is a stack of several governing entities rather than a single jurisdiction.

## 3. Why a Jurisdiction Index Is Needed

The original design prompt was not technical. It was user-centered: **who is my government?**

Most existing systems answer a narrower question:

| System | What it resolves | What it does not resolve |
|------|------------------|--------------------------|
| Census geocoder | FIPS codes and Census geographies | Full governing stack, agencies, services |
| Google Civic Information API | Elected officials by address | Boundary geometry, agencies, special districts |
| Tax jurisdiction services | Tax districts and rates | Non-tax governance |
| Election systems | Voting districts | Broader executive and service jurisdictions |
| 311 systems | Local service access | County, state, federal, and cross-jurisdiction context |

The problem is not that these systems fail. The problem is that each is scoped to one vertical use case. Juricode is meant to provide the common spatial layer underneath them.

## 4. Data and Resolution Model

### 4.1 Data Sources

Juricode depends on boundary and administrative data from sources such as:

- Census TIGER/Line shapefiles
- CISA `.gov` registry data
- state and local boundary datasets
- curated local additions and corrections with provenance

### 4.2 Jurisdiction Record

At minimum, each jurisdiction record should include:

- a polygon or multipolygon boundary
- a jurisdiction level
- a name
- a stable identifier such as `geoid` where available
- a parent reference where hierarchy is known

### 4.3 Spatial Query

In a PostGIS implementation, the core lookup is straightforward:

```sql
SELECT *
FROM jurisdictions
WHERE ST_Contains(
  shape,
  ST_SetSRID(ST_MakePoint(:lng, :lat), 4326)
)
ORDER BY level;
```

The operational pipeline is:

1. geocode the address
2. intersect the point with jurisdiction boundaries
3. order the results by level
4. serialize the results for downstream use

This turns fragmented boundary datasets into a single reusable answer.

## 5. Visualization

Juricode is easier to understand when rendered as a stack rather than a flat list. Each boundary occupies a distinct layer of governance, so the model lends itself to vertical display.

In the current visualization:

1. the queried point is marked by a vertical reference line
2. each jurisdiction boundary is drawn at a separate depth
3. the layers are labeled by name and level
4. the stack can be viewed from an oblique angle to show hierarchy clearly

![Layered Juricode view](figures/juricode_layered_view_1.png)

*Figure 1. Fully layered Juricode view for a single address.*

The purpose of the visualization is explanatory. It helps a resident or staff user see that multiple governments apply to the same location at the same time.

![Alternate layered Juricode view](figures/juricode_layered_view_2.png)

*Figure 2. Alternate view of the same layered governance stack.*

## 6. API and Output Shape

Juricode can be exposed through a simple lookup endpoint:

```text
GET /api/v1/juricode?address=300+Hemlock+St+Vacaville+CA
```

A typical response includes the resolved point and an ordered list of jurisdictions:

```json
{
  "geocode": { "lat": 38.3566, "lng": -121.9877 },
  "jurisdictions": [
    {
      "name": "United States",
      "level": "federal",
      "geoid": null,
      "geojson": { "type": "FeatureCollection", "features": [] }
    },
    {
      "name": "California",
      "level": "state",
      "geoid": "06",
      "geojson": { "type": "FeatureCollection", "features": [] }
    },
    {
      "name": "Solano County",
      "level": "county",
      "geoid": "06095",
      "geojson": { "type": "FeatureCollection", "features": [] }
    }
  ]
}
```

The important point is not the transport format. The important point is that the lookup returns the full governing stack in a predictable order.

## 7. Practical Uses

### 7.1 Resident Lookup

Juricode can support a direct answer to the question `who is my government?` A resident enters an address and receives the governing jurisdictions tied to that location.

### 7.2 Service Discovery and Routing

Many public questions are jurisdiction questions in disguise. A request about a permit, benefit, license, or complaint often depends on which government has authority at that location. Juricode can provide the routing layer for those services.

### 7.3 Data Interoperability

Government data is often keyed inconsistently across agencies. Juricode provides a common spatial answer that can be derived from an address or coordinate rather than relying on one preselected administrative code.

### 7.4 AI-Assisted Civic Tools

An AI system can use Juricode as a structured lookup before answering downstream questions about representation, service availability, or local process. The value is not novelty. The value is that the jurisdiction context becomes inspectable and machine-readable.

## 8. Limits

Juricode is useful, but it is not magic.

- If the boundary data is incomplete or wrong, the result will be incomplete or wrong.
- If an address geocodes inaccurately, the jurisdiction stack may also be wrong.
- Some special districts and local authorities are difficult to source consistently.
- Jurisdiction boundaries change over time through annexation, redistricting, and other legal events.

Those are implementation limits, not reasons to avoid the model. They define the quality controls the system needs.

## 9. Conclusion

Juricode is a practical answer to a practical civic question. It treats the full jurisdictional stack for an address as a first-class lookup object. With authoritative boundaries, geocoding, and spatial intersection, it becomes possible to return a complete governing context for any point.

That makes Juricode useful as resident-facing civic infrastructure, as a routing layer for public services, and as a common spatial key across fragmented government systems.

## Appendix A. Related Work

- **Census TIGER/Line and the Census geocoder** provide core geographic reference data and address-to-geography lookup, but not a complete governing stack.
- **Google Civic Information API** resolves addresses to elected officials, but does not expose the broader jurisdiction layer needed for agencies, services, and special districts.
- **DemocracyMap**, associated with Philip Ashlock and Ryan Wold, addressed a similar user need by helping people identify civic entities tied to an address. Juricode narrows that broader civic-information problem to a reusable spatial index.
- **Tax jurisdiction platforms** resolve addresses to tax districts and rates, but are limited to tax compliance use cases.
- **OpenStates** provides strong state legislative coverage, but not the full multi-level jurisdiction stack.
- **Popolo** standardizes government entities and relationships, but not point-to-boundary resolution.
- **Your Own Democracy**, associated with Gong Szeto's Buckminster Fuller Institute work, focused on political engagement and participation. Juricode addresses an earlier problem in the chain: identifying which institutions govern a person in the first place.
