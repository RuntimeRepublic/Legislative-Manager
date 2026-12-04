# Kansas Property Tax Elimination Act

**Artifact ID:** KS-STAT-BILL-001  
**Version:** 0.1.0 (2026-12-04)  
**Jurisdiction:** Kansas  
**Owner:** Legislative Manager (MGR-LEG)  
**Project:** PRJ-001 — Kansas Property Tax Elimination ([SPEC-002](../SPEC-002-Kansas-Property-Tax-Elimination.md) §6, §7)  
**Lifecycle:** Proposed | Discussion text for Human Engineer review. Not approved.  
**Drafting authorization:** Human Engineer instruction, 2026-12-04. CWC-CE number to be assigned by the Human Engineer.  
**Governing standard:** [KLS-001](../../../kansas-standards/KLS-001-Kansas-Bill-Engineering-Standard.md); amendments to existing sections to follow [KLS-003](../../../kansas-standards/KLS-003-Kansas-Statutory-Revision-Engineering-Standard.md)  
**Companion amendment:** [Kansas Property Tax Freedom Amendment](Kansas-Property-Tax-Freedom-Amendment.md) (KS-CONST-CAP-001)

## Plain-English summary

This bill phases property taxes down to zero by statute, starting with the statewide 20-mill school levy. Each local levy is frozen at its 2027 dollar amount, then cut in equal steps each year until it reaches zero. Levies that pay off bonds already issued keep going until those bonds are paid. No new property-tax-backed debt is allowed. Every taxing body must publish its schedule. Replacement revenue is left to a separate act.

## Existing law relied on

- [K.S.A. 79-101](https://www.ksrevisor.gov/statutes/chapters/ch79/079_001_0001.html): all real and personal property is subject to taxation unless expressly exempt.
- [K.S.A. 72-5142](https://www.ksrevisor.gov/statutes/chapters/ch72/072_051_0042.html): statewide school levy of 20 mills, set for school years 2025-2026 and 2026-2027 only, so it needs new legislation to continue after 2026-2027.
- [Kan. Const. art. 11, § 1](https://www.ksrevisor.gov/kanconst/093_011_0001.html): uniform basis of valuation and rate of taxation. A uniform reduction to zero is the design intent; legal confirmation is pending.

## Proposed bill text

**AN ACT** concerning property taxation; providing for the phased elimination of ad valorem property taxes; protecting obligations outstanding on the effective date; prohibiting new obligations secured by property taxes; requiring public schedules.

**Be it enacted by the Legislature of the State of Kansas:**

**New Section 1. Short title; purpose.** This act shall be known as the Kansas Property Tax Elimination Act. Its purpose is to end taxes on the ownership of real and tangible personal property in Kansas by a fixed date, while honoring obligations lawfully incurred before that date.

**New Sec. 2. Definitions.** As used in this act:

(a) "Taxing subdivision" means the state and every county, city, school district, township, special district and other political or taxing subdivision authorized by law to levy an ad valorem tax on property.

(b) "Base levy amount" means the total dollars a taxing subdivision levied in ad valorem property taxes for the 2027 tax year, excluding any levy described in section 5.

(c) "Elimination year" means tax year [2032].

(d) "Protected obligation" means a bond or other obligation that was lawfully issued before the effective date of this act and is secured by a pledge of ad valorem property taxes.

**New Sec. 3. Statewide school levy.** No statewide levy for school district finance shall be imposed for any school year beginning after June 30, [2027] unless enacted at a rate not greater than the rate set by this section. The rate shall be reduced from 20 mills by equal steps each school year, reaching zero mills no later than the school year that begins in the elimination year. [Conforming amendment to K.S.A. 72-5142 to be drafted under KLS-003.]

**New Sec. 4. Local levy freeze and phase-down.** (a) For tax year 2028, no taxing subdivision shall levy more ad valorem property tax dollars than its base levy amount.

(b) For each tax year after 2028, the dollar limit for each taxing subdivision shall be reduced by an equal amount, so that the limit is zero for the elimination year and every year after.

(c) A taxing subdivision may levy less than its limit in any year. A reduction below the limit does not raise the limit for any later year.

(d) No election, resolution, charter ordinance or other local action shall authorize a levy above the limit set by this section.

**New Sec. 5. Protected obligations.** (a) Nothing in this act impairs a protected obligation. A taxing subdivision shall continue to levy the amount needed to pay principal and interest on each protected obligation when due, separately from the limits in sections 3 and 4, until the obligation is paid or refunded.

(b) A refunding obligation shall not extend the final maturity or increase the total remaining debt service of the obligation it refunds.

(c) On and after the effective date of this act, no taxing subdivision shall issue any obligation secured by or payable from ad valorem property taxes.

**New Sec. 6. Public schedule.** Each taxing subdivision shall publish on its official website, and file with the county clerk and the director of property valuation [office and filing locus TO BE VERIFIED], by [date] each year: (1) its base levy amount; (2) its limit for each year through the elimination year; (3) each protected obligation, the levy it requires, and its final payoff date; and (4) the amount actually levied. The director shall publish a statewide summary each year.

**New Sec. 7. Replacement revenue.** Replacement of revenue for any taxing subdivision shall be provided only by separate act of the legislature. Nothing in this act authorizes any new tax.

**New Sec. 8. Tax foreclosure after elimination.** No real property shall be sold for delinquent ad valorem taxes levied for any tax year after the elimination year, except taxes levied under section 5. [Conforming amendments to the delinquent tax and tax sale statutes to be drafted under KLS-003 after the statutory map.]

**New Sec. 9. Severability.** If any provision of this act or its application is held invalid, the invalidity shall not affect other provisions or applications that can be given effect without the invalid provision or application.

**New Sec. 10. Effective date.** This act shall take effect and be in force from and after its publication in the statute book.

## Engineering review record

| Sections | Requirement | Verification pending |
|---|---|---|
| 2, 4 | Complete list of taxing subdivisions and levy funds | Build KS-STAT-MAP-001: levy authority statutes by subdivision type (K.S.A. chapters 12, 19, 72, 79, 80 and special districts) |
| 3 | Statewide levy wind-down | Confirm the 2027 session's renewal bill number, if any, and the school finance formula sections that count the 20-mill levy as local effort |
| 4 | Uniformity under art. 11 § 1 | Legal review: does a dollar cap that differs by subdivision raise a uniformity problem? The rate within each district stays uniform |
| 4(d) | Interaction with tax lid and home rule | Map the existing property tax lid statute and art. 12 § 5 home rule; citation TO BE VERIFIED |
| 5 | Contracts Clause and AGCL 00E | Inventory protected obligations statewide; confirm treatment of lease-purchase and revenue bonds with property-tax backstops |
| 6 | AGCL 00G public ledger | Confirm filing office (Division of Property Valuation) and existing budget publication statutes |
| 8 | AGCL 00C property rights | Map delinquent tax and tax sale statutes for conforming amendments |

**Human Engineer decisions needed:** elimination year; equal-dollar steps versus another schedule; whether the bill stands alone or takes effect only if the companion amendment is ratified.

**AGCL check (reference only).** Enumerates and limits power: yes, it caps and then ends a taxing power and bars property-backed debt. Protects life, liberty and property: yes, it ends ownership taxes and future tax foreclosure, while honoring existing contracts.

**Fiscal note inputs.** Base levy amounts by subdivision; protected obligation schedules; school finance local-effort figures; Division of Property Valuation administration costs during wind-down. No dollar estimates are asserted here.
