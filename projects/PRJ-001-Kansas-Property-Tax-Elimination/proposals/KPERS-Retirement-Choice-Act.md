# Kansas Public Employees Retirement Choice Act

**Version:** 0.1.0 (2026-12-04)  
**Jurisdiction:** Kansas  
**Owner:** Legislative Manager (MGR-LEG)  
**Project relationship:** PRJ-001, candidate for Bill B — Kansas property-tax elimination and Runtime Republic alignment  
**Lifecycle:** Proposed | Discussion text for Human Engineer review  
**Governing standard:** [KLS-001](../../../kansas-standards/KLS-001-Kansas-Bill-Engineering-Standard.md)  
**Authority and dependencies:** K.S.A. chapter 74, article 49; federal qualification of governmental retirement plans; existing public pension contract rights. Section-by-section statutory dependency review is pending.  
**Affected entities:** KPERS Board of Trustees, participating state and local public employers, covered workers, retirees, and beneficiaries.

## Proposed bill text

**AN ACT** concerning public employee retirement; establishing prospective retirement elections under the Kansas public employees retirement system; protecting earned benefits; providing for custody, funding, and public reporting.

**Be it enacted by the Legislature of the State of Kansas:**

**New Section 1. Short title and scope.** This act shall be known as the Kansas Public Employees Retirement Choice Act. The board of trustees of the Kansas public employees retirement system shall administer this act for the KPERS 1, KPERS 2 and KPERS 3 membership groups. The Kansas Police and Firemen's Retirement System and the Kansas Retirement System for Judges are outside the scope of this act.

**New Sec. 2. Election for future service.** (a) After implementation under section 7, an eligible member may elect to allocate future employee and employer normal-cost retirement contributions attributable to service after the election among physical gold, United States Treasury notes, or the funded lifetime pension, in proportions totaling 100%. Normal-cost contributions are amounts payable for benefits attributable to current service and exclude any assessment for previously incurred liabilities or separately financed benefits. The allocation rules shall state the applicable employer and employee rates, the portion credited to each election, and how any partial pension accrual is calculated. The board shall disclose those rules before accepting elections.

(b) A member who makes no election shall remain under the retirement provisions otherwise applicable to such member. A member may change the allocation of future contributions at least annually under uniform procedures. An election shall be affirmative and recorded. Before accepting an election, the board shall furnish a comparison of expected fees, investment and longevity risks, survivor rights, exit terms and effects on pension accrual.

**New Sec. 3. Individual retirement property.** (a) For the gold and Treasury-note options, the board shall arrange separate accounts recording each member's beneficial ownership, holdings, transactions, and designated beneficiary. Such holdings and proceeds shall be applied solely to the member's account and authorized account charges. The board shall provide for lawful transfers and distributions on exit under published terms, within a stated processing deadline and without a plan-imposed exit penalty. Account assets remaining at death shall pass under the account's beneficiary rules and applicable law.

(b) The gold option shall hold physical bullion meeting federal requirements applicable to the account. A qualifying trustee shall retain physical custody, identify the bullion or the member's undivided interest in specifically identified bullion, reconcile holdings to account records, and arrange independent verification and insurance. Account disclosures shall specify custody charges, spreads, valuation methods, and lawful conditions for delivery.

(c) The Treasury option shall hold marketable obligations issued as notes by the United States Treasury. The account shall receive all interest and principal attributable to its holdings, subject to disclosed charges. The board shall disclose maturity, reinvestment, inflation and early-sale risks.

**New Sec. 4. Lifetime pension.** (a) The lifetime pension option shall pay a monthly benefit for the member's life. A member may affirmatively elect single-life payments that terminate at death, or a survivor form with an adjusted benefit and payments to the named eligible survivor as specified in the election.

(b) A member may elect, when eligible to begin retirement benefits, to exchange a specified portion of individual account assets for an additional funded lifetime benefit. Before election, the board shall disclose the assets exchanged, monthly amount, survivor terms, termination conditions, and any exit or settlement rights, including the date on which the exchange becomes irrevocable. Assets retained in an individual account remain subject to section 3.

(c) The system shall maintain dedicated assets for pension benefits accrued under this act, separately accounted for from individual accounts and legacy obligations. The board shall require independent actuarial certification of contribution rates, reserves, and funding sufficiency, including stresses on longevity, investment returns, and changes in enrollment. The pool instrument shall declare its purpose and term, ownership and disposition of residual value, and settlement and wind-down procedures. If funding falls below the certified standard, the board shall suspend new pension elections and annuity purchases and submit a corrective plan. Suspension shall preserve obligations already earned.

**New Sec. 5. Existing benefits and liabilities.** (a) An election under this act shall apply to future service and shall preserve benefits already earned, including applicable survivor rights and service credit. Nothing in this act authorizes compulsory conversion of an accrued benefit or a distribution from the assets backing legacy obligations.

(b) The board shall maintain separate accounting for legacy liabilities, their supporting assets, and required employer payments. An employer's legacy assessment shall remain payable when a member elects an individual account. Implementation shall require a funding schedule identifying each payer class, funding source, annual payments and fixed payoff date. Assets in individual accounts and assets backing new lifetime benefits shall be protected from diversion to legacy liabilities. Legacy assets shall be protected from diversion to new accounts or new pension liabilities.

**New Sec. 6. Audit and public ledger.** The board shall publish at least every four months the aggregate contributions, asset balances, liabilities, administrative costs, missed funding targets, corrective actions and status of each option and the legacy funding schedule. The board shall publish annual independent actuarial and financial audits, including confirmation of bullion custody. Public reporting shall protect member identities and individual account information. Each member shall receive a statement showing that member's holdings, ownership, accrued benefits and applicable fees.

**New Sec. 7. Implementation and effective date.** This act shall take effect from and after its publication in the statute book. The board may conduct preparatory work and propose rules upon the effective date. The board shall submit an implementation plan, actuarial projections, fiscal impacts by employer group, and the proposed legacy funding schedule to the legislature before enrolling members. Elections may begin only after the legislature establishes the contribution and legacy funding schedules by law, funding for implementation is available, and the board certifies applicable federal qualification and operational readiness. If those conditions cease to be met, the board shall suspend new elections pending correction and continue administering existing accounts and earned benefits.

## Engineering review record

| Sections | Requirement | Verification pending |
|---|---|---|
| 1, 2, 5 | Protect the pension contract and apply the election prospectively | Map chapter 74, article 49 by tier. Verify service credit, benefit accrual, employer contribution allocation, and any conforming amendments. Review existing member contract rights before implementation. |
| 2–4 | AGCL 00C and 00D — ownership, consent, inheritance, defined exit and wind-down | Validate custody agreement, election disclosures, settlement deadline, and compatibility of any irrevocable annuity election with 00D. Validate beneficiary and federal distribution rules. |
| 4, 5, 7 | AGCL 00E and 00F — dedicated assets and actuarial stress testing | Model retirement cash flows and legacy amortization under varying election rates, payroll growth, returns, and longevity. Price reserve requirements and identify funding of any actuarial deficiency. |
| 6 | AGCL 00G — public ledger | Verify reporting data, account privacy, independent reconciliation and audit access. |

**Fiscal note inputs.** Obtain tier-level actuarial assets, liabilities, normal costs and employer rates; covered payroll by payer class; take-up assumptions; estimated custody, recordkeeping, insurance and audit costs; and projected benefit cash flows. Calculate the legacy funding schedule with and without the new elections. Identify how any reduction in local property-tax funding would affect employer payment capacity. Dollar estimates, contribution rates, and a payoff date are pending actuarial and legislative review.

**Constitutional Digital Twin relationships.** KPERS administers the elections; employers remit current-service and legacy contributions; trustees hold individual assets; the pension pool pays lifetime and survivor benefits; the legacy fund pays previously earned obligations; actuaries certify funding; the legislature sets payment schedules; and the public ledger reports aggregate performance.

**Authority references**

- [KPERS 3 benefit structure and survivor options](https://www.kspers.gov/members/kpers3)
- [KPERS participating employer contributions and vesting guidance](https://www.kspers.gov/employers/manual/school)
- [Brazelton v. Kansas Public Employees Retirement System, 227 Kan. 443 (1980)](https://law.justia.com/cases/kansas/supreme-court/1980/51-302-1.html)
- [IRS guidance on bullion in individually directed qualified plan accounts](https://www.irs.gov/retirement-plans/investments-in-collectibles-in-individually-directed-qualified-plan-accounts)
- [TreasuryDirect explanation of United States Treasury notes](https://www.treasurydirect.gov/marketable-securities/treasury-notes/)
