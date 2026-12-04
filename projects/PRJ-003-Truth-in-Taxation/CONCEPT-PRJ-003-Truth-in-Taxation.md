# CONCEPT-PRJ-003 — Truth in Taxation Act (Vote to Receipt)

**Project ID:** PRJ-003 (proposed — Human Engineer to confirm)  
**Classification:** Concept record — brainstorm. **Not operative legal text.**  
**Owner:** Legislative Manager (MGR-LEG)  
**Lifecycle:** Proposed | Pre-SPEC. A SPEC and a CWC-CE are needed before drafting.  
**Version:** 0.1.0 (2026-12-04)  
**Source:** Human Engineer brainstorm in chat, 2026-12-04  
**Jurisdiction:** Federal (Congress), with a Kansas companion bill that adopts the same receipt standard for Kansas taxes

---

## 1. The idea in one line

Make every tax visible twice: at the vote, when Congress or the Legislature changes a tax, and at the register, where every receipt from vendor to vendor to final customer shows the taxes built into the price.

## 2. Prior federal bill (reference only)

H.R. 3364, Truth in Taxation Act of 2021 (117th Congress), introduced May 20, 2021 by Rep. Van Taylor (R-TX) with Rep. Lou Correa (D-CA). It would have required any bill changing federal taxes or fees to say so in its title or heading, enforced by a point of order. It was referred to the Judiciary and Rules Committees and died at the end of the 117th Congress.
Source: [govinfo, BILLS-117hr3364ih](https://www.govinfo.gov/app/details/BILLS-117hr3364ih)

No reintroduction found in the 118th or 119th Congress — `[TO BE VERIFIED]` on congress.gov.

## 3. Decisions recorded (Human Engineer, 2026-12-04)

| # | Decision | Effect |
|---|---|---|
| D1 | Combine the H.R. 3364 vote label and the receipt idea into one bill | Two main titles: Truth at the Vote and Truth at the Register |
| D2 | **Any commerce** — every sale, business to business and to the final customer, in stores, online and services | No size exemption |
| D3 | **Add a public API and an MCP server** | Official tax data and receipts readable by software and by AI assistants |
| D4 | **No penalty, ever** | The bill creates no fines, lawsuits or audits against any business |
| D5 | **Best efforts** | A business shows the taxes it knows, plus good-faith estimates; an honest estimate is never held against it |
| D6 | Embedded income and payroll taxes: **the public API's industry estimate by default; a business may use its own** | Every receipt can show a full tax stack, with estimates labeled as estimates |
| D7 | Home: **Legislative-Manager**, with a Kansas companion bill | This repo has been Kansas-only; the federal model text living here needs Human Engineer confirmation |

## 4. Concept structure (non-operative)

**Title I — Truth at the vote**
- Every bill, resolution or amendment that raises or lowers a tax or fee says so in its title.
- It also shows the change per household, from the official scorekeeper (Joint Committee on Taxation or Congressional Budget Office; Kansas: Division of the Budget fiscal note — `[TO BE VERIFIED]`).
- Missing label: any member may raise a point of order. This is a procedural objection, not a penalty on anyone.
- The label is posted with the bill text before the vote (ties to PRJ-002, the One-Hour Rule).

**Title II — Truth at the register**
- Tier 1, exact taxes: per-unit taxes (fuel excise, tobacco, alcohol, tariffs) pass down each invoice in the chain and total on the final receipt.
- Tier 2, estimated taxes: income, payroll and property taxes paid along the chain, shown from the public API's industry estimate or the business's own estimate, labeled "estimate."
- Final receipt block: "Taxes in this price," with lines for sales tax, exact taxes and estimated taxes.
- Best efforts only (D5). No penalty (D4).

**Title III — Public API and MCP server**
- Free, keyless public API: tax rates, per-unit taxes, industry estimates and the published estimate methods.
- Machine-readable receipt standard, issued alongside the paper or email receipt.
- MCP server over the same data, so a buyer's AI assistant can read and explain a receipt.
- Open source and public domain, so no vendor controls it.

**Title IV — States opt in**
- The federal government cannot order states to put state taxes on receipts (anti-commandeering doctrine — case citations `[TO BE VERIFIED]`).
- Any state may adopt the same receipt standard and API for its own taxes. The Kansas companion bill does that for Kansas.

**Title V — Adoption without penalties**
- "Full Tax Shown" badge for participating businesses.
- Free point-of-sale software modules and API access.
- Start date: two years after enactment (`[Human Engineer decision]`).

## 5. Open questions

1. Constitutional hook for Title II with no mandate or penalty (Commerce Clause or spending power) — `[TO BE VERIFIED]`.
2. Who publishes the Tier 2 industry estimates and how the method is reviewed (Treasury, BLS, CBO or an independent board).
3. Does Title I bind Congress by statute alone? Each house sets its own rules (U.S. Const. art. I, § 5), the same issue as PRJ-002 under Kan. Const. art. 2, § 8.
4. Kansas companion: statutory home for the receipt standard (sales tax act, K.S.A. chapter 79, article 36 — `[TO BE VERIFIED]`).
5. Repository home for the API and MCP code (code does not belong in this repo).

## 6. AGCL check (reference only)

- Enumerates and limits power: yes. Every tax change is labeled before the vote, and every tax is shown to the buyer.
- Protects life, liberty and property: yes. Each buyer can see what government takes from each purchase, and the bill adds no penalties on commerce.
- Related controls: 00G Transparency (core), 00J Version Control (vote label posted with text), 00D Exit (voluntary participation). Control text is owned by AGCL-Control-Documents.

## 7. Next steps (Human Engineer decides)

1. Confirm PRJ-003 and the federal-plus-Kansas home in this repo.
2. Write SPEC-004 for PRJ-003 (objectives, impacts, artifacts, gates).
3. Issue a CWC-CE to authorize drafting v0.1 bill text.
