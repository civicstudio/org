# Keeping the Books on What Government Runs On

**Accounting for digital assets, and the work that keeps them, beyond the org chart.**

> **Draft 0.1, in progress, open to feedback.**
> Citations marked *[verify]* were written from memory and must be checked against the primary source before publication.
> The .gov figures come from Civic Studio's 2026-10-20 registry probe; the parked-domain detail stays unpublished until CISA's .gov team has seen it.

*Ryan Wold · Civic Studio · Draft started 2026-11-10 · Chapter draft for Refactoring Government v0.2 (see [`OUTLINE.md`](OUTLINE.md) §3–4)*

---

## Abstract

Governments already know how to keep track of what they own.
A city's fire engine is on a capital asset register: it has a tag, a custodian, a useful life, a maintenance schedule and a disposal procedure, and it is reconciled every year.
The city's website domain usually has none of these.
We found 112 US cities whose former website domains have lapsed and now serve spam, and 496 .gov domains serving parking pages with ads under a government's name.
None of this shows up in the books, because the books don't ask.

This paper makes two connected arguments.
First, the practices of accounting (inventory, custody, lifecycle, reconciliation and audit) extend naturally to digital assets: domains, websites, records, datasets, accounts and software.
Second, keeping those assets requires work, and that work is invisible on the org chart.
The chain that makes it visible runs from organization, to position, to job description, to task, to the process model that sequences those tasks, to the assets each task touches.
These are not separate documents.
They are views of one structure, and like a set of books, that structure can be checked for balance.

## 1. A domain is an asset

Start with something concrete.
A small city registers `cityname.com` in 2003.
The person who registered it leaves in 2011.
The renewal email goes to an inbox nobody reads.
In 2019 the domain lapses, and within weeks someone else buys it, because a domain with years of inbound links from state agencies, news sites and school pages is worth money.
Today it serves gambling ads to residents who search for their city hall.

On 2026-10-20 we checked every domain in the CISA .gov registry (16,909 domains) and every city website domain we could match to the Census of Governments.
- 112 cities' former non-.gov website domains have lapsed and now serve gambling, lending or adult spam.
  47 of those cities had already moved to .gov.
- 496 .gov domains serve registrar parking pages with pay-per-click ads using the government's name.
  For 470 of the organizations involved, it is their only reachable .gov.
- 1,779 of 14,661 resolving .gov domains (12%) fail HTTPS certificate verification.

The moved cities point to the good news: .gov works.
A .gov can't be bought by a stranger when it lapses, and in our data no .gov serves spam.
What .gov cannot fix is the underlying gap.
Nothing in most governments' systems of record says *this domain exists, this position is responsible for it, it renews on this date, and here is what happens when the responsible person leaves.*

That sentence is an asset register entry.
Governments write thousands of them for vehicles, buildings and equipment.
They rarely write one for a domain.

## 2. What accounting already does well

Accounting is usually described as measuring value.
Its deeper contribution is coherence: a set of practices that make it hard for anything to go missing without someone noticing.

| Practice | What it does for a physical asset |
|---|---|
| **Inventory** | Every asset is listed, with an identifier. |
| **Custody** | Every asset has a named custodian, usually a position, not a person. |
| **Lifecycle** | Acquisition, useful life, maintenance and disposal are scheduled and recorded. |
| **Reconciliation** | The register is periodically checked against reality: is the asset where the books say it is? |
| **Double entry** | Every change is recorded twice, against two accounts, so the books must balance and a discrepancy surfaces on its own. |
| **Audit** | An independent party checks that the controls work. |
| **Disposal** | Nothing leaves the register without a recorded decision. |

None of these practices depend on the asset being physical.
They depend on the asset being *listed*.

Public-sector accounting standards already reach partway into digital.
GASB Statement No. 51 brings intangible assets, including internally generated software, onto the balance sheet *[verify]*.
GASB Statement No. 96 does the same for subscription-based IT arrangements *[verify]*.
But both treat digital assets as things with a cost to capitalize and amortize.
The risks we found aren't about cost.
A domain costs about $20 a year; the harm when it lapses is out of all proportion to its book value.
The gap is custody and continuity, and those are exactly the practices accounting is best at.

## 3. Extending the register to digital assets

We propose that governments keep a **digital asset register**, with the same columns as the capital asset register and a few of its own.

**What goes on it.**
- Domains and DNS zones
- Websites and the pages a law requires them to publish (for federal agencies, the OMB M-23-22 required links *[verify]*)
- Records series, with their retention schedule (most states publish these *[verify]*)
- Open datasets and the portals that publish them
- Service accounts: registrar, DNS, hosting, email, social media handles, payment processors
- Software subscriptions and licences
- Certificates and the keys behind them
- Public forms and the services they belong to

**What each entry records.**
- An identifier (the domain, the dataset's URL, the account id)
- The custodian *position*, not a person
- Renewal, expiry or review dates
- The process that maintains it (see §4)
- Where its credentials are held, as a reference to the place they are kept, never the credentials themselves
- Its disposal rule: what happens to it if the service ends

**How it is reconciled.**
Some reconciliation can be automatic, because digital assets can be checked from outside.
A domain either resolves to the government's own site or it doesn't.
A certificate either validates or it doesn't.
A dataset either downloads or it doesn't.
The probe we ran on 16,909 domains took about 30 minutes.
A government can reconcile its digital register more often than its fleet, and more cheaply.

## 4. Beyond the org chart

Ask who is responsible for renewing the city's domain, and the org chart won't tell you.
The org chart (the organogram) shows reporting lines.
It says who answers to whom.
It does not say who does what.

The work lives in four further layers that most organizations keep, but keep apart:

1. **Positions.**
   The seat, distinct from the person in it.
   Open data standards already separate the two: Popolo models organizations, posts and memberships, and Open Civic Data builds on it *[verify]*.
2. **Job descriptions.**
   The duties attached to a position.
   O*NET publishes standard task statements for occupations, a shared vocabulary for duties *[verify]*.
3. **Tasks.**
   The units of work those duties break into: "renew the registrar account", "review the retention schedule", "publish the council agenda".
4. **Process models.**
   BPMN 2.0 sequences tasks into workflows, assigns each task to a lane (a role), and shows the data objects each task reads and writes *[verify version and clause]*.

Add the digital asset register, and the chain closes:

> organization → position → job description → task → process → asset → back to the register's custodian position

Each link is a correspondence someone already half-maintains.
HR keeps job descriptions.
A process improvement team may keep BPMN models.
Finance keeps the asset register.
IT keeps the account list.
Nobody keeps the links between them.

## 5. The coherence between them

Treated as one structure, these layers can be checked the way a ledger is checked.
Double entry works because every entry has a counterpart.
The organizational version has counterparts too:

| Check | It fails when |
|---|---|
| Every asset has a custodian position. | A domain belongs to "IT" or to a person who left. |
| Every custodian position is filled, or its custody is reassigned. | A vacancy silently takes custody with it. |
| Every asset is touched by at least one maintenance task. | Nothing in any process renews it. |
| Every duty in a job description appears as a task in some process. | The duty exists on paper only. |
| Every process task is performed by a lane that maps to a position. | Work is done by "someone". |
| Every task that touches an asset is in the job description of the position that performs it. | Work is done that no one was hired for. |

These checks are the organization's trial balance.
When they pass, the structure is coherent.
When one fails, the failure points to a specific asset, position or task, before a resident finds it by searching for city hall.

The checks also make change safer, which is the argument of our earlier paper on reflexive domain modeling.
When a position is eliminated, the structure lists the assets whose custody must move and the tasks that need a new performer.
When an employee leaves, offboarding becomes a reconciliation rather than a memory exercise.
When a new service launches, its domain, forms and datasets enter the register with a custodian on day one.

There is a human point here as well.
A model like this is only useful if the people in it can see themselves in it and correct it.
Stafford Beer's cybernetic work on viable systems imagined workers, managers and policymakers kept in one feedback loop without centralizing control *[verify]*.
A shared, checkable model of who does what, and with what, is one practical form of that loop.
It credits the work staff already do, much of which no document records today.

## 6. What it takes

None of this requires new software to begin.
1. **Inventory.**
   List the domains, accounts, datasets and records series.
   Much of it can be discovered from outside: the .gov registry, DNS, certificate transparency logs, the government's own website.
2. **Assign custody.**
   One position per asset.
3. **Model one process.**
   Start with domain renewal.
   It is small, it has a clear failure, and it touches the registrar, DNS, the website, a credential store and a budget line.
4. **Link it.**
   Connect the renewal task to the job description of the position that performs it.
5. **Reconcile.**
   Check the register against reality quarterly, automatically where possible.

Each step uses vocabularies that already exist: GASB categories for the register, Popolo posts for positions, O*NET task statements for duties, BPMN for processes, records retention schedules for records.
The contribution is the links, not new standards.

## 7. Objections, answered

**"Small governments don't have the staff."**
That is the reason to start.
In a five-person city hall, one departure can take most of the organization's digital custody with it.
The register for a small city fits on one page.

**"This is a valuation exercise we can't afford."**
It isn't.
The register records custody and lifecycle, not fair value.
Capitalization rules can stay as they are.

**"Process models go stale."**
Models kept apart go stale.
Linked models fail checks when they drift, which is how a ledger stays current.

**"This exposes staff."**
The register names positions, not people, and records where credentials are kept, never the credentials.

## 8. Open questions

- Should the register live inside existing financial systems (as a non-capitalized asset class), or alongside them?
- Which reconciliation checks can be published as open data, and which stay internal?
- Who audits it: internal audit, the external auditor, or a peer process?
- How does a register entry cite the law that requires the asset (for example, a required web page or a records series)?

## Evidence and sources

- Civic Studio, .gov registry probe, 2026-10-20: `projects/dotgov-domain-health/data/` (method in `README-probe-2026-10-20.md`; hand-verified cases in `findings-2026-10-20.md`). Detail on parked domains not to be published before CISA's .gov team has seen it.
- Wold, *Reflexive Domain Modeling: An Organizational Digital Twin for Coherence Validation*, v0.1.0, 2026: https://civic-studio.s3.us-west-1.amazonaws.com/assets/docs/reflexive-domain-modeling-v0.1.0.pdf
- Wold, *Refactoring Government* (unpublished draft): `~/workspace/service-design-whitepaper/papers/refactoring-gov/`
- To verify and cite: GASB Statements No. 34, 51 and 96; OMB M-23-22; Popolo and Open Civic Data specifications; O*NET task statements; OMG BPMN 2.0.2; a state records retention schedule (California's, for the local example); Beer, *Brain of the Firm* and the Cybersyn literature.
