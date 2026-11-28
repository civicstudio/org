::: {.center}
**Draft for review, not for distribution.**
The .gov registry figures in Section 5 are held until CISA's .gov team has seen them.
One item marked [verify] still needs a primary source.
:::

# Introduction

Most proposals to improve government begin with a cut.
Fewer staff, fewer offices, fewer programs, a smaller budget line.
The proposals are often sincere, and the pressure behind them is real.
They also tend to stall, and when they succeed they often take capabilities with them that nobody meant to lose.

This paper starts from a different premise, borrowed from software engineering.
*Refactoring* means changing the structure of a system while preserving what it does.
An earlier draft of this paper (v0.1) framed government as both a platform and a cybernetic system: a codebase of laws and rules, a runtime of people and machines, and interfaces where the public meets it.
It treated each service as a function from inputs to outputs, proposed outcome-oriented acceptance tests, and set aside the workforce and economic questions for a companion treatment.

This version takes those questions on, because they turn out to be central.
Employment is one of government's capabilities.
A refactoring that ignores it is not a refactoring.

The argument runs in five steps.

1. **Follow the inputs and outputs** of government as a whole, not only of each service (Section 2).
2. **Read the whole fabric.** Seen across all of government, breadth and duplication are also a stabilizer, and "waste" is partly a matter of where one stands (Section 3).
3. **See what government runs on.** Extend accounting to digital assets, and trace responsibility past the org chart into duties, tasks and processes that can be checked for coherence (Sections 4 and 5).
4. **Take jobs seriously.** Headcount will fall and coordination will rise; public employment behaves as an attractor, and money paid for work differs in quality from money paid without it (Sections 6 to 8).
5. **Point the whole at reach.** Make service saturation, reaching everyone eligible, the performance target, and use the fact that eligibility is now cheap to compute for each resident (Sections 9 and 10).

The paper describes and proposes.
Where it argues a thesis, it says so.
Where serious scholarship exists on more than one side, it presents both.

# Inputs and outputs

The v0.1 draft treated a service as a function:
inputs (requests, evidence, funds, capacity) pass through a process (adjudication, coordination, fulfillment) and produce outputs (determinations, disbursements, appointments, artifacts), which are judged by outcomes (timeliness, equity, accuracy, satisfaction, cost).

The same frame applies to an organization, and at that level it shows things the service view hides.

| | Service level | Organization level |
|---|---|---|
| Inputs | requests, evidence, funds, capacity | revenue (taxes, fees, transfers), labor, assets (physical and digital), legal authority, information |
| Process | adjudication, coordination, fulfillment | positions, duties, tasks, processes |
| Outputs | determinations, disbursements, appointments, artifacts | services, records, infrastructure, payments to people (wages and transfers), jobs |
| Outcomes | timeliness, equity, accuracy, satisfaction, cost | resident outcomes, a local economy, continuity |

: Inputs and outputs at two levels.

Three features of the organization-level view matter for the rest of the paper.

**Outputs become other systems' inputs.**
A benefit determination is a household's input.
A published dataset is a researcher's input.
A wage is a local business's revenue.
Government is not a closed box; it is a node in an economy, and its outputs keep working after they leave.

**Some outputs are not services.**
Payroll is usually counted as a cost of producing services.
It is also an output in its own right: money that reaches households, in every county, through work.
Section 7 returns to this.

**Some inputs persist.**
Buildings, vehicles, records, domains and datasets are inputs that outlast any one transaction.
They have to be kept.
Section 4 is about how.

# The fabric: breadth, duplication and stability

The United States had 90,837 local governments in 2022, and 91,438 by 2025: counties, municipalities, townships, school districts and, the largest group, special districts, in addition to fifty states and the federal government (U.S. Census Bureau 2026).
Any one address sits inside a stack of them.
For a point in central Vacaville, California, Jurisdictional's juricode lookup returned eleven layers on November 10, 2026: the nation, the state, a Board of Equalization district, a congressional district, a state senate district, an assembly district, Solano County, a supervisorial district, the City of Vacaville, a city council district, and Vacaville Unified School District.
Special districts are not yet in that stack, and would add more.

Many functions are provided in parallel across those layers.
A city and a county may both run parks, both plan land use, both employ IT staff, both maintain websites.
Several agencies may serve the same household for related needs.
Special districts overlap one another.

## Two readings of the same fabric

Seen one agency at a time, duplication looks like waste.
Two IT departments, two procurement offices, two websites that describe the same service differently.
The consolidation literature makes this case seriously: fragmentation raises costs, confuses residents, and can entrench inequality between neighboring jurisdictions (Rusk 1993; Lowery and Lyons 1989).

Seen across the whole, the same fabric does something else.
It spreads employment, purchasing and physical presence into every county.
It keeps services running when one part fails.
It gives residents and businesses more than one door.
The polycentric governance tradition, from Ostrom, Tiebout and Warren's 1961 study of metropolitan government onward, reads overlapping jurisdictions as a system of choice, competition and resilience rather than a chaos to be consolidated (Ostrom, Tiebout and Warren 1961; Tiebout 1956).

In systems terms, some duplication is redundancy, and redundancy is how systems stay up.

## Waste is partly perception

The duplicated function in one budget review is, from another position, somebody's salary.
It is a local supplier's contract.
In rural America, government is a larger share of all jobs than in cities: 16% against 13% (USDA ERS).

None of this makes every duplication good.
It means the cost of a duplicated function and its stabilizing effect have to be counted together, by someone looking across the whole.
That is rarely anyone's job.

This paper treats the question descriptively.
How much of each function is provided in parallel at each address, by whom and at what cost, is measurable with address-level jurisdiction data, and is a natural study for Jurisdictional Research.
The argument here needs only the observation that the fabric stabilizes as well as costs, and that a reform that sees only the cost will misjudge what it removes.

# Keeping the books on what government runs on

Governments already know how to keep track of what they own.
A city's fire engine is on a capital asset register.
It has a tag, a custodian, a useful life, a maintenance schedule and a disposal procedure, and the register is reconciled every year.

The city's website domain usually has none of these.

## A domain is an asset

On October 20, 2026, Civic Studio checked every domain in the CISA .gov registry, 16,909 in all, for what a visitor actually sees, and matched city website domains against the Census of Governments.

- 112 cities' former non-.gov website domains have lapsed and been re-registered by others; they now serve gambling, lending or adult content.
  47 of those cities had already moved to .gov.
- 496 .gov domains serve registrar parking pages with pay-per-click ads under a government's name.
  For 470 of the organizations involved, it is their only reachable .gov.
- 1,779 of the 14,661 resolving .gov domains (12%) fail HTTPS certificate verification.

The moved cities are the good news.
A lapsed .gov cannot be bought by a stranger, and no .gov in our data served spam.
What .gov cannot fix is the gap underneath.
In most governments, nothing in the system of record says: *this domain exists, this position is responsible for it, it renews on this date, and here is what happens when the responsible person leaves.*

That sentence is an asset register entry.
Governments write thousands of them for vehicles, buildings and equipment, and rarely one for a domain.

## What accounting already does well

Accounting is usually described as measuring value.
Its deeper contribution is coherence: a set of practices that make it hard for anything to go missing without someone noticing.

| Practice | What it does for a physical asset |
|---|---|
| Inventory | Every asset is listed, with an identifier. |
| Custody | Every asset has a custodian, usually a position rather than a person. |
| Lifecycle | Acquisition, useful life, maintenance and disposal are scheduled and recorded. |
| Reconciliation | The register is checked against reality. |
| Double entry | Every change is recorded against two accounts, so discrepancies surface on their own. |
| Audit | An independent party checks that the controls work. |
| Disposal | Nothing leaves the register without a recorded decision. |

: Accounting practices that do not depend on an asset being physical.

None of these practices depend on the asset being physical.
They depend on the asset being listed.

Public-sector standards already reach partway into digital.
GASB Statement No. 51 brings intangible assets, including internally generated software, onto the balance sheet, and GASB Statement No. 96 does the same for subscription-based IT arrangements (GASB 2007; GASB 2020).
Both treat digital assets as costs to capitalize and amortize.
The failures above are not about cost.
A domain costs about twenty dollars a year; the harm when it lapses is out of all proportion to its book value.
The gap is custody and continuity, which are exactly what accounting is best at.

## A digital asset register

We propose that governments keep a digital asset register with the same columns as the capital asset register, and a few of its own.

**What goes on it:** domains and DNS zones; websites and the pages rules require them to publish (for federal agencies, the required links in OMB M-23-22); records series with their retention schedules; open datasets; service accounts (registrar, DNS, hosting, email, social media, payment processors); software subscriptions and licenses; certificates and the keys behind them; and public forms with the services they belong to.

**What each entry records:** an identifier; the custodian *position*; renewal, expiry or review dates; the process that maintains it; where its credentials are held (a reference to the place, never the credentials); and its disposal rule.

**How it is reconciled:** often automatically, because digital assets can be checked from outside.
A domain resolves to the government's own site or it does not.
A certificate validates or it does not.
A dataset downloads or it does not.
Our probe of 16,909 domains took about thirty minutes.
A government can reconcile its digital register more often than its fleet, and more cheaply.

# Responsibilities, beyond the org chart

Ask who is responsible for renewing the city's domain, and the org chart will not say.
The org chart shows reporting lines: who answers to whom.
It does not show who does what.

The work lives in layers most organizations keep, but keep apart:

1. **Positions**, the seat as distinct from the person in it. Open data standards already make this separation: Popolo models organizations, posts and memberships, and Open Civic Data builds on it (Popolo Project).
2. **Job descriptions**, the duties attached to a position. O\*NET publishes standard task statements for occupations, a shared vocabulary for duties (O\*NET).
3. **Tasks**, the units of work those duties break into: renew the registrar account, review the retention schedule, publish the agenda.
4. **Process models**, which sequence tasks into workflows, assign each task to a role, and show the data each task reads and writes. BPMN 2.0 is the common notation (OMG 2014; ISO/IEC 19510:2013 standardizes version 2.0.1).

Add the asset register and the chain closes: organization, position, duty, task, process, asset, and back to the asset's custodian position.
Human resources keeps the job descriptions, finance keeps the asset register, IT keeps the accounts, and a process team may keep the models.
Nobody keeps the links.

Kept together, the links can be checked the way a ledger is checked.

| Check | It fails when |
|---|---|
| Every asset has a custodian position. | A domain belongs to "IT", or to a person who left. |
| Every custodian position is filled, or its custody is reassigned. | A vacancy silently takes custody with it. |
| Every asset is touched by at least one maintenance task. | Nothing in any process renews it. |
| Every duty appears as a task in some process. | The duty exists on paper only. |
| Every process task is performed by a role that maps to a position. | Work is done by "someone". |
| Every task a position performs is in its job description. | Work is done that no one was hired for. |

: Coherence checks across positions, duties, tasks, processes and assets.

These checks are the organization's trial balance.
The companion paper on reflexive domain modeling develops them in depth, as typed correspondences that propagate change (Wold 2026b).
For this paper one consequence matters most: as headcount falls, each position carries more, and a vacancy takes more with it.
The checks are how a smaller organization stays coherent.

# Fewer hands, more coordination

Our thesis is that government will shrink in headcount and grow in coordination.

Headcount falls for ordinary reasons.
Routine processing is automated.
Functions are shared across jurisdictions.
Work is contracted out.
Residents enter their own information, once.

Coordination rises for the same reasons.
Every task moved out of the building creates an interface to manage: a contract, a data exchange, a service level, an audit.
A shared service needs governance among its members.
A rules engine needs someone who understands the policy it encodes.

Coordination is work, and it is skilled work.
Its roles have names: service owner, vendor and contract manager, data steward, process owner, records custodian.
They rarely appear in modernization plans as positions to fund.

The risk is hollowing out.
An organization that coordinates without the capacity to understand the underlying work cannot check what it buys.
The refactoring rule applies: keep the capability, change the structure.
In practice that means staffing the coordination layer before contracting out, not after.

# Jobs as a function of government

Public employment is usually treated as an input, a cost of producing services.
It is also an output.
Federal, state and local governments together employ 23.3 million people, about 14.6% of all nonfarm payroll jobs; 15.2 million of them work for local governments (BLS 2026).
Government is a larger share of employment in rural areas than in cities (USDA ERS).
Public payrolls tend to continue through downturns, alongside the automatic stabilizers built into taxes and transfers (CBO 2026); how strongly payrolls themselves stabilize local economies is a question this draft has not yet sourced [verify].

## A systemic attractor

Many forces pull toward keeping public positions.
Budgets are built on last year's positions.
Civil service rules and collective bargaining protect them.
Local economies depend on the payroll.
Elected officials answer to all of these.

Together these forces behave like an attractor: a state the system returns to after it is pushed away.
This is not a flaw to be engineered out.
It is the system performing one of its functions.

## The collision

Modernization is often sold on headcount savings.
When the pitch is fewer jobs, it runs directly into the attractor, and the effort stalls, is diluted, or is reversed after the next election.
We suspect that a meaningful share of stalled modernization is this collision rather than a failure of technology [thesis; cases wanted].

The refactoring answer is to preserve the employment capability while changing what the jobs do: from re-keying and processing toward coordination, verification, field presence, care and the maintenance of assets.
Headcount can still fall, through attrition and redeployment rather than layoffs.
The v0.1 draft listed workforce transition (upskilling, redeployment, knowledge capture) as a caveat.
Here it becomes the plan.
Section 9 says what the redeployed work should aim at.

This paper does not argue for a particular size of government.
Serious positions exist on both sides of that question.
It describes a dynamic that any reform, large or small, has to work with.

# Welfare or work: the quality of money

Government pays people in two main ways: for work, through wages and contracts, and without a work exchange, through transfers such as social insurance, assistance and refundable tax credits.

In the ledger, a dollar is a dollar.
In its effects, it may not be.
A dollar paid as a wage also buys an output (a service delivered, an asset maintained), leaves something behind (a skill, a record of work, a working relationship), and carries a social meaning for the person who receives it.
The sociologist Viviana Zelizer has argued that people do not treat money as fungible: they earmark it by its source and purpose, and money from different sources is spent and valued differently (Zelizer 1994).

Our working hypothesis is that public money has a *quality* as well as a quantity.
Quality covers what was exchanged for the money, what it leaves behind, and how it is held by the person who receives it.

This connects the paper's threads.
Public jobs convert spending into both an output and an income, which is part of why the attractor in Section 7 is strong.
Coordination work (Section 6) can carry the same quality, for example by paying residents and local organizations for work that reaches their neighbors.
And tracking outputs per dollar (Section 2) makes the difference visible rather than rhetorical.

Both sides of the policy debate have versions of this idea: work requirements attached to assistance on one side, job guarantees and public works on the other (CBO 2022; Tcherneva 2020).
CBO's review found work requirements raised employment substantially in TANF, less in SNAP, and little in Medicaid.
This paper describes the distinction and takes no position among those programs.

# Directing toward performance: saturate, don't ration

If the fabric stabilizes, jobs are a function, and cuts tend to stall, the useful question becomes: toward what should the whole be directed?

## What is measured now

Public agencies usually report program authority, budgets, caseloads and processing volume.
Those measures describe activity.
They do not show whether a service has reached the people who qualify for it.
They can also reward rationing.
A program that stays within budget because it is hard to find, slow to resolve, or burdensome to complete can look well run.
Researchers have documented how much of this burden is administrative rather than legislated (Herd and Moynihan 2018).
Take-up of major benefits remains short of full: about 78% of eligible taxpayers claimed the EITC in tax year 2021 (IRS and Census 2024), and 88% of eligible people took part in SNAP in fiscal 2022, the highest rate on record (USDA FNS 2025).
Each gap is millions of eligible people.

## The target instead: service saturation

The companion paper *Public Service Saturation* defines the measure.
A brief search found no prior established use of "service saturation" as a defined term in public administration or public health, so the term is defined here on first use.
For a given service, with $E$ the eligible population, $S$ those served and $O$ those clearly offered the service who affirmatively declined it:

$$\text{Saturation} = \frac{S + O}{E}$$

An informed opt-out counts as resolved; passive non-participation does not.
The remainder is split into the *unresolved*, eligible but neither served nor opted out, and the *unknown*, whose eligibility cannot yet be determined.
The aim is not universal uptake.
It is that nobody eligible is missed, overlooked, or unable to get through.

The saturation paper is deliberately descriptive.
This paper adds the proposal: make saturation the organization's performance target.

## Aligning incentives to reach

- **Report saturation alongside spending**, so that reach is as visible as cost.
- **Reward reductions in the unresolved and unknown counts**, not only throughput.
- **Fund outreach and resolution as work**, not as overhead.
- **Compare strategies by cost per additional resolved resident**, as the saturation paper proposes, so that return on investment becomes a delivery question rather than a rhetorical one.

## Redirecting the attractor

Here the threads meet.
The pull toward keeping positions (Section 7) becomes useful when positions move toward saturation work: finding the unresolved, resolving the unknowns, and helping the people who cannot get through on their own.
The jobs are kept.
What they produce changes.
Money paid for that work carries the quality described in Section 8: it buys reach.

This is also where human potential is unlocked.
Staff freed from re-keying and rationing can do the judgment work only people do well.
Residents freed from entering the same facts again and again can spend that time elsewhere.

## Being honest about budgets

For entitlements, higher saturation means more spending, by design; the law already says the eligible should receive the benefit.
For capped programs, saturation does not create money.
It makes unmet need visible rather than hidden, which is information for elected officials, not a mandate.
Some rationing is a deliberate policy choice.
The aim is to remove unnecessary rationing: the kind caused by friction rather than by decision.

# Each resident's own government

Saturation has always been hard to pursue because the denominator is hard to know: who, exactly, is eligible for what?
Two developments make that question newly tractable.

## Eligibility is literal logic

Most eligibility conditions are simple predicates on a few attributes: age, residence, income relative to a threshold, household size, disability status, veteran status.
Written as a function, eligibility is:

$$\text{eligibility}(\text{person}, \text{service}) \in \{\text{eligible}, \text{ineligible}, \text{unknown}\}$$

That logic is now a commodity.
Open-source rules engines such as OpenFisca and PolicyEngine encode tax and benefit rules as code; PolicyEngine US covers federal and state income taxes and major federal and state benefits (OpenFisca; PolicyEngine), and Civic Studio's own eligibility-rules engine evaluates a published ruleset against a map of attributes as a pure function (with rulesets so far for CalFresh, Medicaid, Section 8 and SNAP).
Evaluating a ruleset costs almost nothing.
The hard parts are no longer the logic.
They are trustworthy attributes, and knowing who is eligible but not yet served.

## Each resident has their own stack

Juricode resolves an address to the complete, ordered set of jurisdictions that govern it.
Each government in that stack offers services, and each service has rules.
A resident in central Vacaville has eleven layers of government before special districts; a resident across a county line has a different eleven.

## Each resident has their own attributes

The facts eligibility depends on are the resident's own.
A resident can enter them once and offer them to forms the way a browser autofills an address, held as a companion to their sign-in rather than scattered across agencies.
Civic Studio's "Your attributes" prototype demonstrates the pattern in the browser, without sending data anywhere.

## Put together

The resident's stack of governments, the services each offers, the rules of each service, and the resident's own attributes together yield a personal list: every service, across every level of government, that this person is likely eligible for, with what each one still needs to know.
That list is what saturation needs from the resident's side.
It turns the denominator from an estimate into something a person can see and act on.

Limits remain.
Some eligibility is genuinely fact-specific and stays casework.
Consent and privacy rules decide what may be computed, by whom, and with what data; a higher saturation rate obtained the wrong way is not an improvement.
And the attribute names themselves should follow one shared vocabulary across agencies before any system fixes a schema.

# Testing it

The v0.1 draft proposed outcome-oriented acceptance tests: given a resident's context, when a service is invoked, then the outcome should meet a stated target.
Those remain.
This version adds tests at the level of the organization.

- **Reach:** saturation is reported for each service, with unresolved and unknown counts.
- **Books:** every digital asset is on the register, and the register reconciles.
- **Responsibility:** the coherence checks in Section 5 pass.
- **Coordination:** every interface (contract, data exchange, shared service) has an owner position.
- **Workforce:** every headcount plan names where each duty of an eliminated position goes.

# Implementation patterns

The v0.1 patterns still apply: map each capability to an outcome; encapsulate volatile rules behind stable interfaces; introduce new paths alongside old ones and retire the old gradually (the strangler pattern); emit events at key transitions; keep decision points observable and reversible.

This version adds five:

- **Register before you refactor.** Inventory assets and duties first.
- **Move a duty; don't delete a position.** Reassign, then retire.
- **Staff coordination before contracting.** The capacity to check what is bought comes first.
- **Measure saturation before changing delivery,** so the change can be judged by reach.
- **Start with one small process.** Domain renewal is a good first model: it is small, it has a clear failure, and it touches a registrar, DNS, a website, a credential store and a budget line.

# People

People are the purpose of these systems.
We use software analogies, but we do not equate people with components.
Automated decisions should be explainable and contestable; administrative burden should be minimized; disparate impacts should be monitored and corrected.

Models of an organization should be built with the people in it, not over them.
Stafford Beer's cybernetic work on viable systems imagined workers, managers and policymakers held in one feedback loop without centralizing control (Beer 1972; Medina 2011).
A shared, checkable model of who does what, with what, and for whom is one practical form of that loop.
It also credits work that staff already do and that no document records today.

# Conclusion

Government can shrink in headcount and grow in coordination.
That is safest when reform reads the whole fabric rather than one budget line, keeps the books on the digital assets government now runs on, traces responsibility past the org chart into work that can be checked, and treats public jobs as a function to redirect rather than a cost to remove.

The direction to redirect them is reach.
Service saturation gives each service a target that rewards finding everyone eligible instead of rationing by friction.
Cheap eligibility logic, each resident's own stack of governments, and each resident's own attributes make that target practical for the first time.

Refactoring preserves what government does while changing how it is built.
The capability most worth preserving is the one this paper ends on: making sure the people a service is for are actually reached.

# Next steps

- Source the remaining [verify] item, on public payrolls as a stabilizer.
- Measure, with Jurisdictional Research, how much of each function is provided in parallel at sample addresses (Section 3).
- Pilot a digital asset register and a domain-renewal process model with one small city (Sections 4, 5 and 11).
- Report saturation for one service in one jurisdiction, with unresolved and unknown counts (Section 9).
- Find documented cases of modernization stalling against the employment attractor (Section 7).

# References {-}

- Beer, S. (1972). *Brain of the Firm*. London: Allen Lane.
- Bureau of Labor Statistics (2026). *The Employment Situation: October 2026*, Table B-1. <https://www.bls.gov/news.release/empsit.t17.htm>
- Civic Studio (2026). *.gov registry probe*, October 20, 2026. Internal dataset and method notes; not yet published.
- Congressional Budget Office (2022). *Work Requirements and Work Supports for Recipients of Means-Tested Benefits*. Publication 57702. <https://www.cbo.gov/publication/57702>
- Congressional Budget Office (2026). *Effects of Automatic Stabilizers on the Federal Budget: 2026 to 2036*. <https://www.cbo.gov/publication/62568>
- Governmental Accounting Standards Board (2007). Statement No. 51, *Accounting and Financial Reporting for Intangible Assets*.
- Governmental Accounting Standards Board (2020). Statement No. 96, *Subscription-Based Information Technology Arrangements*.
- Herd, P., and Moynihan, D. P. (2018). *Administrative Burden: Policymaking by Other Means*. New York: Russell Sage Foundation.
- IRS and U.S. Census Bureau (2024). *EITC Participation Results and IRS-Census Match Methodology, Tax Year 2021*. CES-WP-24-75.
- ISO/IEC 19510:2013. *Information technology: Object Management Group Business Process Model and Notation* (BPMN 2.0.1).
- Jurisdictional. *Juricode API*, <https://jurisdictional.org/api/v1/juricode>, accessed November 10, 2026.
- Lowery, D., and Lyons, W. E. (1989). "The Impact of Jurisdictional Boundaries: An Individual-Level Test of the Tiebout Model." *Journal of Politics* 51(1): 73--97.
- Medina, E. (2011). *Cybernetic Revolutionaries: Technology and Politics in Allende's Chile*. Cambridge, MA: MIT Press.
- O\*NET Resource Center. *Task Statements*, O\*NET Database. <https://www.onetcenter.org/database.html>
- Object Management Group (2014). *Business Process Model and Notation (BPMN) Version 2.0.2*. formal/13-12-09.
- Office of Management and Budget (2023). M-23-22, *Delivering a Digital-First Public Experience*. September 22, 2023.
- OpenFisca. <https://openfisca.org/> ; PolicyEngine US. <https://github.com/PolicyEngine/policyengine-us>
- Ostrom, V., Tiebout, C. M., and Warren, R. (1961). "The Organization of Government in Metropolitan Areas: A Theoretical Inquiry." *American Political Science Review* 55(4): 831--842.
- Popolo Project. <https://www.popoloproject.com/>
- Rusk, D. (1993). *Cities Without Suburbs*. Washington, DC: Woodrow Wilson Center Press.
- Tcherneva, P. R. (2020). *The Case for a Job Guarantee*. Cambridge: Polity.
- Tiebout, C. M. (1956). "A Pure Theory of Local Expenditures." *Journal of Political Economy* 64(5): 416--424.
- U.S. Census Bureau (2026). Silva, M., and Wintemute, C. *Government Organization Summary Report: 2022 & 2025*. <https://www.census.gov/library/publications/2026/econ/govtorg2225.html>
- USDA Economic Research Service. *Charts of Note: rural and urban employment by industry*. <https://www.ers.usda.gov/data-products/charts-of-note/76808>
- USDA Food and Nutrition Service (2025). *Trends in SNAP Participation Rates: FY2020 and FY2022*.
- Wold, R. (2026a). *Juricode: A Spatial Index of Governance*, v0.3.0 draft. <https://civic-studio.s3.us-west-1.amazonaws.com/assets/docs/juricode-v0.3.0.pdf>
- Wold, R. (2026b). *Reflexive Domain Modeling: An Organizational Digital Twin for Coherence Validation*, v0.1.0. <https://civic-studio.s3.us-west-1.amazonaws.com/assets/docs/reflexive-domain-modeling-v0.1.0.pdf>
- Wold, R. (2026c). *Public Service Saturation*, v0.3.0 draft.
- Wold, R. (2026d). *Refactoring Government*, v0.1 draft.
- Zelizer, V. A. (1994). *The Social Meaning of Money*. New York: Basic Books.
