# Refactoring Government — v0.2 direction

> **Draft outline, in progress, open to feedback.**
> Not a manuscript.
> Claims marked *[verify]* need a primary source before drafting; theses are marked as Civic Studio's argument, not findings.

*Ryan Wold · Civic Studio · Outline started 2026-11-10*

## Where this comes from

- **v0.1 manuscript:** `~/workspace/service-design-whitepaper/papers/refactoring-gov/README.md` (untracked there, unchanged by this outline).
  It frames government as a platform and a cybernetic system, uses codebase / runtime / interface, treats each service as inputs → process → outputs, and proposes outcome-oriented acceptance tests and refactoring patterns.
  Its scope note defers "workforce and macroeconomic impacts" to a companion topic.
- **v0.2 takes that companion topic on.**
  Refactoring means preserving capability while changing structure, and employment is one of government's capabilities.
- **Chapter draft:** [`KEEPING_THE_BOOKS.md`](KEEPING_THE_BOOKS.md), on accounting for digital assets and going beyond the org chart.
- **How it divides the work with its siblings:**

  | Paper | Its job | This paper's relationship |
  |---|---|---|
  | Public Service Saturation v0.3.0 (`../public_service_saturation_whitepaper/`) | Defines and measures saturation: `(S + O) / E`, served or opted out over eligible. Descriptive by design. | Uses saturation as the performance target, and argues for the incentives that would pursue it (§9). |
  | Juricode v0.3.0 | Resolves an address to its stack of jurisdictions. | Supplies "each resident's own stack" (§10). |
  | Reflexive Domain Modeling v0.1.0 | Technical depth on correspondences and coherence checks. | Pointed to from §5, not repeated. |
  | Jurisdictional Research (`~/workspace/jurisdictional/docs/RESEARCH.md`, "Service arrangements") | Measures who provides which function at each address. | Would supply the evidence for §3. |

When drafting starts, the manuscript moves here beside the other papers, and the service-design-whitepaper copy becomes the build input only.

## Thesis

Government will shrink in headcount and grow in coordination.
Its breadth and duplication are not only waste; they are also a stabilizing fabric, and much of what is called waste is someone's salary.
So the question is not how to cut, but how to direct the whole toward better performance.
The answer this paper proposes: measure and reward reaching every eligible person (service saturation) instead of rationing, and redeploy people toward that work.
That is newly cheap to attempt, because eligibility is mostly simple logic, and each resident's stack of governments and set of attributes can now be computed.

## Outline

### 1. Introduction
- Keep v0.1's framing: platform plus cybernetic system; refactor, don't rewrite.
- New in v0.2: follow the inputs and outputs, including the ones that don't show up on a service map (wages, assets, jobs), and end with a performance target.

### 2. Inputs and outputs
The spine of the paper.

| | Service level (v0.1) | Organization level (new) |
|---|---|---|
| **Inputs** | requests, evidence, funds, capacity | revenue (taxes, fees, transfers), labour, assets (physical and digital), authority (law), information |
| **Process** | adjudication, coordination, fulfillment | positions, duties, tasks, processes |
| **Outputs** | determinations, disbursements, appointments, artifacts | services, records, infrastructure, payments to people (wages and transfers), jobs |
| **Outcomes** | timeliness, equity, accuracy, satisfaction, cost | resident outcomes (saturation among them), a local economy, continuity |

- Outputs become other systems' inputs: a determination is a household's input; a wage is a local business's revenue.

### 3. The fabric: breadth, duplication and stability (new)
- **Breadth.** The US has roughly 90,000 local governments, plus states and federal agencies *[verify: Census of Governments 2022]*.
  A single address sits inside a stack of them; the Juricode example for central Vacaville returns 11 layers (2026-11-10).
- **Duplication.** Many functions are provided in parallel: by city and county, by several agencies, by overlapping special districts.
- **Looking across the whole changes the reading.**
  Seen one agency at a time, duplication looks like waste.
  Seen across the whole, the same fabric spreads employment, purchasing and presence across every county, absorbs shocks, and keeps services running when one part fails.
  In systems terms, some of it is redundancy, and redundancy is how systems stay up.
- **"Waste" is partly perception.**
  One person's duplicated function is another person's salary, a local supplier's contract and a town's largest employer.
  That doesn't make every duplication good; it means the cost and the stabilizing effect have to be counted together.
- **Both literatures.**
  Polycentric governance (Ostrom, Tiebout, Warren 1961) reads overlap as choice and resilience; the consolidation literature reads it as cost and confusion *[verify, cite both]*.
  The paper describes the tradeoff; it doesn't settle it.
- **Section or its own paper?** A section here makes the argument; the measured version (how much of each function is provided in parallel at each address, and by whom) is a Jurisdictional Research study, and could become its own paper once measured.

### 4. Keeping the books on what government runs on
From [`KEEPING_THE_BOOKS.md`](KEEPING_THE_BOOKS.md), condensed.
- Assets are inputs that persist; physical ones are inventoried, held by a custodian and reconciled, while digital ones usually aren't.
- Evidence: Civic Studio's 2026-10-20 .gov probe (112 cities' former domains lapsed to spam; 496 parked .gov domains), held until CISA has seen it.
- Proposal: a digital asset register, reconciled automatically where possible.

### 5. Responsibilities, briefly
Kept short on purpose; the depth belongs in Reflexive Domain Modeling.
- The org chart shows reporting lines, not work; the work runs position → duties → tasks → process → assets.
- One page: the six coherence checks from `KEEPING_THE_BOOKS.md` §5.
- As headcount shrinks, each position carries more, and a vacancy takes more with it.

### 6. Fewer hands, more coordination (thesis)
- Why headcount falls: automation of routine processing, shared services, contracting, residents entering information once.
- Why coordination rises: every task moved out of the building creates an interface to manage (a contract, a data exchange, an SLA, an audit).
- Coordination roles: service owners, vendor managers, data stewards, process owners, records custodians.
- Risk: hollowing out. Keep the capability, change the structure.

### 7. Jobs as a function of government
- Public employment is an output as well as an input; in many small towns government is among the largest employers *[verify: BLS, Census Annual Survey of Public Employment & Payroll]*.
- **A systemic attractor.** Budgets built on last year's positions, civil service rules, bargaining, the local payroll and elected officials all pull toward keeping positions.
  It is a real function of the system, not a flaw to engineer away.
- **The collision.** Modernization sold on headcount savings runs into the attractor and stalls *[thesis; look for cases]*.
- **The refactoring answer.** Change what the jobs do, through attrition and redeployment; §9 says toward what.

### 8. Welfare or work: the quality of money (thesis)
- Government pays people for work (wages, contracts) and without a work exchange (transfers).
- A dollar paid as a wage buys an output, leaves a skill or an asset behind, and carries a different social meaning (Zelizer, *The Social Meaning of Money*, 1994 *[verify]*).
- Working hypothesis: money has a quality as well as a quantity.
- Both sides of the policy debate have versions of this (work requirements, job guarantees, public works) *[verify, cite both]*; the paper describes the distinction and picks no programme.

### 9. Directing toward performance: saturate, don't ration (new)
- **What gets measured now.** Agencies report budgets, caseloads and processing volume (Saturation v0.3.0 §Abstract).
  Those measures can reward rationing: a program that stays within budget by being hard to find, or slow to resolve, looks well run.
- **The target instead.** Service saturation: for each service, the share of the eligible population resolved, served or offered and recorded as opted out, with nobody missed, overlooked or unable to get through.
  Defined and measured in the Saturation paper; here it becomes the organization's performance target.
- **Align incentives to it.**
  - Report saturation alongside spending, so reach is as visible as cost.
  - Reward reducing the unresolved and unknown counts, not only throughput.
  - Fund outreach and resolution as work, not overhead.
- **Redirect the attractor.** §7's pull toward keeping positions becomes useful when the positions move toward saturation work: finding the unresolved, resolving the unknowns, helping people who can't get through on their own.
  The jobs are kept; what they produce changes.
- **Unlock human potential.** Staff freed from re-keying and rationing can do the judgment work only people do well; residents freed from re-entering the same facts can spend that time elsewhere.
- **Be honest about budgets.**
  For entitlements, higher saturation means more spending by design.
  For capped programs, saturation makes unmet need visible rather than hidden, which is information for elected officials, not a mandate.
  Some rationing is a deliberate policy choice; the aim is to remove unnecessary rationing, the kind caused by friction rather than by decision.

### 10. Each resident's own government (new)
- **Eligibility is literal logic.**
  Most conditions are simple predicates on a few attributes: age, residence, income band, household size, disability status.
  As a function: `eligibility(person, service) -> eligible | ineligible | unknown` (Saturation §4), or `validate(ruleset, attributes)` in Civic Studio's eligibility-rules engine (4 rulesets so far: CalFresh, Medicaid, Section 8, SNAP).
- **That logic is now commoditized.** Rules engines and published rulesets exist (OpenFisca, PolicyEngine *[verify]*), and evaluating a ruleset costs almost nothing.
  The hard parts are no longer the logic; they are the attributes (trustworthy evidence) and the denominator (knowing who is eligible but unserved).
- **Each resident has their own stack.** Juricode resolves an address to its governments across jurisdictions; each government in the stack offers services with rules.
- **Each resident has their own attributes.** Entered once, held by the resident, offered to forms the way a browser autofills (the "Your attributes" lab, jurisdictional `/labs/your-attributes`; the 2026-11-02 post).
- **Put together:** stack × services × rules × attributes = a personal list of what a person is eligible for, across every level of government, which is what saturation needs from the resident's side.
- Limits: some eligibility is genuinely fact-specific and stays casework; consent and privacy rules decide what can be computed and by whom (Saturation §12).
- Standards: the attribute vocabulary goes through the standards register before any repo fixes a schema ("Resident attribute names", considered).

### 11. Testing it (carried from v0.1)
- Keep the outcome-oriented acceptance tests.
- Add organization-level tests: saturation per service is reported (§9); the books balance (§4); the responsibility checks pass (§5); coordination interfaces have owners (§6); headcount plans name where each duty goes (§7).

### 12. Implementation patterns (carried from v0.1, revised)
- Keep: map capabilities to outcomes, encapsulate, strangle pattern, event telemetry, human in the loop.
- Add: register before you refactor; move a duty, don't delete a position; staff the coordination layer before you contract out; measure saturation before you change delivery.

### 13. People (v0.1's ethics section, promoted)
- Center dignity; make automated decisions explainable and contestable.
- Workers are in the loop, not modelled from above (Beer's viable system work *[verify]*).

### 14. Conclusion and next actions

## Open questions for Ryan

1. "The quality of money": keep that phrase as the section's name, or use a plainer heading?
2. Order: lead with inputs/outputs and the fabric, then build to jobs, money and saturation (as above)?
3. A real case of modernization stalling on the jobs attractor, to anchor §7?
4. "Service saturation": check whether the term is already in use before claiming you coined it (a literature search is listed below).
5. Should the Saturation paper gain a short "why it matters" pointer to this paper, or stay strictly descriptive?

## Sources to find before drafting

- Census of Governments 2022 counts; BLS Current Employment Statistics; Census Annual Survey of Public Employment & Payroll.
- Polycentric governance (Ostrom, Tiebout, Warren 1961) and the consolidation literature.
- Public employment as an automatic stabilizer.
- Zelizer, *The Social Meaning of Money* (1994); work requirements and job guarantee literatures, both sides.
- Take-up and administrative burden: e.g. Herd and Moynihan, *Administrative Burden* (2018) *[verify]*; benefit take-up studies (EITC, SNAP) *[verify]*.
- Prior uses of "service saturation" or "saturation" in public administration and public health coverage.
- OpenFisca, PolicyEngine; Beer, *Brain of the Firm*; GASB 51 and 96; OMB M-23-22; Popolo; O*NET; BPMN 2.0.2.
