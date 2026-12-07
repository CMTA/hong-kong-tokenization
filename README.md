# Hong Kong Asset Tokenisation — Token Framework Specification

> **Status:** Draft specification v0.1 · **Research date:** 2026-11-18 · **Phase:** specification only (no implementation code)
>
> **Not legal advice.** This document is an engineering and research specification. It does not determine that any asset, issuer, intermediary, token or offering is lawful, compliant or SFC/HKMA-authorised. Every legal or regulatory conclusion is marked *subject to counsel* and must be confirmed by Hong Kong counsel and compliance before use.

---

## Table of contents

1. [Purpose, scope, non-goals, assumptions and terminology](#1-purpose-scope-non-goals-assumptions-and-terminology)
2. [Executive summary and recommended architecture](#2-executive-summary-and-recommended-architecture)
3. [Asset and Hong Kong regulatory scenario profiles](#3-asset-and-hong-kong-regulatory-scenario-profiles)
4. [Regulatory reference register](#4-regulatory-reference-register)
5. [Hong Kong product / deployment precedent register](#5-hong-kong-product--deployment-precedent-register)
6. [Normative language (RFC 2119 / RFC 8174)](#6-normative-language-rfc-2119--rfc-8174)
7. [Requirements catalogue](#7-requirements-catalogue)
8. [Four-way comparison matrix](#8-four-way-comparison-matrix-erc-20--cmtat-specification--cmtat-v300--cmtat-v330)
9. [Proposed architecture](#9-proposed-architecture)
10. [Feature profile table](#10-feature-profile-table)
11. [Threat model and risk register](#11-threat-model-and-risk-register)
12. [Test and assurance plan](#12-test-and-assurance-plan)
13. [Deployment and operations checklist](#13-deployment-and-operations-checklist)
14. [Decisions and open questions](#14-decisions-and-open-questions)
15. [Research gaps and confidence](#15-research-gaps-and-confidence)
16. [Sources and bibliography](#16-sources-and-bibliography)
17. [Summary of key architectural decisions](#17-summary-of-key-architectural-decisions)

---

## 1. Purpose, scope, non-goals, assumptions and terminology

### 1.1 Purpose

Define a **high-level but precise specification** for a token smart contract framework used to tokenise assets in Hong Kong. It is intended for EVM-compatible ledgers and evaluated against ERC-20 and the CMTA Token (CMTAT) framework. The specification:

- separates **regulatory source requirements** from **engineering interpretations**;
- defines an **asset-neutral base token** plus **configurable profiles/modules** for asset-specific behaviour;
- gives uniquely identified, testable requirements (`HK-<AREA>-NNN`);
- compares ERC-20, the CMTAT framework specification, CMTAT **v3.0.0** and CMTAT **v3.3.0** feature by feature, pinned to tags.

### 1.2 Scope

| In scope | Out of scope (this phase) |
|---|---|
| Fungible, registered-form token representing a claim on a traditional asset (securities, fund units, physical-asset interests, receivables, revenue rights) | Solidity implementation, deployment scripts |
| EVM smart-contract interface and behaviour; roles; lifecycle; events | Bearer-form tokens on public-permissionless networks (see HK-TRF-001) |
| On-chain/off-chain split (register, eligibility, documents, reconciliation) | Cross-chain bridging (excluded by default, HK-INT-002) |
| Threat model, test plan, operational controls | Non-fungible / unique-asset tokens |
| Settlement *interfaces* and assumptions (cash leg) | Building a DvP engine, stablecoin, or tokenised-deposit system |
| | Confidential-token designs (FHE, ZK, Canton, Aztec); noted in §15 only |
| | Legal opinions, tax, accounting treatment |

### 1.3 Non-goals

- This is **not** a single "Hong Kong compliant token". No such certification exists in the sources reviewed. Compliance is a property of the **product, the offering, the intermediaries and the operating model**, not of bytecode.
- It does **not** assert that any existing Hong Kong product uses a specific standard, except where on-chain or documentary evidence is cited (§5).
- It does **not** make upgradeability, forced transfer or on-chain snapshots mandatory by default.

### 1.4 Assumptions

| ID | Assumption | Consequence if wrong |
|---|---|---|
| ASM-01 | The token represents an interest **in registered form**; the authoritative register of ownership is held by the product provider / registrar / transfer agent off-chain, or the on-chain ledger is designated as register by the legal documents. | Bearer designs need a different custody and AML model (23EC52 ¶10, Appendix B). |
| ASM-02 | The target ledger is an EVM chain: public-permissionless (e.g. Ethereum mainnet or an L2), public-permissioned, or private-permissioned. | Non-EVM ledgers need separate mapping (CMTAT has non-EVM ports; not evaluated). |
| ASM-03 | Holder eligibility (KYC/AML, investor type, jurisdiction) is determined **off-chain** by a regulated party. | On-chain identity designs (e.g. ONCHAINID / ERC-3643 identity registry) require a separate privacy assessment. |
| ASM-04 | Cash settlement happens off-chain or through a separate cash-token system (licensed stablecoin, tokenised deposit, tokenised central-bank money). | An integrated DvP module would enter scope and require its own threat model. |
| ASM-05 | Distribution to investors is carried out by SFC-licensed corporations or registered institutions (26EC22 ¶18). | Direct-to-retail issuance raises licensing questions (subject to counsel). |
| ASM-06 | Research date is 2026-11-18; regulatory and code status may change after that date. | Re-verify §4, §5 and §8 before reliance. |

### 1.5 Terminology

| Term | Meaning in this document |
|---|---|
| **TS** | Tokenised securities: "securities" under SFO Sch. 1 Pt 1 s.1 that use DLT in their lifecycle (23EC52 ¶5). |
| **AUTH** | SFC-authorised investment products (e.g. funds) offered to the public, tokenised (26EC22). |
| **PHYS** | Tokens representing interests in physical assets (e.g. gold). |
| **RCV** | Contractual claims, receivables, revenue or profit-sharing rights. |
| **WHS** | Wholesale / private placement / professional-investor (PI) only offering. |
| **RTL** | Retail (public) offering. |
| **Register** | The legally authoritative record of ownership. |
| **Golden source** | The record that prevails when on-chain and off-chain records conflict. |
| **Eligible address** | An address that the eligibility service has attested to be allowed to hold the token. |
| **Provenance A / B / C / D** | A = explicit regulatory or standard source requirement; B = technical control *inferred* to mitigate a regulatory/operational risk; C = recommended engineering practice; D = open question for counsel/compliance. |
| **v3.0.0 / v3.3.0** | CMTAT Solidity releases at tags `v3.0.0` (commit `69eecc97`, 2025-08-28) and `v3.3.0` (commit `08b4fd02`, 2026-11-04). |
| **CMTAT spec** | *CMTAT Framework: Blockchain agnostic functional specifications*, CMTA, June 2026 edition (chain-agnostic; not code). |
| **VATP** | SFC-licensed virtual asset trading platform. |

---

## 2. Executive summary and recommended architecture

### 2.1 Key findings

1. **Regulatory baseline (verified 2026-11-18).**
   - The SFC circular on intermediaries engaging in tokenised securities-related activities (**23EC52**, 2 Nov 2023) is **current**.
   - The 2023 product-tokenisation circular (**23EC53**) has been **superseded** by **26EC22** (revised 20 Apr 2026).
   - Secondary trading of tokenised SFC-authorised products is governed by circular **26EC23** (20 Apr 2026). That circular sits behind press release 26PR59, and the framework went live on 26 Oct 2026 (26PR174).
2. **What regulators actually require of the token** (provenance A) is short:
   - registered (non-bearer) form for authorised products;
   - a **permissioned token** when public-permissionless networks are used;
   - administrative controls ("transfer restrictions, mint-and-burn mechanism, transaction reversals or redemption procedures");
   - smart-contract integrity with "a high level of confidence", backed by an audit;
   - proper ownership records;
   - a business continuity plan, including chain migration;
   - data privacy;
   - disclosure of settlement finality, transfer limits and audit status.

   Everything else in this specification is interpretation (B) or engineering practice (C).
3. **Hong Kong precedents are real but heterogeneous.**
   - Government digital bonds (2023, 2024, 2025, 2026) and the HSBC Gold Token run on **private** platforms (GS DAP, HSBC Orion). No public contracts are available for them.
   - SFC-authorised tokenised money market funds managed by ChinaAMC, with Standard Chartered/Libeara as tokenisation agent, run on **Ethereum mainnet** as permissioned tokens.
   - On-chain evidence (Sourcify exact match, re-verified for this document) shows their implementation is a **modified CMTAT v2.x-lineage fork** (`CMTAT_PROXY`, solc 0.8.17) with a non-upstream `NAVModule`. No issuer document names CMTAT.
4. **CMTAT covers most base-token controls** that the sources point to:
   - mint/burn;
   - address freeze and partial freeze;
   - forced transfer;
   - pause and irreversible deactivation;
   - an RBAC transfer-restriction hook (RuleEngine) or a built-in allowlist;
   - document references and metadata.

   Gaps relative to this specification:
   - no supply cap;
   - no redemption workflow;
   - a single pause scope that does not stop issuer mint/burn;
   - the default admin **implicitly holds every role**;
   - no built-in timelock or two-step admin transfer.
5. **Audit status is decisive.** Only **v3.0.0** has an independent external audit (Halborn, July 2025, on v3.0.0-rc5 plus fixes). The **v3.3.0** README states that v3.1.0–v3.3.0 "have NOT been formally audited". The RuleEngine, Rules, DocumentEngine and SnapshotEngine repositories are also unaudited at the checked versions.

### 2.2 Recommended first implementation profile (engineering proposal, not regulatory approval)

**Profile HK-P1: "Permissioned registered fund unit / tokenised security on a public EVM chain".**

| Decision | Recommendation | Rationale |
|---|---|---|
| Code base | **CMTAT v3.3.0**, `CMTATStandaloneAllowlist` (allowlist variant), **conditional on an independent audit of the exact commit and configuration** before production. Fallback: CMTAT v3.0.0 allowlist variant (Halborn-audited), with its known limitations accepted. | Whitelisting is the control the regulators actually name (23EC52 ¶31, 25EC57 ¶13, HKMA custody Annex ¶10). The allowlist variant has no external RuleEngine dependency and no cross-chain functions (§8). v3.3.0 fixes partial-freeze and approve-during-pause issues found after v3.0.0 (§8.1). |
| Eligibility | Off-chain eligibility service (KYC, investor class, jurisdiction) writes a **boolean allowlist entry** only. | No personal data on-chain (HK-PRV-001). |
| Upgradeability | **Immutable (Standalone) deployment.** Migration is by documented pause → record date → redeploy → re-issue from the register. | Upgrades are likely "material changes" (26EC22 ¶21). Burn-and-re-issue is a mechanism the SFC itself names (26EC22 fn 3). This keeps the admin attack surface small. |
| Governance | `DEFAULT_ADMIN_ROLE` held by a high-threshold multisig behind a timelock. Operational roles go on separate keys. Pause sits on a fast, lower-threshold emergency key. | Admin implicitly holds all roles in CMTAT (HK-GOV-002). |
| Optional modules | Excluded for P1: snapshots, on-chain distributions, DvP, cross-chain, meta-transactions, ERC-1363, permit. Use the RuleEngine variant (P2) when rules beyond binary eligibility are needed (per-class caps, holder limits, time windows). | Minimise audited surface; add modules only with a documented need. |
| Register | Off-chain register is the **golden source**, with daily and cut-off reconciliation against on-chain state. | 26EC22 ¶10–11; 23EC52 App. A (c)(iii). This matches the ChinaAMC model, where the administrator's register prevails. |

---

## 3. Asset and Hong Kong regulatory scenario profiles

> All regime mappings are **subject to counsel**. The legal classification (security / CIS / virtual asset / non-SFO product / deposit) is an **input** to configuration, not an output of this specification.

### 3.1 Offering-structure scenarios

| Scenario | Potentially relevant regime (subject to counsel) | Transfer controls | Custody | Lifecycle | Disclosure | Settlement | Governance |
|---|---|---|---|---|---|---|---|
| **S-TS** Tokenised securities (bonds, shares, structured notes that are "securities") | SFO / C(WUMP)O prospectus regime; SFC 23EC52 for intermediaries; VATP Guidelines if traded on a VATP; HKMA 20240220 / custody guidance for banks | Permissioned token expected on public networks (23EC52 App. A (b)(iv) note, ¶31). No mandatory PI-only restriction (¶26), but public offers must comply with the prospectus regime (¶27). | Custody per 23EC52 App. B; HKMA custody guidance 20260527 for AIs | Mint/burn, reversal and redemption controls (App. A (b)(iv)) | 23EC52 ¶20(a)–(e) | Disclose on-chain vs off-chain finality (¶20(a)) | Issuer remains responsible despite outsourcing (¶13) |
| **S-AUTH** SFC-authorised investment products / funds (public) | SFO Part IV authorisation; UT Code; 26EC22; 26EC23 if secondary trading; 26EC31 if >10% VA exposure | Permissioned token required on public-permissionless networks (26EC22 ¶13); no bearer form (fn 2). Transfers between primary and VATP markets if secondary trading is approved (26EC23 ¶15(d)). | Product custodian; token custodian (ChinaAMC precedent: SCB(HK)) | Primary dealing at NAV; burn and re-issue to mitigate theft (fn 3) | 26EC22 ¶17; 26EC23 ¶19–20 (iNAV ≈ every 15 s) | Off-chain register may prevail (precedent) | Prior consultation for material changes (¶21); competent staff (¶19) |
| **S-PHYS** Physical-asset-backed tokens (e.g. gold) | Either an SFC-authorised product (HSBC Gold Token: SFC authorised its brochure; ChinaAMC Digital Gold ETF) **or** a non-SFO product distributed by AIs under HKMA 20240220 ("tokenised spot precious metal"). Fractionalised interests "may amount to a CIS". | Permissioned; issuer-only trading is possible (HSBC model) | Vault custody of the underlying; the distributor must "assure themselves of the existence of the asset" (HKMA 20240220 (A)) | Redemption may be cash-only (HSBC Gold Token) | Asset backing, vault, redemption terms | Usually off-chain cash | Asset-existence attestation process |
| **S-RCV** Contractual claims, receivables, revenue/profit rights | Possibly "Digital Securities" that are not traditional securities and may be a CIS (23EC52 ¶6); "likely complex products" (¶33). If a fund: 26EC55 (private-market assets) may be relevant. | Strict eligibility; likely PI-only unless authorised | Depends on the SPV/trust structure | Waterfall and distribution schedules; defaults | Complex-product disclosures | Off-chain | Servicer / trustee roles |
| **S-WHS** Wholesale / private placement (PI only) | Offer exemptions (PI-only, 23EC52 ¶27); intermediaries still under 23EC52 | Allowlist restricted to PI-verified addresses; selling restrictions (¶32) | Institutional custodians, omnibus wallets | Bespoke | Offering memorandum | Possibly DvP against tokenised deposits (EnsembleTX) | Bilateral |
| **S-RTL** Retail distribution (public) | Requires authorisation or a prospectus-compliant offer; distributors licensed (26EC22 ¶18); suitability | Strongest restrictions; distributor nominee model (ChinaAMC precedent: distributors hold on-chain, end investors in distributor books) | Distributor and custodian | Investor protection; complaint handling | KFS, risk disclosures | Disclosed finality | Highest change-control scrutiny |

### 3.2 Asset-type profiles: what differs from the generic base

| Dimension | **P-DEBT** Bonds / notes | **P-FUND** Fund units / MMF | **P-EQ** Shares / equity-like | **P-PHYS** Gold / physical | **P-RCV** Receivables / revenue rights | **P-WHS** Private / wholesale overlay |
|---|---|---|---|---|---|---|
| Supply | Fixed at issuance; cap = issued nominal (HK-ISS-004 SHOULD) | Open-ended; mint/burn on dealing days; no cap | Fixed by issued share capital; changes on corporate actions | Bounded by vaulted quantity; cap = attested inventory | Fixed per tranche | Per deal |
| Decimals | 0 or minimum denomination unit | Fractional units typical (ChinaAMC tokens observed at 18 decimals on-chain) | Usually 0 | Weight unit (HSBC: 0.001 troy oz per token) | Per terms | Per terms |
| Redemption | At maturity / call: burn all and flag redeemed | At NAV via administrator: burn on confirmed redemption | Buy-back / cancellation | Cash or physical per terms; burn on redemption | Amortisation; burn on final payment | Per terms |
| Transfer restrictions | Eligible holders; possibly a minimum denomination | Primary-only vs primary-and-secondary classes; distributor/VATP addresses only | Shareholder register rules; pre-emption (off-chain) | Possibly issuer-only counterparty | PI-only likely | PI-only |
| Snapshots | Record dates for coupons (optional module) | Usually off-chain (register) | Record dates for dividends and votes (optional module) | Rarely | Distribution record dates | Optional |
| Distributions | Coupons (off-chain or separate module) | Distributing classes (off-chain) | Dividends | None (or fees) | Revenue waterfall | Per terms |
| Settlement | DvP vs cash (CMU, tokenised deposits, tokenised CeBM precedents) | Subscription/redemption cash via the administrator; secondary via VATP with pre-funding | Off-chain | Off-chain | Off-chain | DvP possible |
| Legal documents | Terms and conditions, offering circular; debt attributes (CMTAT spec §3.1.1) | Prospectus, KFS (26EC22 ¶17) | Articles, register rules | Product terms, vault/custody attestation | SPV / trust deed | OM |
| Forced transfer | Court orders, key loss | Key loss, court orders, compulsory redemption | Court orders, statutory transfers | Key loss | Enforcement on default (off-chain) | Bilateral |
| Suggested CMTAT variant (v3.3.0) | Debt or DebtEngine variant (only if on-chain debt data or snapshots are needed); otherwise Allowlist | Allowlist (P1) or Standard + RuleEngine (P2) | Snapshot variant if on-chain record dates are needed | Allowlist | Standard + RuleEngine | Allowlist |

---

## 4. Regulatory reference register

Status checked 2026-11-18 via SFC e-Distribution (PDF of each circular read), HKMA BRDR, and info.gov.hk.

**Applicability codes:** TS, AUTH, PHYS, RCV, WHS, RTL (see §1.5).

| # | Title | Issuer · Ref · Date | Status (2026-11-18) | Relevant paragraphs (token design) | Applicability |
|---|---|---|---|---|---|
| R-01 | Circular on intermediaries engaging in tokenised securities-related activities (+ Appendix Parts A, B) | SFC · **23EC52** · 2 Nov 2023 | **Current**. Superseded the 2019 Statement on STOs (¶21) | ¶5–6 definitions; ¶8 ownership and technology risk; ¶9 network types; ¶10 bearer-form risk; ¶13 issuer responsibility; ¶17–18 due diligence; ¶20 disclosure (finality, transfer limits, audit, admin controls/BCP, custody); ¶26–27 no mandatory PI-only restriction / public-offer rules; ¶31 transfer restrictions or whitelisting; ¶33 complex products. App. A (b)(i) audit "with a high level of confidence"; (b)(iv) note on administrative controls; (c)(iii) reconciliation; (d) chain-migration BCP; (e) data privacy; (f) AML transfer controls. App. B custody. | TS, RCV, WHS, RTL |
| R-02 | Circular on tokenisation of SFC-authorised investment products (2023) | SFC · 23EC53 · 2 Nov 2023 | **Superseded** by R-03 ("replaced by an updated version") | Historical only | — |
| R-03 | Circular on tokenisation of SFC-authorised investment products ("Revised on 20 April 2026") | SFC IPD · **26EC22** · 20 Apr 2026 | **Current** (¶6, 7, 21 amended) | ¶10 product provider responsible for the arrangement and ownership records; ¶11 proper records, operational compatibility; fn 2 no bearer form; ¶12 cybersecurity, data privacy, BCP; fn 3 burn and re-issue; ¶13 public-permissionless only with a permissioned token; ¶14–15 smart-contract integrity, third-party audit on request; ¶16 legal opinion on request; ¶17 disclosure (finality, ownership representation, risks); ¶18 licensed distributors; ¶19 competent staff; ¶20–21 prior consultation, including material changes to the tokenisation arrangement | AUTH, RTL |
| R-04 | Circular on secondary trading of tokenised SFC-authorised investment products | SFC (IPD, Intermediaries, SOM) · **26EC23** · 20 Apr 2026 | **Current** | ¶8 on-platform VATP trading; ¶10 pre-funding; ¶12 price-deviation alert vs iNAV, trading bands; ¶15(a) ≥1 market maker with 3 months' notice; ¶15(d) transfer across primary and secondary markets; ¶19 disclosure; ¶20 iNAV "typically updated at least every 15 seconds"; ¶22 suspension notification; ¶26 material changes | AUTH, RTL |
| R-05 | Press releases: framework (26PR59, 20 Apr 2026); first approval of secondary trading (26PR174, 26 Oct 2026) | SFC | Current | 26PR59: 13 tokenised products offered to the public at Mar 2026; use of regulated stablecoins and tokenised deposits. 26PR174: ChinaAMC HKD and USD digital MMFs, 24/7 | AUTH |
| R-06 | Joint circular on intermediaries' virtual asset-related activities (+ Supplemental 25EC50, 30 Sep 2025) | SFC & HKMA · **23EC67** · 22 Dec 2023 | **Current as supplemented** | ¶22, 25, 29: tokenised-securities activities follow existing securities requirements and SFC tokenisation guidance. Relevant mainly if the token is a **virtual asset** (AMLO s.53ZRA). | VA-classified tokens; cross-reference for TS |
| R-07 | Circular on SFC-authorised funds with exposure to virtual assets ("Revised on 27 May 2026") | SFC IPD · **26EC31** · 27 May 2026 | **Current**. Supersedes the 7 Apr 2025 circular | ¶2: requirements do **not** apply to exposure to licensed stablecoins and tokenised deposits; ¶21(c) key management (HK storage, non-deterministic generation, multisig/sharding, backups) | AUTH funds with VA exposure; cash-leg classification |
| R-08 | Circular on expansion of products and services of VATPs | SFC · **25EC57** · 3 Nov 2025 | Current | ¶7 no 12-month track record for tokenised securities; ¶13 custody of tokenised securities requires "administrative controls for transfer restrictions, whitelisting of client wallet addresses" | TS, AUTH via VATPs |
| R-09 | Circular on provision of Relevant Stablecoin service by VATPs and LCs | SFC · **26EC26** · 27 May 2026 | Current | ¶1 two issuer licences granted 10 Apr 2026; ¶8 licensed stablecoin is a non-complex product | Cash leg |
| R-10 | Sale and distribution of tokenised products | HKMA · BRDR 20240220-10-EN · 20 Feb 2024 | Current (per BRDR listing snippet; still cited by 25EC50) | (A) smart-contract audits; administrative controls "restriction on transfer, minting and burning functions, transaction reversals or redemption procedures"; asset-existence assurance; (B) disclosures incl. finality and transfer limits | PHYS, non-SFO RWA tokens via AIs |
| R-11 | Updated Guidance on Provision of Custodial Services for Digital Assets (+ Annex) | HKMA · BRDR 20260527-6-EN / -7-EN · 27 May 2026 | **Current**. Supersedes the 20 Feb 2024 custody circular | Annex ¶9 permissioned tokens with access controls "may enable recovery of lost assets"; ¶10 whitelist controls; ¶11(a) HSM, offline key generation | Bank custody of TS, AUTH, PHYS |
| R-12 | Risk management considerations related to the use of DLT (+ Annex) | HKMA · BRDR 20240416-1/-2-EN · 16 Apr 2024 | Current. "Non-binding, non-exhaustive" | Item 3 smart contracts "fit for purpose", audit before deployment, upgrade backward compatibility and data migration; item 4 finality; item 6 interoperability, preference for widely accepted standards; item 8 key management | Bank issuers, tokenised deposits |
| R-13 | Stablecoins Ordinance (Cap. 656) | LegCo / HKMA · commenced 1 Aug 2025 | In force | Licensed fiat-referenced stablecoins as a regulated cash leg. **Statutory text not verified** (e-Legislation not machine-readable at research time). | Cash leg |
| R-14 | Second Policy Statement on Development of Digital Assets ("LEAP") | FSTB · 26 Jun 2025 | Current policy (not binding) | Regularise tokenised Government bonds; legal review of RWA tokenisation, including "settlement, registration and record requirements" | All (policy direction) |
| R-15 | ASPIRe roadmap | SFC · 25PR20 · 19 Feb 2025 | Current policy (not binding) | ¶24 updating legacy rules for hybrid models (e.g. tokenised securities) | All (policy direction) |
| R-16 | Project Ensemble / EnsembleTX: 24/7 settlement in tokenised central-bank money | HKMA · press release 20261102-5 · 2 Nov 2026 | Live **pilot** | Tokenised-deposit interbank settlement in tokenised CeBM. Use cases include tokenised MMF transactions and secondary trading of tokenised funds. | Settlement (cash leg) |
| R-17 | LCQ1: Policy on the development of digital assets | LegCo / FSTB · 4 Nov 2026 | Status update | 13 tokenised MMFs and one tokenised gold product authorised (end-Sep 2026); AMLO amendment bill for VA dealing and custody "by the end of 2026". *Quotes obtained via a summariser; re-check before formal citation.* | All |
| R-18 | SFO (Cap. 571) Sch. 1 "securities", "collective investment scheme"; AMLO (Cap. 615) s.53ZRA "virtual asset"; PDPO (Cap. 486) | Statute | In force | **Verbatim text not verified**. 23EC52 fn 2 paraphrases the four CIS elements. | Classification gate, privacy |
| R-19 | EIP-20 Token Standard | Ethereum · Final · created 2015-11-19 | Final | OPTIONAL `name`/`symbol`/`decimals`; "Transfers of 0 values MUST be treated as normal transfers"; "Callers MUST NOT assume that `false` is never returned!"; mint SHOULD emit `Transfer` from `0x0` | Interface baseline |
| R-20 | RFC 2119 / RFC 8174 (BCP 14) | IETF | Current | Requirement keywords (§6) | This document |
| R-21 | CMTAT Framework: Blockchain agnostic functional specifications (June 2026) | CMTA · June 2026 (prior: Sep 2025) | Current | §2.1 mint/burn mirror the instrument, optional burn-and-mint; §2.4 audit responsibility on users; §3.1 mandatory functions #1–14; §3.2 optional modules #15–42 | Specification baseline |

**Not found:** no 2026 SFC circular specific to **tokenised bonds** was found in a scan of all SFC circular and press-release titles through 17 Nov 2026. No dedicated **SFC register of tokenised products** was found; the general list of publicly offered products does not flag tokenisation.

---

## 5. Hong Kong product / deployment precedent register

Confidence key:

- **P**: confirmed by a primary source (HKMA, SFC, info.gov.hk, issuer, prospectus).
- **S**: secondary source only.
- **I**: inferred, with the reasoning stated.
- **OC**: verified on-chain (public RPC plus Sourcify).

"Launch" means the product is live. "Public contract" means a token contract was located on a public chain. The two are kept separate throughout.

| # | Product | Issuer / key roles | Asset | Date | Status | Prod / pilot | Platform / ledger | Public contract | Token standard | Transfer model | Conf. |
|---|---|---|---|---|---|---|---|---|---|---|---|
| D-01 | HKSAR Government tokenised green bond | HKSAR Govt (HKMA arranged); GS DAP platform; CMU clearing and cash-token manager; HSBC registrar, transfer agent and issuer agent | HK$800m 1-yr green bond, 4.05% | Priced 15 Feb 2023; settled 16 Feb 2023 (T+1) | Govt issuance | Production (institutional) | Goldman Sachs **GS DAP**, "private blockchain" | No | Not publicly verified | Institutional holders via custodians; DvP vs HKMA cash tokens | P |
| D-02 | HKSAR Govt multi-currency digital green bonds | HKSAR Govt; HSBC Orion; CMU (linked to Euroclear and Clearstream); BOCHK, CA-CIB, HSBC, ICBC (Asia) as platform direct participants | ~HK$6bn equivalent: HKD, RMB, USD, EUR; 2-yr | 7 Feb 2024 | Govt issuance; HKEX-listed | Production | **HSBC Orion** | No | Not publicly verified | Legal title held by platform direct participants; beneficial interests via CMU / ICSDs | P |
| D-03 | HKSAR Govt digital green bonds (3rd) | HKSAR Govt; HSBC Orion + CMU | ~HK$10bn equivalent, 4 currencies, up to 5-yr | Priced 10 Nov 2025 | Govt issuance; HKEX-listed | Production. HKD and RMB tranches offered settlement in tokenised central-bank money (e-HKD / e-CNY) alongside traditional rails | HSBC Orion | No | Not publicly verified | As D-02. **Settlement mechanics not verified** beyond the press-release wording. | P |
| D-04 | HKSAR Govt digital green bonds (4th) | HKSAR Govt; HSBC trustee and PPA | ~HK$20bn equivalent | Priced 28 Sep 2026 | Govt issuance; first with a trustee structure | Production. HKD tranche settled in HKD tokenised deposits via EnsembleTX | HSBC Orion + CMU | No | Not publicly verified | As D-02 | P |
| D-05 | **HSBC Gold Token** | HSBC (HK) | Loco London gold in an HSBC vault; 1 token = 0.001 troy oz | 27 Mar 2024 | SFC authorised the Principal Brochure | Production, retail | **HSBC Orion** (private DLT) | No | Not publicly verified (proprietary) | Buy/sell with HSBC only; P2P transfer via the HSBC app to HSBC customers; cash redemption only, no physical delivery | P |
| D-06 | **ChinaAMC HKD / USD / RMB Digital Money Market Funds** (tokenised classes) | ChinaAMC (HK) / ChinaAMC Digital OFC; **Standard Chartered Bank (HK)**: administrator, tokenisation agent, digital platform operator, token custodian, registrar (via **Libeara**); Standard Chartered Trustee (HK): custodian; distributors e.g. OSL Digital Securities | HKD / USD / RMB MMF | HKD launch 28 Feb 2025; USD/RMB Jul 2025 (S) | SFC-authorised, retail | Production. Secondary trading on a VATP from 26 Oct 2026 (26PR174) | "Ethereum smart contracts as primary blockchain", permissioned via Libeara (prospectus, 26 Oct 2026) | **Yes (OC)**, e.g. USD Class I proxy `0x85d38585c3ac08268f598282a84b7c0ddfc0d04f`; HKD Class A `0x2833a5d960c56437c242e9594eec463f58996995` | **CMTAT-derived (OC)**: ERC-1967 proxy → implementation `0x37686928…907e`, Sourcify exact match `CMTAT_PROXY`, solc 0.8.17, plus non-upstream `NAVModule`. Not named as CMTAT by the issuer. | Whitelisted wallets; distributor-level on-chain ownership (nominee); **off-chain register prevails**; P2P not permitted except "Primary and Secondary" classes on the named trading platform | P + OC |
| D-07 | Bosera HKD / USD Money Market ETF (Tokenised Class) | Bosera AM (HK); HashKey Tokenisation (agent) | MMF ETF | Announced 28 Mar 2025 | "Approved by SFC" (issuer partner release) | Production (launch not independently verified) | HashKey Chain | Not found | Not publicly verified | Not sourced | P (HashKey release) |
| D-08 | ChinaAMC Digital Gold ETF (Tokenised Unlisted Class) | ChinaAMC Digital OFC | Physical gold | Listed 29 May 2026 (S) | SFC-authorised (prospectus) | Production | Libeara / Ethereum | Yes (OC), e.g. `0xbdD558389D3e9Efea4ef3787D7A914AAc188CF69` | CMTAT-derived (Sourcify `CMTAT_PROXY`) | As D-06 | P + OC |
| D-09 | BlackRock HKD Digital Liquidity Fund | BlackRock; SCB as tokenisation partner (S) | HKD MMF | 2026 (date not verified) | SFC-authorised (S) | Production (I) | Ethereum (OC; same deployer as D-06) | Yes (OC), e.g. `0x8A0Ba801F9E0e3EcBA29Aa50e5BF80896b9034b2` | CMTAT-like interface; implementation **not** Sourcify-verified | Not sourced | S + OC |
| D-10 | UBS tokenised warrant (non-retail) | UBS AG → OSL Digital Securities | Warrant | 7 Feb 2024 | Not SFC-authorised | Pilot / first issuance | Ethereum, "permissioned environment" | Not checked | CMTA states CMTAT was used; UBS release does not say so | Not sourced | P (UBS) + S (CMTA) |
| D-11 | Project Ensemble → Sandbox → **EnsembleTX** | HKMA (SFC co-leads asset-management tokenisation in the Sandbox) | Tokenised deposits, tokenised CeBM, tokenised assets | 7 Mar 2024 / 28 Aug 2024 / 13 Nov 2025 / 2 Nov 2026 | Central-bank programme | Sandbox = **experimental** money; EnsembleTX = **real-value pilot** ("throughout 2026"); 24/7 tokenised CeBM settlement from Nov 2026 | Ledger not named | n/a | n/a | n/a | P |

**Aggregate counts (P):**

- SFC 26PR59: 13 tokenised products offered to the public at March 2026.
- SFC Annual Report 2025-26: 13 tokenised retail products at 31 Mar 2026, about HK$10.8bn AUM.
- LegCo LCQ1 (4 Nov 2026): 13 tokenised MMFs and one tokenised gold product authorised at end-Sep 2026.
- A count of 17 products as of 2 Nov 2026 comes from a secondary report (S) of an SFC speech that was not fetched.

**Interpretation for this specification:**

- The only Hong Kong retail tokenised products with public, verifiable token contracts that were found (D-06, D-08, D-09) use a **permissioned, CMTAT-lineage ERC-20 with RuleEngine, whitelisting and an off-chain golden-source register**. This is evidence of **market practice**, not a regulatory endorsement of CMTAT.
- The fork's NAV module shows that issuers extend the base for product-specific needs. This specification prefers those extensions to live **outside** the base token (§9).
- Holdings in the observed deployments are at **distributor (nominee) level**, which reduces on-chain exposure of end-investor data.

---

## 6. Normative language (RFC 2119 / RFC 8174)

The key words **"MUST"**, **"MUST NOT"**, **"REQUIRED"**, **"SHALL"**, **"SHALL NOT"**, **"SHOULD"**, **"SHOULD NOT"**, **"RECOMMENDED"**, **"NOT RECOMMENDED"**, **"MAY"** and **"OPTIONAL"** in this document are to be interpreted as described in BCP 14 ([RFC 2119], [RFC 8174]) **when, and only when, they appear in all capitals**, as shown here.

| Keyword | Meaning here |
|---|---|
| MUST / MUST NOT | Absolute requirement or prohibition for a conforming implementation of the stated profile. |
| SHOULD / SHOULD NOT | Recommended. Deviation is permitted only with a **written, reasoned justification** recorded in the decision log (§14). |
| MAY | Truly optional; included only with a documented product need. |

Two further rules apply in this document:

- A requirement is not made MUST because a feature is popular. Every requirement states its **rationale** and **provenance** (A/B/C/D).
- Where a regulatory source addresses a *person* (product provider, intermediary), the derived smart-contract requirement is labelled **B** (inferred control), not A, unless the source specifies the control itself.

[RFC 2119]: https://www.rfc-editor.org/rfc/rfc2119.html
[RFC 8174]: https://www.rfc-editor.org/rfc/rfc8174.html

---

## 7. Requirements catalogue

**How to read the tables:**

- Columns: **ID** · **Lvl** (normative level) · **Prov.** (A/B/C/D, §1.5) · **Applies** (scenario/profile; ALL = every profile) · **Statement** · **Rationale and source** · **Design implication** · **Acceptance criteria / test**.
- Test IDs refer to §12.
- "CMTAT" references give the v3.3.0 path unless stated otherwise.

### 7.1 Token basics (TOK)

| ID | Lvl | Prov. | Applies | Statement | Rationale and source | Design implication | Acceptance / test |
|---|---|---|---|---|---|---|---|
| HK-TOK-001 | MUST | C | ALL | The token MUST implement the EIP-20 interface: `totalSupply`, `balanceOf`, `transfer`, `transferFrom`, `approve`, `allowance`, events `Transfer`, `Approval`. | Integrator compatibility ("operationally compatible", 26EC22 ¶11; HKMA DLT Annex item 6 prefers widely accepted standards). CMTAT spec §3: ERC-20 recommended on EVM. | Use the OZ `ERC20Upgradeable` base (CMTAT `ERC20BaseModule`). | T-TOK-01 interface conformance suite |
| HK-TOK-002 | MUST | C | ALL | Failed transfers MUST revert with a specific error. The token MUST NOT return `false`. Integrators MUST still handle a `false` return. | EIP-20: "Callers MUST NOT assume that `false` is never returned!" | CMTAT reverts (OZ v5 custom errors; ERC-7943 / CMTAT errors). | T-TOK-02 |
| HK-TOK-003 | MUST | A (CMTAT spec) / B | ALL | `decimals` MUST be fixed at deployment, immutable, and equal to the minimum legal unit in the terms. It MUST be 0 unless fractional holdings are legally permitted. | CMTAT spec §3.1.1 #11 ("decimals must be 0 unless the law allows fractions"). | CMTAT `decimalsIrrevocable`. | T-TOK-03 |
| HK-TOK-004 | MUST | A (EIP-20) | ALL | Zero-value transfers MUST be treated as normal transfers. Mint MUST emit `Transfer(0x0, to, v)`; burn MUST emit `Transfer(from, 0x0, v)`. | EIP-20. | OZ `_update`. | T-TOK-04 |
| HK-TOK-005 | SHOULD | C | ALL | The token SHOULD expose `name`, `symbol`, a product identifier (`tokenId`, e.g. ISIN or fund class code) and a `version()`. Changes to name or symbol MUST be admin-only and evented. | Identification across custodians and VATPs. | CMTAT `TokenAttributeModule` (`Name`, `Symbol` events, `DEFAULT_ADMIN_ROLE`); `ExtraInformationModule.tokenId`. | T-TOK-05 |
| HK-TOK-006 | SHOULD NOT | C | P-FUND, P-DEBT | The base token SHOULD NOT perform NAV, price, coupon or interest arithmetic. Any such calculation MUST have documented rounding (direction, precision) and be reproducible off-chain. | Keeps the base auditable. The precedent fork (D-06) added on-chain NAV, which shows the risk of base-token bloat. | NAV and coupons live off-chain or in separate modules. | Design review R-01 |

### 7.2 Issuance (ISS)

| ID | Lvl | Prov. | Applies | Statement | Rationale and source | Design implication | Acceptance / test |
|---|---|---|---|---|---|---|---|
| HK-ISS-001 | MUST | B | ALL | Minting MUST be restricted to a dedicated minter role that is not used for any other function. | 23EC52 App. A (b)(iv) note ("mint-and-burn mechanism"); HKMA 20240220 fn 5. | CMTAT `MINTER_ROLE` (`ERC20MintModule`). | T-ISS-01 unauthorised mint reverts |
| HK-ISS-002 | MUST | B | ALL | Mint MUST revert to non-eligible, frozen, or zero addresses, and when the contract is deactivated. | Permissioned token (26EC22 ¶13). | CMTAT validates frozen recipient and deactivation (`_canMintBurnByModule`). The allowlist check on mint comes from the Allowlist variant or the RuleEngine (v3.3.0 passes the operator). | T-ISS-02 |
| HK-ISS-003 | SHOULD | B | ALL | Mint and burn SHOULD require dual control (maker-checker) through a multisig minter or an off-chain approval workflow with a recorded approval reference. | Precedent: two-level approval for mint/burn (D-06 prospectus). Mitigates single-key error and fraud. | Minter = multisig, or service key with off-chain four-eyes and the `data` reference in `Mint`. | T-ISS-03 (process test) |
| HK-ISS-004 | SHOULD | C | P-DEBT, P-EQ, P-PHYS | Fixed-size instruments SHOULD enforce an on-chain supply cap equal to the issued amount or attested inventory. Open-ended funds MAY omit it. | Defence-in-depth against over-issuance. | **Not in CMTAT v3.0.0 or v3.3.0.** Implement as a rule evaluated on mint (from = 0x0) or as an extension. Existence of a cap rule in Rules v0.7.0 was **not verified**. | T-ISS-04 mint above cap reverts |
| HK-ISS-005 | MUST | C | ALL | Every mint MUST emit an event carrying the operator, recipient, amount and an opaque reference (e.g. a dealing ticket hash). | Reconciliation (HK-OBS-002). | CMTAT `Mint(minter, account, value, data)`. | T-OBS-01 |
| HK-ISS-006 | MAY | C | ALL | Batch mint MAY be enabled. If enabled, it MUST be atomic, MUST check array lengths, and SHOULD be bounded by an operational maximum. | Gas/DoS and partial-failure risk. | CMTAT `batchMint`. | T-ISS-05 |
| HK-ISS-007 | MUST | B | ALL | Mint and burn MUST be executed only after the corresponding register entry (subscription or redemption confirmed by the administrator or registrar) exists. The register is the golden source. | 26EC22 ¶10–11; 23EC52 App. A (c)(iii). | Off-chain workflow; on-chain reference in `data`. | T-OPS-02 reconciliation drill |

### 7.3 Burn / redemption (RED)

| ID | Lvl | Prov. | Applies | Statement | Rationale and source | Design implication | Acceptance / test |
|---|---|---|---|---|---|---|---|
| HK-RED-001 | MUST | B | ALL | Product documents MUST state which event extinguishes holder rights: the on-chain burn, or the off-chain register cancellation and payment. On-chain burn MUST NOT be presented as payment. | Ownership representation and finality disclosure (26EC22 ¶17(a)–(b); 23EC52 ¶20(a)). | Documented redemption state machine (§9.4). | Doc review R-02 |
| HK-RED-002 | MUST | C | ALL | Issuer burn MUST require a burner role. Holder self-burn MUST be disabled unless the terms define self-cancellation. | CMTAT spec rationale ("only the issuer … can burn"). | Do not grant `BURNER_FROM_ROLE` or `BURNER_SELF_ROLE` (v3.3.0) / `BURNER_FROM_ROLE` (v3.0.0). These paths are absent from the Allowlist variant. | T-RED-01 |
| HK-RED-003 | SHOULD | B | ALL | The framework SHOULD support burn-and-re-issue (atomic `burnAndMint` or a documented two-step) for theft or key-compromise remediation and migration. | 26EC22 fn 3 ("can incorporate a burning and re-issuance mechanism"); CMTAT spec §2.1. | CMTAT `burnAndMint`: caller needs **both** `BURNER_ROLE` and `MINTER_ROLE`. Assign it to a dedicated recovery multisig. | T-RED-02 |
| HK-RED-004 | SHOULD | C | P-FUND, P-DEBT | Redemption requests and cash payment SHOULD be handled off-chain or by a separate redemption module. The base token SHOULD NOT custody cash. | Separation of concerns; neither CMTAT version has a redeem function. | §9.4. | Design review |
| HK-RED-005 | SHOULD | C | P-DEBT | At final redemption the issuer SHOULD burn all outstanding tokens, set `flagRedeemed` (if a debt variant is used), pause, and then deactivate. | Lifecycle closure. | CMTAT `CreditEvents.flagRedeemed`; `deactivateContract`. | T-RED-03 |

### 7.4 Transfer restrictions (TRF)

| ID | Lvl | Prov. | Applies | Statement | Rationale and source | Design implication | Acceptance / test |
|---|---|---|---|---|---|---|---|
| HK-TRF-001 | MUST | A (AUTH: 26EC22 ¶13) / B (others) | ALL on public networks | On public-permissionless networks the token MUST be permissioned: every `transfer` and `transferFrom` MUST check the sender, recipient and spender against an eligibility control. | 26EC22 ¶13 ("permissioned token"); 23EC52 App. A (b)(iv) note, (f), ¶31; 25EC57 ¶13; HKMA custody Annex ¶10. | CMTAT Allowlist variant (`AllowlistModule`) or RuleEngine with an allowlist rule. On private-permissioned ledgers network access control may substitute (decision D-ENG-03). | T-TRF-01 transfer to a non-allowlisted address reverts |
| HK-TRF-002 | MUST | B | ALL | Eligibility (KYC/AML, investor type, PI status, jurisdiction) MUST be determined off-chain by a regulated party. The chain MUST store only an opaque boolean or class flag per address. | Privacy (HK-PRV-001); 23EC52 App. A (f). | `setAddressAllowlist(addr, true)`; no attributes on-chain. | T-PRV-01 |
| HK-TRF-003 | MUST | C | ALL | The token MUST expose read-only pre-transfer checks so wallets, VATPs and custodians can simulate a transfer. | Integration (26EC22 ¶11). | CMTAT `canTransfer` / `canTransferFrom` (all variants); ERC-1404 `detectTransferRestriction` + `messageForTransferRestriction` (RuleEngine variants); ERC-7943 `canSend` / `canReceive` (v3.3.0). | T-TRF-02 view result equals actual outcome (differential fuzz) |
| HK-TRF-004 | SHOULD | B | WHS, RTL | Different investor classes (e.g. PI-only vs retail; primary-only vs primary-and-secondary) SHOULD be separate token contracts or separately configured rules, never a holder attribute stored on-chain. | 23EC52 ¶27, ¶32 (selling restrictions); precedent D-06 (class-level transfer rules). | One deployment per class (precedent) or a per-class RuleEngine. | T-TRF-03 |
| HK-TRF-005 | MUST | A-derived (26EC23 ¶15(d)) / B | AUTH with secondary trading | Where secondary trading is approved, the allowlist MUST admit the VATP custody and omnibus addresses and permit transfers between primary-register addresses and VATP addresses. Where terms prohibit P2P transfers, transfers between investor addresses MUST revert. | 26EC23 ¶15(d), fn 8; precedent D-06. | Allowlist entries for venues; P2P prohibition needs a rule (e.g. "from or to must be a venue or administrator address"). This is **not** expressible with the binary allowlist alone: use P2 (RuleEngine). | T-TRF-04 |
| HK-TRF-006 | MUST | C | ALL | A frozen or non-eligible spender MUST NOT be able to move tokens via `transferFrom`. | Bypass prevention. | CMTAT checks spender freeze; the allowlist variant checks spender (verify in audit). | T-TRF-05 |
| HK-TRF-007 | MUST | B | ALL | Changing the transfer-rule configuration (RuleEngine address, allowlist enable flag) MUST be admin-only and evented. It SHOULD be timelocked and MUST follow change control. | 26EC22 ¶21 (material change). | CMTAT `setRuleEngine` (`DEFAULT_ADMIN_ROLE`, event `RuleEngine`); `enableAllowlist` (`ALLOWLIST_ROLE`, event `AllowlistEnableStatus`). | T-GOV-04 |
| HK-TRF-008 | MUST | C | ALL | No code path MAY bypass the transfer restrictions. That covers batch transfer, ERC-1363 callbacks, permit, meta-transactions, cross-chain mint/burn, multicall and snapshots. Explicitly privileged enforcement paths (HK-ENF-003) are documented exceptions. | Restriction bypass is the main control failure (T-05). | Prefer variants without unused paths (§10); invariant tests. | T-SEC-03 invariant: a non-eligible address never gains a balance except via documented enforcement |
| HK-TRF-009 | MUST | B | ALL | The allowlist MUST be enabled at deployment, before the first mint. Where it can be disabled (`enableAllowlist(false)`), disabling it MUST be treated as a material change and alerted. | Disabling turns the token permissionless. | Monitor the `AllowlistEnableStatus` event. | T-OBS-03 |

### 7.5 Freeze and enforcement (ENF)

| ID | Lvl | Prov. | Applies | Statement | Rationale and source | Design implication | Acceptance / test |
|---|---|---|---|---|---|---|---|
| HK-ENF-001 | MUST | A (CMTAT spec §3.1.2) / B | ALL | The token MUST support freezing and unfreezing an address by a dedicated enforcer role, with an event carrying the operator and an opaque reason reference. | CMTAT spec mandatory #12–14; AML controls (23EC52 App. A (f)). | CMTAT `setAddressFrozen` (`ENFORCER_ROLE`, `AddressFrozen(account, isFrozen, enforcer, data)`). | T-ENF-01 |
| HK-ENF-002 | SHOULD | C | ALL except P-PHYS (optional) | The token SHOULD support partial-amount freeze (pledge, court order, pending redemption). Frozen amount MUST NOT exceed balance after any operation. | CMTAT spec optional #38–40. | CMTAT `ERC20EnforcementModule` (`ERC20ENFORCER_ROLE`). **v3.3.0 fixes frozen > balance** (issue #375, reported as a known issue in 3.1.0; whether v3.0.0 is affected was not verified). | T-ENF-02 invariant `frozen ≤ balance` |
| HK-ENF-003 | MAY | A-derived / D | Per profile | Forced transfer MAY be enabled only where the legal documents grant the power: court order, statutory transfer, lost-key recovery, compulsory redemption. If enabled: (a) it MUST be restricted to the high-threshold admin or recovery authority; (b) it MUST emit a dedicated event with an opaque legal-basis reference; (c) the destination MUST be an eligible address or burn; (d) it MUST be disclosed in offering documents. | 23EC52 App. A (b)(iv) ("transaction reversals"); HKMA 20240220 fn 5; disclosure of admin controls (23EC52 ¶20(d)). Due process is a legal question (D). | CMTAT `forcedTransfer(from, to, value)`, `DEFAULT_ADMIN_ROLE`. It **bypasses pause and the transfer validation path** and, in v3.3.0, survives deactivation. The eligible-destination check must be procedural or added. | T-ENF-03 |
| HK-ENF-004 | MUST | B / D | ALL | Every enforcement action (freeze, partial freeze, forced transfer, recovery) MUST follow a documented off-chain procedure: legal basis, approvals, record retention, and holder notification where lawful. | Due process; evidential record. | Runbooks RB-04, RB-05 (§13). | T-OPS-04 tabletop |
| HK-ENF-005 | MUST | C | ALL | Enforcement events MUST be reconstructable into a complete audit log (who, what, when, legal-basis reference). | Supervisory and audit evidence. | Indexer (§9.3). | T-OBS-02 |

### 7.6 Emergency controls and deactivation (EMG)

| ID | Lvl | Prov. | Applies | Statement | Rationale and source | Design implication | Acceptance / test |
|---|---|---|---|---|---|---|---|
| HK-EMG-001 | MUST | A (CMTAT spec #6–8) / B | ALL | The token MUST support pausing and unpausing holder transfers by a pauser role, with events. | CMTAT spec mandatory; suspension of dealing (26EC23 ¶22, fn 5). | CMTAT `PauseModule` (`PAUSER_ROLE`, `Paused` / `Unpaused`). | T-EMG-01 |
| HK-EMG-002 | MUST | D | ALL | The pause scope MUST be documented. If independent pausing of issuance and burning is required, it MUST be implemented as an extension. | CMTAT spec: "up to the issuer to decide whether token creation and deletion … are also affected". In CMTAT, issuer `mint`, `burn` and `forcedTransfer` are **not** blocked by pause (Halborn HAL-01, acknowledged as a design choice). | Decision D-PRD-04. | T-EMG-02 asserts the documented behaviour |
| HK-EMG-003 | MUST | A (CMTAT spec #9–10) | ALL | The token MUST support irreversible deactivation (end of life, migration, termination). Deactivation MUST require prior pause and the admin role. | CMTAT spec mandatory. | `deactivateContract`. v3.3.0: `IERC8343`; forced transfer still possible afterwards (document this). | T-EMG-03 |
| HK-EMG-004 | MUST | B | AUTH with 24/7 trading | Pause and freeze MUST be operable 24/7, with an on-call rota and pre-approved emergency authority. | 26EC23 (24/7 secondary trading, suspension duties). | Emergency multisig with a low threshold for pause only. | T-OPS-03 drill |
| HK-EMG-005 | SHOULD | C | ALL | Pausing SHOULD be fast (low threshold, no timelock). Unpausing SHOULD require a higher threshold and an incident-closure record. | Asymmetric risk. | Separate `PAUSER_ROLE` holder; unpause through the governance multisig (procedural). | T-GOV-05 |

### 7.7 Roles and governance (GOV)

| ID | Lvl | Prov. | Applies | Statement | Rationale and source | Design implication | Acceptance / test |
|---|---|---|---|---|---|---|---|
| HK-GOV-001 | MUST | C | ALL | The framework MUST implement role-based access control with separate roles for at least: mint, burn, address freeze, partial freeze, pause, documents/metadata, allowlist, and rule configuration. | Least privilege. | CMTAT roles (§8.2). | T-GOV-01 role matrix test |
| HK-GOV-002 | MUST | C | ALL | `DEFAULT_ADMIN_ROLE` MUST be held only by a high-threshold multisig or MPC policy. It MUST NOT be used for routine operations, and operational roles MUST be granted to other keys. | In CMTAT, `hasRole` returns true for **every** role if the account holds `DEFAULT_ADMIN_ROLE` (`AccessControlModule.sol`, both versions). Admin compromise therefore means total compromise. | Admin = governance multisig + timelock. | T-GOV-02 |
| HK-GOV-003 | SHOULD | C | ALL | Sensitive administrative actions SHOULD be executed through a timelock with a delay agreed with compliance: role grants, rule-engine or allowlist-mode change, upgrade, deactivation, name or symbol change. Emergency pause MUST NOT be timelocked. | Detect-and-respond window; investor notice. | Not built into CMTAT; use an external timelock contract as admin. | T-GOV-03 |
| HK-GOV-004 | MUST | C | ALL | Admin transfer MUST be a two-step, documented procedure: grant the new admin, verify, then revoke the old admin. Role revocation MUST be tested before go-live. | OZ `AccessControlUpgradeable` (used by CMTAT) has no built-in two-step admin transfer. | Runbook RB-02. | T-GOV-04 |
| HK-GOV-005 | MUST | A-derived / B | ALL | Keys for administrative roles MUST be generated, stored and backed up under a documented key-management policy (HSM or MPC, offline generation where practicable, multi-party control), with loss and compromise procedures. | 23EC52 App. A (b)(iv), fn 5 ("loss of administrative cryptographic keys"); HKMA custody Annex ¶11(a); 26EC31 ¶21(c) as baseline. | Custody provider or HSM; key ceremony records. | Key-ceremony audit A-03 |
| HK-GOV-006 | MUST | C | ALL | The role inventory MUST be reconciled at least monthly, and on every change, against `RoleGranted` / `RoleRevoked` events. | Detect drift and unauthorised grants. | Indexer report. | T-OBS-04 |

### 7.8 Upgradeability and immutability (UPG)

| ID | Lvl | Prov. | Applies | Statement | Rationale and source | Design implication | Acceptance / test |
|---|---|---|---|---|---|---|---|
| HK-UPG-001 | MUST | B | ALL | The deployment model (immutable or upgradeable, and the proxy pattern) MUST be decided explicitly, recorded, and disclosed in product documents. | Disclosure of the tokenisation arrangement (26EC22 ¶17); key administrative controls (23EC52 ¶20(d)). | Decision D-ENG-01. | Doc review |
| HK-UPG-002 | SHOULD | C | ALL (default) | The default SHOULD be an **immutable** (standalone) deployment, with migration by pause → record date → new deployment → re-issue from the register → deactivate the old contract. | Smaller admin attack surface. Upgrade is likely a "material change" (26EC22 ¶21). Burn and re-issue is SFC-recognised (fn 3). CMTAT v3.2→v3.3 upgrades need a reinitializer and document re-registration (`doc/technical/breaking-changes.md`), so upgrades are not free. | CMTAT `*Standalone*` variants. | T-UPG-01 migration rehearsal on a testnet |
| HK-UPG-003 | MUST (if upgradeable) | B / C | Where chosen | If upgradeable, all of the following apply. (a) The upgrade authority MUST be separate from token operational roles; a transparent proxy with a dedicated ProxyAdmin is preferred over UUPS, where the admin is the upgrader. (b) Upgrades MUST be timelocked with a delay at least as long as the notice period agreed with the regulator and investors. (c) Storage layout MUST be checked (ERC-7201 namespaces). (d) Every new implementation MUST be independently audited before activation. | 26EC22 ¶21; HKMA DLT Annex item 3 fn 2 (backward compatibility, data migration); CMTAT README notes UUPS has "no segregation between contract rights (admin) and the proxy". | CMTAT `*Upgradeable*` (transparent/beacon) or `CMTATUpgradeableUUPS` (`PROXY_UPGRADE_ROLE`). | T-UPG-02 storage-layout diff; T-UPG-03 |
| HK-UPG-004 | MUST | C | Upgradeable | Implementation contracts MUST be locked against initialisation (`_disableInitializers`), and proxies MUST be initialised atomically at deployment. | Front-running initialisation. | CMTAT implementations call `_disableInitializers()` (AUDIT.md NM-1). | T-UPG-04 |
| HK-UPG-005 | MUST | A (AUTH) | AUTH | Any upgrade, rule-engine replacement, chain change or migration MUST be assessed as a potential "material change to the tokenisation arrangements" requiring prior SFC consultation, and possibly approval, before execution. | 26EC22 ¶21; 26EC23 ¶26. | Change-control gate in the runbook. | Process audit |

### 7.9 Legal and product documents (DOC)

| ID | Lvl | Prov. | Applies | Statement | Rationale and source | Design implication | Acceptance / test |
|---|---|---|---|---|---|---|---|
| HK-DOC-001 | MUST | A (CMTAT spec §3.1.1) / B | ALL | The token MUST reference the legally required documentation (terms, prospectus or offering circular, KFS where applicable) by URI and cryptographic hash. | CMTAT spec attribute "Reference to legally required documentation"; disclosure (26EC22 ¶17). | v3.3.0: `setTerms` (`ExtraInformationModule`) and native ERC-1643 `setDocument(bytes32 name, string uri, bytes32 hash)` (`DOCUMENT_ROLE`). v3.0.0: `terms` in-token; ERC-1643 only via an external (unaudited) DocumentEngine. | T-DOC-01 hash equals the published document |
| HK-DOC-002 | MUST | C | ALL | Document updates MUST emit events. Version history MUST be kept in the authoritative off-chain repository, which MUST be identified in the documents. | Integrity verification. | `DocumentUpdated` / `DocumentRemoved`, `Terms` events. | T-DOC-02 |
| HK-DOC-003 | MUST NOT | B | ALL | Documents referenced on-chain MUST NOT contain personal data. Non-public documents MUST be referenced by hash only, with access-controlled URIs. | Privacy (23EC52 App. A (e)). | Review gate before `setDocument`. | Doc review |

### 7.10 Lifecycle and corporate actions (LCA)

| ID | Lvl | Prov. | Applies | Statement | Rationale and source | Design implication | Acceptance / test |
|---|---|---|---|---|---|---|---|
| HK-LCA-001 | MAY | C | P-DEBT, P-EQ, P-RCV | On-chain balance snapshots MAY be provided through a separate module when record-date entitlements must be computed on-chain. Otherwise the off-chain register computes entitlements. | CMTAT spec optional #15–20. | v3.3.0: only the Snapshot, Debt and DebtEngine variants plus the external SnapshotEngine (unaudited). v3.0.0: SnapshotEngine hook in all non-Light variants. | T-LCA-01 |
| HK-LCA-002 | SHOULD NOT | C | ALL | The base token SHOULD NOT pay distributions (coupons, dividends). A separate distribution module or off-chain paying agent SHOULD be used. | Separation; cash-leg risk. | IncomeVault exists as an **unaudited prototype**; not recommended for P1. | Design review |
| HK-LCA-003 | SHOULD | C | P-DEBT | Debt instruments SHOULD publish key instrument data and credit events (default, redeemed, rating), or reference them in the terms. | CMTAT spec debt attributes and #33–36. | CMTAT Debt / DebtEngine variants (`DEBT_ROLE`; payload-less log events). | T-LCA-02 |
| HK-LCA-004 | MAY | C | ALL | On-chain holder enumeration MAY be enabled. If it is, reads MUST be paginated and bounded. | Holder lists aid reconciliation but increase gas and privacy exposure. | v3.3.0 `HolderListModule`: `holders()` is unbounded, so use `holdersInRange` (CHANGELOG security note). | T-LCA-03 |
| HK-LCA-005 | MUST | B | AUTH | If NAV or price data is published on-chain, its source and update frequency MUST be disclosed, and it MUST NOT be the sole price reference for dealing. | 26EC23 ¶20 (iNAV with data source and update frequency). | Off-chain iNAV; any on-chain oracle is outside the base token. | Doc review |

### 7.11 Settlement integration (STL)

| ID | Lvl | Prov. | Applies | Statement | Rationale and source | Design implication | Acceptance / test |
|---|---|---|---|---|---|---|---|
| HK-STL-001 | MUST | A (23EC52 ¶20(a); 26EC22 ¶17(a)) | ALL | Product documents MUST state whether on-chain or off-chain settlement is final. The token contract and its documentation MUST NOT claim legal settlement finality beyond what the legal model provides. | Direct disclosure requirement; HKMA DLT Annex item 4. | Precedent D-06: the off-chain register prevails. | Doc review |
| HK-STL-002 | MUST (if in scope) | C | WHS, P-DEBT | DvP or escrow, if implemented, MUST be a separate contract that is atomic, supports timeout and cancellation, holds no discretionary admin power over escrowed assets, and has its own threat model and audit. | Base-token minimalism. | Out of P1 scope. | — |
| HK-STL-003 | SHOULD | B | ALL | Cash-leg tokens SHOULD be licensed stablecoins (Cap. 656) or tokenised deposits. Integrations MUST NOT assume uniform ERC-20 behaviour of the cash token (pausing, blacklists, fees, decimals). | 26PR59; 26EC31 ¶2; 26EC26; EnsembleTX (R-16). | Adapter per cash token. | T-STL-01 (if in scope) |
| HK-STL-004 | SHOULD | C | P-FUND | Primary-market minting SHOULD occur only after the administrator confirms cash settlement. Redemption burns SHOULD occur when the redemption is accepted, with payment tracked off-chain. | Avoid unfunded tokens. | Workflow §9.4. | T-OPS-02 |

### 7.12 Custody and recovery (CUS)

| ID | Lvl | Prov. | Applies | Statement | Rationale and source | Design implication | Acceptance / test |
|---|---|---|---|---|---|---|---|
| HK-CUS-001 | MUST | A-derived / B | ALL | A documented lost-key and compromised-wallet procedure MUST exist: freeze the affected address → verify identity off-chain → recover via forced transfer or burn-and-re-issue to a newly verified eligible address. | 26EC22 fn 3; HKMA custody Annex ¶9 ("permissioned tokens with access controls … may enable recovery of lost assets"). | CMTAT `setAddressFrozen` + `forcedTransfer` or `burnAndMint`. | T-CUS-01 recovery drill |
| HK-CUS-002 | MUST | B | ALL | Recovery MUST require off-chain identity re-verification and multi-party approval, and MUST be logged (HK-ENF-004). | Social-engineering risk (T-12). | Runbook RB-05. | Tabletop |
| HK-CUS-003 | MUST | B | ALL | The holding model MUST be defined per product: direct wallet, custodian, nominee or omnibus (e.g. distributor). The allowlist MUST support custodian and omnibus addresses. | 23EC52 App. B; precedent D-06 (distributor nominee). | Allowlist governance for institutional addresses. | T-TRF-04 |
| HK-CUS-004 | SHOULD | A-derived (HKMA custody Annex ¶10) | ALL | Allowlist changes for custodian and venue addresses SHOULD follow stringent change control (dual approval, monitoring). | HKMA custody Annex ¶10 ("stringent controls and oversight on any change to the … whitelist"). | `ALLOWLIST_ROLE` behind a multisig; alerting. | T-OBS-03 |

### 7.13 Privacy (PRV)

| ID | Lvl | Prov. | Applies | Statement | Rationale and source | Design implication | Acceptance / test |
|---|---|---|---|---|---|---|---|
| HK-PRV-001 | MUST NOT | B | ALL | Personal data MUST NOT be stored on-chain. This covers names, identity numbers, contact details, investor-classification attributes, and nationality or jurisdiction per holder. | 23EC52 App. A (e); 26EC22 ¶12; PDPO (statutory text not verified; subject to counsel). | Pseudonymous addresses; off-chain identity registry. | T-PRV-01 static scan of all calldata and events in tests |
| HK-PRV-002 | MUST | C | ALL | `bytes data` and string fields (`information`, freeze or enforcement `data`, `Mint` data) MUST contain only opaque references, such as random case IDs. | Event logs are permanent and public. | Operator-tool validation. | T-PRV-02 |
| HK-PRV-003 | SHOULD | D | ALL | Hashes of personal data SHOULD NOT be used as references. Use random identifiers, because hashes may still be personal data. | Re-identification risk (subject to counsel). | Reference generator. | Design review |
| HK-PRV-004 | MUST | B | ALL | The network choice (public vs permissioned vs confidential) MUST be justified against the product's privacy requirements. | HKMA DLT Annex item 2 (permissionless networks "may not be a natural first choice" for sensitive data); 23EC52 ¶9. | Decision D-ENG-03. | Doc review |

### 7.14 Interoperability (INT)

| ID | Lvl | Prov. | Applies | Statement | Rationale and source | Design implication | Acceptance / test |
|---|---|---|---|---|---|---|---|
| HK-INT-001 | SHOULD | C | ALL | The token SHOULD advertise supported interfaces via ERC-165. | Integrator detection. | v3.3.0 advertises ERC-7943, ERC-1643, ERC-8343, ERC-5679, etc. (§8). | T-INT-01 |
| HK-INT-002 | MUST NOT | C | ALL (base) | Cross-chain or bridge functionality MUST NOT be enabled in the base scope. If later required, it MUST be separately threat-modelled, with supply reconciliation across chains. | Bridge risk; supply integrity. | Use a variant without cross-chain functions (Allowlist), or never grant `CROSS_CHAIN_ROLE`; never set a CCIP admin. | T-INT-02 role absent / functions revert |
| HK-INT-003 | SHOULD NOT | C | ALL | Meta-transactions (ERC-2771) SHOULD NOT be enabled unless required. If enabled, the forwarder MUST be audited and MUST NOT hold any role (in particular `CROSS_CHAIN_ROLE`). | AUDIT.md NM-4. | The forwarder is fixed at construction in CMTAT. Setting it to `address(0)` is assumed to disable trusted forwarding (**verify in audit**). | T-INT-03 |
| HK-INT-004 | MAY | C | ALL | ERC-2612 permit and ERC-1363 callbacks MAY be enabled. If they are, they MUST pass the same validation as `approve` and `transfer` (HK-TRF-008). | Bypass and reentrancy surface. | v3.3.0 Permit and ERC-1363 variants; `ValidationModuleAllowance`. | T-SEC-03 |

### 7.15 Observability (OBS)

| ID | Lvl | Prov. | Applies | Statement | Rationale and source | Design implication | Acceptance / test |
|---|---|---|---|---|---|---|---|
| HK-OBS-001 | MUST | C | ALL | Events MUST be emitted for: mint, burn, freeze/unfreeze, partial freeze/unfreeze, forced transfer, pause/unpause, deactivation, role changes, rule or allowlist configuration, allowlist entries, metadata and document updates. | Auditability. | CMTAT events (§8, row "Events"). | T-OBS-01 every privileged function emits |
| HK-OBS-002 | MUST | A-derived (23EC52 App. A (c)(iii)) | ALL | An independent indexer MUST reconcile on-chain total supply and balances (and frozen amounts) with the register at least daily and at every dealing cut-off. Breaks MUST raise an incident. | Regular reconciliation between extrinsic-rights records and ledger tokens. | §9.3. | T-OPS-02 |
| HK-OBS-003 | MUST | C | ALL | Privileged-role transactions MUST be monitored in real time and alerted to independent staff. | Detect key compromise (T-01). | Monitoring service. | T-OBS-03 |

### 7.16 Security assurance (SEC)

| ID | Lvl | Prov. | Applies | Statement | Rationale and source | Design implication | Acceptance / test |
|---|---|---|---|---|---|---|---|
| HK-SEC-001 | MUST | A (23EC52 App. A (b)(i); 26EC22 ¶14 fn 5, ¶15; HKMA 20240220) | ALL | An independent smart-contract audit of the **exact code and configuration to be deployed** (token, rule engine, rules and any modules) MUST be completed and findings resolved before production. Automated or AI tools and coverage MUST NOT be represented as an audit. | Audit "with a high level of confidence". CMTAT v3.3.0, RuleEngine v3.0.0-rc7 and Rules v0.7.0 are not independently audited. | Audit procurement A-01. | Audit report on file |
| HK-SEC-002 | MUST | A (23EC52 ¶20(c); HKMA 20240220 (B)) | ALL | Audit status MUST be disclosed to clients and investors. | Direct disclosure item. | Offering-document section. | Doc review |
| HK-SEC-003 | MUST | C | ALL | Invariant tests MUST cover at least: Σ balances = `totalSupply`; `frozen(a) ≤ balance(a)`; no transfer while paused; no transfer from, to or by frozen accounts; no non-eligible holder gains a balance except via documented enforcement; supply changes only via mint, burn or forced burn. | Core safety properties. | Foundry or Echidna/Medusa. | T-SEC-01..05 |
| HK-SEC-004 | SHOULD | C | ALL | Static analysis and fuzzing SHOULD run in CI, with every finding triaged and recorded. | Defence-in-depth. | Slither, Aderyn (as used by CMTAT). | CI evidence |
| HK-SEC-005 | MUST | C | ALL | All external calls (rule engine, snapshot engine, ERC-1363 receivers) MUST be reviewed for reentrancy and failure modes. External engines MUST be treated as trusted, audited components under the same change control. | v3.3.0 added `ReentrancyGuardTransient` on the RuleEngine path in some variants only. | Prefer no external engines in P1. | T-SEC-06 |
| HK-SEC-006 | MUST | C | ALL | The compiler version and EVM target MUST be supported by the target chain. | v3.3.0 targets the `osaka` EVM (solc 0.8.38); v3.0.0 targets `prague` (solc 0.8.30). | Verify chain hard-fork support. | T-SEC-07 deployment dry-run |

### 7.17 Operations (OPS)

| ID | Lvl | Prov. | Applies | Statement | Rationale and source | Design implication | Acceptance / test |
|---|---|---|---|---|---|---|---|
| HK-OPS-001 | MUST | A-derived (23EC52 App. A (d); 26EC22 ¶12) | ALL | Runbooks MUST exist and be rehearsed for: deployment, role assignment, pause, freeze, forced transfer, recovery, migration, deactivation, chain outage, chain fork, key compromise. | BCP requirement; DLT events (23EC52 fn 5). | §13. | T-OPS-01..05 |
| HK-OPS-002 | MUST | A-derived (23EC52 App. A (d)) | ALL | A chain-migration plan MUST exist: redeploy on another chain and re-issue from the register. | "Redeployment plans to migrate DLT-related records to a different blockchain". | Off-chain register makes this feasible. | T-UPG-01 |
| HK-OPS-003 | MUST | C | ALL | Deployment parameters MUST be four-eyes reviewed and recorded, and source code MUST be verified on a public explorer or verifier (where the network is public). | Precedent D-06 is Sourcify-verified; transparency. | Deployment checklist. | Checklist |
| HK-OPS-004 | MUST | A (26EC22 ¶19) | AUTH | At least one competent staff member MUST operate or supervise the tokenisation arrangement. | Direct requirement. | Staffing. | Process audit |
| HK-OPS-005 | MUST | A (26EC22 ¶20–21; 23EC52 ¶35) | AUTH, TS | Prior consultation or notification with the SFC (and the HKMA for registered institutions) MUST be completed before launch and before material changes. | Direct requirement. | Regulatory workstream. | Process audit |
| HK-OPS-006 | MUST | B | ALL | A chain-fork and reorganisation policy MUST define the canonical chain, the confirmation depth used for register updates, and the handling of reorged transactions. | 23EC52 fn 5 (forks), App. A (b)(ii) (51% attack, finality). | Indexer confirmation depth. | T-OPS-05 |

---

## 8. Four-way comparison matrix: ERC-20 · CMTAT specification · CMTAT v3.0.0 · CMTAT v3.3.0

### Baselines and pinning

| Baseline | Pin | Source |
|---|---|---|
| **ERC-20** | EIP-20, status Final | https://eips.ethereum.org/EIPS/eip-20 |
| **CMTAT spec** | *CMTAT Framework: Blockchain agnostic functional specifications*, June 2026 (numbering #1–42). The September 2025 edition (#1–34) was in force at v3.0.0. | cmta.ch (§16) |
| **v3.0.0** | Tag `v3.0.0`, commit `69eecc97`, released 2025-08-28 | Paths relative to the repository root |
| **v3.3.0** | Tag `v3.3.0`, commit `08b4fd02`, released 2026-11-04 | Paths relative to the repository root |

**Is v3.3.0 the latest stable release?** Yes, as of 2026-11-18: it is the GitHub "Latest" release, and no newer release, pre-release or tag exists. The brief's "v3.30" is interpreted as v3.3.0. Note that v3.3.0-rc2 to rc4 were *not* flagged as pre-releases on GitHub, but they are release candidates and are not treated as stable here.

### Cell vocabulary

| Term | Meaning |
|---|---|
| **Core** | Present in the standard or base. |
| **Module** | Optional module. |
| **Variant** | Only in some deployment contracts. |
| **Not supported** | Absent. |
| **N/A** | Not applicable. |
| **Not verified** | Not confirmed in this research. |
| **Unclear** | Sources ambiguous. |

The spec column reports **specification** text, not code. The v3.x columns report **source code at the tag**.

> **Matrix scope note.** The ERC-20 standard defines interface only. Every regulated-asset control below (mint, burn, freeze, pause, roles, documents) is "Not supported" in ERC-20. That does not prevent an ERC-20 token from adding them.

| # | Feature | Req ID | Lvl | ERC-20 | CMTAT spec (June 2026) | CMTAT v3.0.0 | CMTAT v3.3.0 (latest stable) | Hong Kong rationale | Primary reference | Proposed approach | Test / acceptance | Decision / open question |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Core interface (`transfer`, `transferFrom`, `approve`, `allowance`, `balanceOf`, `totalSupply`, `Transfer` / `Approval`) | HK-TOK-001 | MUST | Core | §3 recommends ERC-20 on EVM; #1–3 mandatory | Core (OZ `ERC20Upgradeable` 5.4.0 via `ERC20BaseModule`) | Core (OZ 5.7.0) | Integrator compatibility (26EC22 ¶11) | EIP-20; `contracts/modules/wrapper/core/ERC20BaseModule.sol` | Use as-is | T-TOK-01 | — |
| 2 | `name` / `symbol` / `decimals` | HK-TOK-003, -005 | MUST / SHOULD | OPTIONAL | Name mandatory; ticker optional; decimals 0 unless law permits (#11) | Set at init; `decimalsIrrevocable`; `setName` / `setSymbol` (`DEFAULT_ADMIN_ROLE`) | Same; name/symbol moved to `TokenAttributeModule` (new ERC-7201 slot; breaking for upgrades) | Unit must match legal denomination | v3.3.0 `contracts/modules/wrapper/core/TokenAttributeModule.sol` | Fix decimals per terms | T-TOK-03, -05 | D-PRD-02 decimals per product |
| 3 | Failure semantics | HK-TOK-002 | MUST | Returns `bool`; callers must handle `false` | Not specified | Reverts (never returns `false`) | Reverts; specific pause/deactivation errors (3.2.0); ERC-7943 errors | Predictable integration | EIP-20 | Document revert reasons | T-TOK-02 | — |
| 4 | Approve while paused | HK-TRF-008 | SHOULD | N/A | #42 approve "strongly recommended" | **Not** pause-gated | Pause-gated since 3.2.0 (except Light until 3.3.0); revoking (approve 0) always allowed (3.3.0) | Prevent allowance set-up during incidents | v3.3.0 `.../ValidationModule/ValidationModuleAllowance.sol` | Prefer v3.3.0 behaviour | T-EMG-01 | — |
| 5 | Metadata: tokenId, terms, information | HK-TOK-005, HK-DOC-001 | SHOULD / MUST | Not supported | Token ID (optional); reference to legal docs (mandatory attribute) | `ExtraInformationModule` (`EXTRA_INFORMATION_ROLE`); event `Term` | Same; event renamed `Terms`, struct `CMTATTerms` (3.1.0) | Disclosure linkage | `contracts/modules/wrapper/extensions/ExtraInformationModule.sol` | `tokenId` = ISIN or class code; `terms` = URI + hash | T-DOC-01 | — |
| 6 | Mint | HK-ISS-001, -002 | MUST | Not supported (EIP-20 only says creation SHOULD emit `Transfer` from 0x0) | #4 mandatory | `ERC20MintModule.mint` (`MINTER_ROLE`); allowed while paused; blocked if deactivated or recipient frozen | Same; RuleEngine now receives the operator on mint (breaking) | 23EC52 App. A (b)(iv) | `.../core/ERC20MintModule.sol`; `.../controllers/ValidationModule.sol` | Minter = multisig / service key with four-eyes | T-ISS-01, -02 | D-PRD-04 mint during pause |
| 7 | Batch mint / batch transfer | HK-ISS-006 | MAY | Not supported | Not specified | `batchMint`, `batchTransfer` (minter-only, ERC-3643) | Same | Operational efficiency | same file | Enable only with bounded batches | T-ISS-05 | Does `batchTransfer` pass full validation? (verify in audit) |
| 8 | Supply cap | HK-ISS-004 | SHOULD (fixed-size) | Not supported | Not specified | **Not supported** | **Not supported** | Over-issuance defence | grep of `contracts/` (no cap / maxSupply) | Rule on mint, or extension | T-ISS-04 | D-ENG-05 implement cap? |
| 9 | Issuer burn / batch burn | HK-RED-002 | MUST | Not supported | #5 mandatory | `ERC20BurnModule.burn`, `batchBurn` (`BURNER_ROLE`) | Same | Redemption and cancellation | `.../core/ERC20BurnModule.sol` | Use | T-RED-01 | — |
| 10 | Holder burn / `burnFrom` | HK-RED-002 | MUST NOT (default) | Not supported | #41 user-approved cancel (optional) | `burnFrom` and `burn(uint256)` with `BURNER_FROM_ROLE` (cross-chain variants) | `burnFrom` (`BURNER_FROM_ROLE`); `burn(uint256)` (new `BURNER_SELF_ROLE`) | Self-cancellation is rarely in the terms | v3.3.0 `.../options/ERC20CrossChainModule.sol` | Do not grant these roles | T-RED-01 | — |
| 11 | Burn-and-mint (atomic) | HK-RED-003 | SHOULD | Not supported | §2.1 optional (multicall or `burnAndMint`) | `burnAndMint` (needs `BURNER_ROLE` + `MINTER_ROLE`) | Same | Burn and re-issue (26EC22 fn 3) | `contracts/modules/0_CMTATBaseCommon.sol` | Recovery multisig holds both roles | T-RED-02 | — |
| 12 | Redemption workflow | HK-RED-001, -004 | MUST (docs) / SHOULD | Not supported | Debt #35 "flag redeemed" only | **No redeem function.** `flagRedeemed` is informational (Debt variant) | Same | Finality and ownership disclosure | `contracts/interfaces/tokenization/ICMTAT.sol` | Off-chain workflow + burn (§9.4) | T-RED-03 | — |
| 13 | External transfer-rule hook | HK-TRF-001, -007 | MUST (one of 13/14) | Not supported | Validation module #21–23 (optional) | `ValidationModuleRuleEngine.setRuleEngine` (`DEFAULT_ADMIN_ROLE`); `IRuleEngine` (ERC-1404 + ERC-7551 + ERC-3643 compliance) | Same; `IRuleEngine` needs ERC-165; ERC-1404 split out (3.2.0); operator passed (3.3.0); reentrancy guard on Standard, Snapshot and 7551 variants | Permissioned token (26EC22 ¶13) | `contracts/modules/3_CMTATBaseRuleEngine.sol`; RuleEngine v3.0.0-rc7 (**unaudited**) | P2 profile only | T-TRF-01..05 | D-ENG-02 RuleEngine vs allowlist |
| 14 | Built-in allowlist | HK-TRF-001 | MUST (one of 13/14) | Not supported | #23 "assign to whitelist" | Allowlist variant: `setAddressAllowlist`, `batchSetAddressAllowlist`, `enableAllowlist` (`ALLOWLIST_ROLE`) | Same; plus ERC-7551 enforcement overloads | Whitelisting named in 23EC52 ¶31, 25EC57 ¶13 | `contracts/modules/wrapper/options/AllowlistModule.sol` | **P1 default** | T-TRF-01 | HK-TRF-009 enable-flag governance |
| 15 | Pre-transfer check views | HK-TRF-003 | MUST | Not supported | Not specified | `canTransfer` / `canTransferFrom` (all variants); ERC-1404 views (RuleEngine variants) | Same + ERC-7943 `canSend` / `canReceive`; ERC-1404 advertised via ERC-165 | Wallet and VATP pre-checks | `.../controllers/ValidationModule.sol` | Use `canTransferFrom` | T-TRF-02 | — |
| 16 | Address freeze | HK-ENF-001 | MUST | Not supported | #12–14 mandatory | `EnforcementModule.setAddressFrozen` (`ENFORCER_ROLE`); event `AddressFrozen(…, data)` | Same; freezing `address(0)` rejected | AML controls (23EC52 App. A (f)) | `.../core/EnforcementModule.sol` | Use | T-ENF-01 | — |
| 17 | Partial-amount freeze | HK-ENF-002 | SHOULD | Not supported | #38–40 optional | `ERC20EnforcementModule` `freeze` / `unfreezePartialTokens` (`ERC20ENFORCER_ROLE`); not in Light | Same + `setFrozenTokens` (ERC-7943); **frozen > balance fixed** | Pledges, court orders | `.../extensions/ERC20EnforcementModule.sol` | Use v3.3.0 semantics | T-ENF-02 | — |
| 18 | Forced transfer | HK-ENF-003 | MAY (legal basis) | Not supported | #37 optional | `forcedTransfer(from, to, v[, data])` (`DEFAULT_ADMIN_ROLE`); bypasses pause and validation; event `Enforcement` | Same; `from == to` rejected; event `ForcedTransfer`; works after deactivation | "Transaction reversals" (23EC52 App. A) | `.../extensions/ERC20EnforcementModule.sol` | Enable only with a legal basis; procedural eligibility check on destination | T-ENF-03 | D-LEG-03 legal basis |
| 19 | Pause | HK-EMG-001 | MUST | Not supported | #6–8 mandatory | `PauseModule` (`PAUSER_ROLE`) | Same | Suspension (26EC23 ¶22) | `.../core/PauseModule.sol` | Emergency multisig | T-EMG-01 | — |
| 20 | Pause scope (issuer mint/burn) | HK-EMG-002 | MUST (documented) | N/A | Issuer decides whether mint/burn are affected | Pause does **not** block issuer mint, burn or forcedTransfer (HAL-01 design) | Same | Incident containment vs corrective action | Halborn report; `hallobrn-review.md` | Document; add an issuance pause only if required | T-EMG-02 | D-PRD-04 |
| 21 | Deactivation | HK-EMG-003 | MUST | Not supported | #9–10 mandatory | `deactivateContract` (`DEFAULT_ADMIN_ROLE`, requires pause); event `Deactivated` | Same; `IERC8343` (draft ERC-8343) | End of life, migration | `.../core/PauseModule.sol` | Final step in migration and maturity | T-EMG-03 | — |
| 22 | RBAC | HK-GOV-001 | MUST | Not supported | #24–26 optional | OZ `AccessControlUpgradeable`; per-module roles | Same; `_authorize*` hooks allow swapping the access-control scheme (3.1.0) | Least privilege | `.../security/AccessControlModule.sol` | Role matrix §8.2 | T-GOV-01 | — |
| 23 | Admin implicitly holds all roles | HK-GOV-002 | MUST (mitigate) | N/A | Not specified | **Yes**: `hasRole` returns true for any role if admin | **Yes** (same code) | Admin compromise = total compromise | `AccessControlModule.sol` (v3.0.0 l.34–44; v3.3.0 l.41–51) | Admin = high-threshold multisig + timelock | T-GOV-02 | D-ENG-04 fork to remove? |
| 24 | Timelock / two-step admin transfer | HK-GOV-003, -004 | SHOULD / MUST | N/A | Not specified | **Not supported** (external) | **Not supported** (external) | Change notice | — | External timelock as admin | T-GOV-03, -04 | — |
| 25 | Upgradeability | HK-UPG-001..005 | Decision | N/A | Proxy "platform-specific" (§4.1) | Standalone; Upgradeable (transparent / beacon); UUPS (`PROXY_UPGRADE_ROLE`). 13 deployment contracts | Same patterns; 21 deployment contracts. Upgrade from v3.2 needs a reinitializer and document re-registration | Material change (26EC22 ¶21) | `contracts/deployment/`; v3.3.0 `doc/technical/upgradeable.md`, `breaking-changes.md` | **Immutable default** | T-UPG-01..04 | D-ENG-01 |
| 26 | Storage layout | HK-UPG-003 | MUST (if upgradeable) | N/A | N/A | ERC-7201 namespaced (11 namespaces) | ERC-7201; adds `TokenAttributeModule`, `DocumentERC1643Module`, `HolderListModule`, `CCIPModule`, `DebtEngineModule` | Safe upgrades | v3.3.0 `doc/technical/upgradeable.md` | Layout diff in CI | T-UPG-02 | — |
| 27 | Legal documents (ERC-1643) | HK-DOC-001..003 | MUST | Not supported | Reference to legal docs (mandatory); Document engine (§4.1) | Read-only proxy to an **external** DocumentEngine (`DOCUMENT_ROLE` sets the engine) | **Native** `DocumentERC1643Module`: `setDocument(bytes32, uri, hash)`, `removeDocument` (`DOCUMENT_ROLE`); events `DocumentUpdated` / `DocumentRemoved` | Disclosure integrity | v3.3.0 `.../extensions/DocumentERC1643Module.sol` | Native documents (v3.3.0) or `terms` only (v3.0.0) | T-DOC-01, -02 | — |
| 28 | Snapshots | HK-LCA-001 | MAY | Not supported | #15–20 optional | `SnapshotEngineModule` hook in all non-Light variants (external engine) | Only Snapshot, Debt, DebtEngine variants; engine not in constructor | Record dates | v3.3.0 `contracts/modules/0_CMTATBaseSnapshot.sol`; SnapshotEngine v0.5.0 (**unaudited**) | Off-chain register by default | T-LCA-01 | — |
| 29 | Distributions (coupons, dividends) | HK-LCA-002 | SHOULD NOT (in base) | Not supported | #27–32 optional (distribution module) | **Not supported** in token (IncomeVault prototype is separate) | Same | Cash-leg risk | IncomeVault v2.0.0-rc0 (**unaudited**) | Off-chain paying agent | — | — |
| 30 | Debt data / credit events | HK-LCA-003 | SHOULD (P-DEBT) | Not supported | Debt attributes; #33–36 | Debt variant (`DEBT_ROLE`; optional DebtEngine) | Debt (on-chain data + snapshots) and DebtEngine variants split (3.2.0) | Bond lifecycle transparency | `contracts/interfaces/tokenization/ICMTAT.sol` | P-DEBT only | T-LCA-02 | — |
| 31 | Holder enumeration | HK-LCA-004 | MAY | Not supported | Not specified | **Not supported** | HolderList variant (`holdersInRange`; `holders()` unbounded) | Reconciliation aid; privacy trade-off | v3.3.0 `contracts/modules/8_CMTATBaseHolderList.sol` | Off-chain indexer instead | T-LCA-03 | — |
| 32 | DvP / settlement | HK-STL-001..004 | Out of base scope | Not supported | Not specified | **Not supported** | **Not supported** | Finality disclosure | — | Separate module if needed | — | D-ENG-06 |
| 33 | Cross-chain mint/burn | HK-INT-002 | MUST NOT (base) | Not supported | Not specified | ERC-7802 `crosschainMint` / `crosschainBurn` (`CROSS_CHAIN_ROLE`) in Standard, UUPS, 1363, 7551 variants | Same + Chainlink CCIP admin (`setCCIPAdmin`, `DEFAULT_ADMIN_ROLE`); more variants | Bridge risk, supply integrity | v3.3.0 `.../options/ERC20CrossChainModule.sol` | Allowlist variant (absent) or never grant the role | T-INT-02 | — |
| 34 | Meta-transactions (ERC-2771) | HK-INT-003 | SHOULD NOT | Not supported | "Gasless" listed (§4.1) | `ERC2771Module` (forwarder fixed at construction): all variants except Debt and Light | Std, UUPS, Snapshot, HolderList, 1363, 7551, Allowlist | Forwarder trust | `.../options/ERC2771Module.sol` | Forwarder = `address(0)` (verify) | T-INT-03 | — |
| 35 | Permit (ERC-2612) / multicall | HK-INT-004 | MAY | Not supported | Not specified | **Not supported** | Permit variant (ERC-2612 + ERC-6357 multicall) | Gasless approvals | v3.3.0 `contracts/deployment/permit/` | Exclude in P1 | T-SEC-03 | — |
| 36 | ERC-1363 callbacks | HK-INT-004 | MAY | Not supported | Not specified | ERC-1363 variant | ERC-1363 variant (on ERC-7551 enforcement base) | Reentrancy surface | `contracts/deployment/ERC1363/` | Exclude in P1 | T-SEC-06 | — |
| 37 | ERC-165 | HK-INT-001 | SHOULD | Not supported | Not specified | AccessControl, IERC7802, ERC-1363 | Adds ERC-5679, ERC-7943, ERC-8343, ERC-1643, ERC-1404 (+ extension), HolderList | Integrator detection | v3.3.0 `2_CMTATBaseAccessControl.sol`, `4_CMTATBaseERC1404.sol` | Use | T-INT-01 | — |
| 38 | ERC-3643 compatibility | HK-INT-001 | MAY | N/A | Not specified | Partial interfaces "without on-chain identity" (`IERC3643Partial.sol`) | Same (renamed interfaces; extends ERC-7943) | Tooling compatibility; identity stays off-chain | `contracts/interfaces/tokenization/IERC3643Partial.sol` | Use partial; no ONCHAINID | T-INT-01 | — |
| 39 | ERC-7943 (uRWA) | HK-TRF-003 | MAY | N/A | Not specified | **Not supported** | `canSend`, `canReceive`, `setFrozenTokens`, `forcedTransfer`, id `0x3edbb4c4` (ERC status not verified) | RWA integrator interface | v3.3.0 `.../controllers/ValidationModule.sol` | Available | T-INT-01 | — |
| 40 | ERC-7551 | — | MAY | N/A | Not specified | ERC-7551 variant (draft standard) | Same; enforcement overloads in more variants | German eWpG interface; not HK-specific | `contracts/interfaces/tokenization/draft-IERC7551.sol` | Not needed | — | — |
| 41 | Events for sensitive actions | HK-OBS-001 | MUST | `Transfer`, `Approval` only | Not specified | `Mint`, `Burn`, `AddressFrozen`, `TokensFrozen` / `Unfrozen`, `Enforcement`, `Paused`, `Deactivated`, Role*, `RuleEngine`, `Term`, … | Adds `ForcedTransfer`, `Frozen`, `DocumentUpdated` / `Removed`, `Terms`, `CCIPAdminTransferred`, `HolderAdded` / `Removed` | Audit trail | `contracts/interfaces/`, `contracts/modules/` | Indexer schema | T-OBS-01 | — |
| 42 | Independent audit | HK-SEC-001 | MUST | N/A | §2.4: users must check audit status | **Halborn** (1–9 Jul 2025, on v3.0.0-rc5 commit `04dad82` + fixes): 0 critical / 0 high / 0 medium / 2 low / 9 informational. Earlier ABDK audits of v1.0 and v2.3.0 | **Not audited.** README: "v3.1.0, v3.2.0 and v3.3.0 have NOT been formally audited". Reviewed with Slither, Aderyn and AI tools (not audits); Sequent "pre-verification review" | "High level of confidence" (23EC52 App. A (b)(i)) | v3.0.0 `doc/audits/Halborn-CMTATv3.0.0-2025/`; v3.3.0 `README.md` l.193, `doc/security/AUDIT.md` | Commission an audit of the deployed config | Audit report | D-ENG-07 version choice |
| 43 | Toolchain | HK-SEC-006 | MUST | N/A | N/A | solc 0.8.30, EVM `prague`, OZ 5.4.0 | solc 0.8.38, EVM `osaka`, OZ 5.7.0 | Chain compatibility | `hardhat.config.js`, `package.json` | Verify target chain | T-SEC-07 | — |
| 44 | Tests / coverage (claimed) | HK-SEC-003 | — | N/A | N/A | 2,635 tests; README ~99.17%; committed report statements 99.19% | 6,134 tests; doc claims ~99.43%; **committed report shows 99.07% statements** (mismatch, possibly stale) | Coverage ≠ audit | v3.x `doc/test/coverage/index.html` | Own invariant/fuzz suite | T-SEC-01..05 | — |

### 8.1 Material v3.0.0 → v3.3.0 differences (from `v3.3.0:CHANGELOG.md`)

| Area | Change | Impact for this specification |
|---|---|---|
| Audit | v3.0.0 audited; v3.1.0–v3.3.0 not | Re-audit required for v3.3.0 (HK-SEC-001) |
| Documents | External read-only DocumentEngine → native in-token ERC-1643 (`bytes32` names) | v3.3.0 removes an unaudited external dependency for documents |
| Snapshots | All non-Light variants → only Snapshot, Debt, DebtEngine variants | Fewer external calls in the P1 variant |
| Storage | Name/symbol to a new ERC-7201 slot; documents must be re-registered; no in-place upgrade without a reinitializer | Supports the immutable-by-default decision (HK-UPG-002) |
| RuleEngine interface | Operator passed on mint/burn/cross-chain; `IRuleEngine` needs ERC-165; ERC-1404 split | RuleEngine versions must be paired with token versions |
| Fixes | Frozen > balance; freeze `address(0)`; `forcedTransfer(from, from)`; allowance revocation while paused; ERC-1404 zero-value consistency | Several fixes relevant to enforcement correctness |
| Additions | ERC-7943; `BURNER_SELF_ROLE`; CCIP admin; Permit, Snapshot, HolderList variants | Excluded from P1 unless needed |
| Naming | Standard contracts renamed `CMTATStandardStandalone` / `CMTATStandardUpgradeable` (v3.3.0-rc1) | Deployment scripts must use the new names |
| Documentation defects observed | v3.0.0 README links a non-existent `CMTAT_Halborn_final.pdf`; the real file is `Taurus_CMTAT_Smart_Contract_Security_Assessment_Report_Halborn.pdf`. Coverage claim mismatch in v3.3.0 | Cite file paths, not README claims |

### 8.2 CMTAT role map and proposed holders (P1)

| Role | Functions (v3.3.0) | Proposed holder (P1) | Notes |
|---|---|---|---|
| `DEFAULT_ADMIN_ROLE` | Everything (implicit); `setName` / `setSymbol`, `setRuleEngine`, `deactivateContract`, `forcedTransfer`, `setCCIPAdmin` | Governance multisig (e.g. 3-of-5) behind a timelock | Never used for routine operations |
| `MINTER_ROLE` | `mint`, `batchMint`, `batchTransfer` | Issuance multisig or service key with four-eyes | |
| `BURNER_ROLE` | `burn`, `batchBurn` | Redemption multisig or service key | `burnAndMint` needs both minter and burner |
| `BURNER_FROM_ROLE`, `BURNER_SELF_ROLE` | `burnFrom`, `burn(uint256)` | **Not granted** | Absent in the Allowlist variant |
| `CROSS_CHAIN_ROLE` | `crosschainMint` / `crosschainBurn` | **Not granted** | Absent in the Allowlist variant |
| `PAUSER_ROLE` | `pause` / `unpause` | Emergency multisig (low threshold) | Unpause by governance procedure |
| `ENFORCER_ROLE` | `setAddressFrozen` | Compliance multisig | |
| `ERC20ENFORCER_ROLE` | Partial freeze | Compliance multisig | |
| `ALLOWLIST_ROLE` | Allowlist management, `enableAllowlist` | Eligibility service key (entries) plus a separate procedure for `enableAllowlist` | `enableAllowlist(false)` is alerted |
| `DOCUMENT_ROLE`, `EXTRA_INFORMATION_ROLE` | Documents, terms, tokenId, information | Product operations | |
| `SNAPSHOOTER_ROLE`, `DEBT_ROLE`, `DEBT_ENGINE_ROLE`, `DOCUMENT_ENGINE_ROLE`, `PROXY_UPGRADE_ROLE` | Variant-specific | Not applicable in P1 | |

---

## 9. Proposed architecture

### 9.1 Layering

```mermaid
flowchart TB
  subgraph OFF["Off-chain (authoritative)"]
    REG["Register of ownership<br/>(registrar / administrator)<br/>GOLDEN SOURCE"]
    ELIG["Eligibility service<br/>KYC/AML, investor class,<br/>jurisdiction (PII stays here)"]
    DOCS["Document repository<br/>(versioned, hashed)"]
    OPS["Operations & governance<br/>multisigs, timelock, runbooks"]
    IDX["Indexer & reconciliation<br/>monitoring / alerting"]
    CASH["Cash leg<br/>CMU / RTGS / licensed stablecoin /<br/>tokenised deposit"]
  end
  subgraph ON["On-chain"]
    TOKEN["Base token (CMTAT allowlist variant)<br/>ERC-20 + mint/burn + freeze/partial freeze<br/>+ forced transfer + pause/deactivate<br/>+ allowlist + documents/terms"]
    RULES["Optional: RuleEngine + rules (P2)"]
    MODS["Optional modules (profile-specific):<br/>snapshot, debt data, DvP escrow"]
  end
  ELIG -- "allowlist true/false" --> TOKEN
  OPS -- "role-gated calls" --> TOKEN
  DOCS -- "URI + hash" --> TOKEN
  TOKEN -. "transferred() hook" .-> RULES
  TOKEN -. "operateOnTransfer()" .-> MODS
  TOKEN -- "events" --> IDX
  REG <-- "reconcile daily / cut-off" --> IDX
  CASH -- "settlement confirmation" --> OPS
```

### 9.2 What belongs on-chain and what stays off-chain

| Concern | On-chain | Off-chain | Rationale |
|---|---|---|---|
| Balances and transfers of tokens | ✔ | Mirrored in the register | Ledger function |
| Legal title / register of record | Only if the documents designate the ledger as register | ✔ (default golden source) | 26EC22 ¶10–11; precedent D-06 |
| Eligibility decision | Boolean or class flag | ✔ Full KYC, investor type | Privacy (HK-PRV-001) |
| Personal data | ✘ Never | ✔ | 23EC52 App. A (e) |
| Legal documents | URI + hash | ✔ Full text | Integrity + privacy |
| NAV / pricing | ✘ (base); optional separate oracle | ✔ iNAV feed | 26EC23 ¶20 |
| Distributions / coupons | ✘ (base); optional module | ✔ Paying agent | Separation |
| Settlement finality | Per documents | Per documents | HK-STL-001 |
| Enforcement legal basis | Opaque reference in `data` | ✔ Case file | Due process + privacy |
| Governance approvals | Multisig and timelock transactions | ✔ Approval records | Evidence |

### 9.3 Reconciliation and observability

- The indexer consumes all events listed in HK-OBS-001 from a finalised block depth (HK-OPS-006). It rebuilds balances, frozen amounts, allowlist state and role holders.
- Daily and at each dealing cut-off it compares: `totalSupply` vs units outstanding in the register; per-address balances vs register positions (or distributor/nominee aggregates); role holders vs the approved role inventory.
- Any break opens an incident ticket. Material breaks can trigger a pause (RB-03).

### 9.4 Fund subscription / redemption state machine (P-FUND reference)

```mermaid
stateDiagram-v2
  [*] --> SubscriptionReceived
  SubscriptionReceived --> CashConfirmed: administrator confirms cash
  CashConfirmed --> RegisterUpdated: units allotted at NAV
  RegisterUpdated --> Minted: mint(to=eligible address, data=dealingRef)
  Minted --> [*]
  state Redemption {
    [*] --> RedemptionAccepted
    RedemptionAccepted --> Burned: burn(from, value, data=dealingRef)
    Burned --> RegisterCancelled
    RegisterCancelled --> Paid: cash paid off-chain
    Paid --> [*]
  }
```

The legal documents decide which state extinguishes holder rights (HK-RED-001).

### 9.5 Profiles (configurations of the same base)

| Profile | Base | Additions | Typical use |
|---|---|---|---|
| **HK-P1** | CMTAT v3.3.0 `CMTATStandaloneAllowlist` | None | AUTH fund classes (primary only), TS with binary eligibility |
| **HK-P2** | CMTAT v3.3.0 `CMTATStandardStandalone` + RuleEngine + rules | Per-class rules (venue-only transfers, caps, holder limits, windows) | AUTH with secondary trading (HK-TRF-005), WHS, RCV |
| **HK-P3-DEBT** | `CMTATStandaloneDebt` (on-chain debt data + snapshots) | SnapshotEngine if on-chain record dates are required | Bonds and notes |
| **HK-P3-EQ** | `CMTATStandaloneSnapshot` | SnapshotEngine | Shares with on-chain record dates |
| **HK-P3-PHYS** | P1 | Supply-cap rule tied to attested inventory (P2 mechanism) | Gold / physical |

---

## 10. Feature profile table

| Feature | Core | Recommended | Optional | Asset-specific | Excluded (initial release) |
|---|---|---|---|---|---|
| ERC-20 interface, fixed decimals | ✔ | | | | |
| Role-gated mint / burn | ✔ | | | | |
| Permissioned transfers (allowlist or RuleEngine) | ✔ | | | | |
| Pre-transfer check views | ✔ | | | | |
| Address freeze | ✔ | | | | |
| Pause / unpause | ✔ | | | | |
| Deactivation | ✔ | | | | |
| Document / terms reference (URI + hash) | ✔ | | | | |
| Events for all privileged actions | ✔ | | | | |
| Partial freeze | | ✔ | | | |
| Burn-and-re-issue (recovery / migration) | | ✔ | | | |
| External timelock + multisig governance | | ✔ | | | |
| Immutable deployment | | ✔ | | | |
| Forced transfer | | | ✔ (legal basis) | | |
| Supply cap | | | | ✔ (P-DEBT, P-EQ, P-PHYS) | |
| RuleEngine with custom rules | | | ✔ (P2) | | |
| Snapshots | | | | ✔ (P-DEBT, P-EQ, P-RCV) | |
| Debt data / credit events | | | | ✔ (P-DEBT) | |
| Holder enumeration | | | ✔ | | |
| Upgradeable proxy | | | ✔ (with HK-UPG-003) | | |
| On-chain distributions | | | | | ✔ |
| DvP escrow | | | | | ✔ (separate project) |
| On-chain NAV | | | | | ✔ |
| Cross-chain (ERC-7802, CCIP) | | | | | ✔ |
| ERC-2771 meta-tx | | | | | ✔ |
| ERC-2612 permit, ERC-1363 | | | | | ✔ |
| Holder self-burn / `burnFrom` | | | | | ✔ |
| On-chain identity (ONCHAINID) | | | | | ✔ |

---

## 11. Threat model and risk register

L = likelihood and I = impact, each rated H/M/L. Ratings are a qualitative engineering judgement.

| ID | Threat | L | I | Primary mitigations | Requirements | Residual / notes |
|---|---|---|---|---|---|---|
| T-01 | Compromise of `DEFAULT_ADMIN_ROLE` key (all powers, because admin holds every role) | M | H | High-threshold multisig, timelock, HSM/MPC, real-time alerting | HK-GOV-002, -003, -005, HK-OBS-003 | Inherent in the CMTAT design (D-ENG-04) |
| T-02 | Compromise of minter key leading to over-issuance | M | H | Multisig/four-eyes, supply cap, reconciliation, pause | HK-ISS-003, -004, HK-OBS-002 | Cap not native in CMTAT |
| T-03 | Malicious or erroneous insider forced transfer | L | H | Admin-only, legal-basis procedure, event audit, disclosure | HK-ENF-003, -004, -005 | Forced transfer bypasses pause and validation |
| T-04 | Upgrade or admin abuse introducing malicious logic | L | H | Immutable default; timelock, separate ProxyAdmin, re-audit | HK-UPG-002, -003, -005 | N/A for P1 |
| T-05 | Transfer-restriction bypass via a secondary path (batchTransfer, ERC-1363, permit, cross-chain, meta-tx) | M | H | Variant minimisation, invariant tests, audit | HK-TRF-008, HK-INT-002..004 | Verify `batchTransfer` validation |
| T-06 | Allowlist disabled or mis-administered | M | H | `ALLOWLIST_ROLE` separation, alert on `AllowlistEnableStatus`, dual control | HK-TRF-009, HK-CUS-004 | |
| T-07 | Compromised eligibility service whitelists ineligible addresses | M | H | Service hardening, rate limits, reconciliation to the KYC system, monitoring | HK-TRF-002, HK-OBS-002 | Off-chain dependency |
| T-08 | RuleEngine bug or malicious engine (P2) | M | H | Audited engine, admin-only change, timelock, reentrancy review | HK-TRF-007, HK-SEC-005 | RuleEngine v3.0.0-rc7 unaudited |
| T-09 | Reentrancy via external hooks (rule engine, snapshot engine, ERC-1363 receiver) | L | M | Avoid hooks in P1; guards; review | HK-SEC-005 | v3.3.0 guard only in some variants |
| T-10 | DoS: unbounded loops (`holders()`, large batches), engine reverts blocking all transfers | M | M | Bounded batches, `holdersInRange`, engine-failure runbook | HK-ISS-006, HK-LCA-004 | |
| T-11 | Holder key loss or theft | H | M | Freeze + recovery (forced transfer / burn-and-re-issue) | HK-CUS-001, -002 | Recovery needs legal basis |
| T-12 | Social engineering of the recovery process | M | H | Identity re-verification, multi-party approval, cooling-off | HK-CUS-002 | |
| T-13 | Personal data leaked on-chain via `data` / `information` fields | M | H | Opaque references only; operator-tool validation | HK-PRV-001..003 | Irreversible once published |
| T-14 | Register and ledger divergence | M | H | Golden-source rule, daily reconciliation, incident process | HK-ISS-007, HK-OBS-002 | |
| T-15 | Chain fork, reorganisation or outage; finality ambiguity | L | H | Confirmation depth, canonical-chain policy, migration plan | HK-OPS-002, -006, HK-STL-001 | |
| T-16 | Front-running / MEV on allowlist changes or pause (e.g. moving tokens before a freeze lands) | L | M | Private transaction submission for enforcement; atomic freeze-then-act; pause first | HK-ENF-004 | Limited relevance when all holders are permissioned |
| T-17 | Approve/allowance race (EIP-20 known issue) | L | L | UI sets allowance to 0 first; P1 discourages allowances | HK-TOK-001 | |
| T-18 | Precision / rounding errors in unit conversion (NAV, coupons) | M | M | Off-chain calculation with documented rounding; fixed decimals | HK-TOK-003, -006 | |
| T-19 | Accidental transfer to a wrong but eligible address | M | L | Pre-transfer checks; recovery via forced transfer with legal basis | HK-TRF-003, HK-ENF-003 | |
| T-20 | Signature replay (permit, meta-tx) | L | M | Excluded in P1; if enabled, EIP-712 domain separation and nonces | HK-INT-003, -004 | |
| T-21 | Compiler or EVM incompatibility on the target chain (`osaka`) | M | M | Chain capability check, deployment dry-run | HK-SEC-006 | |
| T-22 | Using unaudited code under an "audited" claim | M | H | Audit of exact commit; disclosure | HK-SEC-001, -002 | v3.3.0 currently unaudited |
| T-23 | Cash-token failure (stablecoin depeg, pause, blacklist) in settlement | L | H | Licensed cash tokens; per-token adapter; fallback rails | HK-STL-003 | Out of P1 scope |

---

## 12. Test and assurance plan

### 12.1 Test suites and requirement traceability

| Test ID | Description | Type | Requirements |
|---|---|---|---|
| T-TOK-01 | EIP-20 conformance (interfaces, events, zero-value transfers) | Unit | HK-TOK-001, -004 |
| T-TOK-02 | Revert semantics and error selectors | Unit | HK-TOK-002 |
| T-TOK-04 | Zero-value transfer emits `Transfer`; mint and burn emit `Transfer` from / to `0x0` | Unit | HK-TOK-004 |
| T-TOK-03 | Decimals immutable and equal to configuration | Unit | HK-TOK-003 |
| T-TOK-05 | Name / symbol / tokenId management, admin-only, evented | Unit | HK-TOK-005 |
| T-ISS-01 | Mint by non-minter reverts; admin implicit role documented | Unit | HK-ISS-001, HK-GOV-002 |
| T-ISS-02 | Mint to a non-allowlisted, frozen or zero address reverts; mint after deactivation reverts | Unit | HK-ISS-002 |
| T-ISS-03 | Maker-checker workflow evidence | Process | HK-ISS-003 |
| T-ISS-04 | Mint exceeding the cap reverts (if a cap is implemented) | Unit | HK-ISS-004 |
| T-ISS-05 | Batch length mismatch, empty batch, max-size batch | Unit / gas | HK-ISS-006 |
| T-RED-01 | Holder burn paths unavailable or revert | Unit | HK-RED-002 |
| T-RED-02 | `burnAndMint` requires both roles; atomicity | Unit | HK-RED-003 |
| T-RED-03 | Maturity sequence: burn all → flag redeemed → pause → deactivate | Integration | HK-RED-005, HK-EMG-003 |
| T-TRF-01 | Transfer / transferFrom to and from non-allowlisted addresses revert | Unit | HK-TRF-001 |
| T-TRF-02 | Differential fuzz: `canTransferFrom` result == actual transfer outcome | Fuzz | HK-TRF-003 |
| T-TRF-03 | Class separation (separate deployments / rules) | Integration | HK-TRF-004 |
| T-TRF-04 | Venue / omnibus transfers allowed; P2P blocked (P2) | Integration | HK-TRF-005, HK-CUS-003 |
| T-TRF-05 | Frozen or non-eligible spender cannot `transferFrom` | Unit | HK-TRF-006 |
| T-ENF-01 | Freeze / unfreeze, events, blocked transfers | Unit | HK-ENF-001 |
| T-ENF-02 | Invariant `frozen ≤ balance` under random operations | Invariant | HK-ENF-002 |
| T-ENF-03 | Forced transfer: role, events, destination policy, works while paused (documented) | Unit | HK-ENF-003 |
| T-EMG-01 | Pause blocks transfers and approvals (v3.3.0); unpause | Unit | HK-EMG-001 |
| T-EMG-02 | Mint / burn / forcedTransfer behaviour during pause matches the documented scope | Unit | HK-EMG-002 |
| T-EMG-03 | Deactivation requires pause; irreversible; post-deactivation behaviour documented | Unit | HK-EMG-003 |
| T-GOV-01 | Role matrix: each function callable only by its role (and admin) | Unit | HK-GOV-001 |
| T-GOV-02 | Admin key held by multisig on deployment (deployment verification) | Deployment | HK-GOV-002 |
| T-GOV-03 | Timelock enforces delay on sensitive actions; pause bypasses | Integration | HK-GOV-003 |
| T-GOV-04 | Two-step admin rotation and role revocation rehearsal | Integration | HK-GOV-004, HK-TRF-007 |
| T-GOV-05 | Pause / unpause threshold asymmetry | Process | HK-EMG-005 |
| T-UPG-01 | Testnet migration rehearsal (pause → snapshot from register → redeploy → re-issue → deactivate) | Rehearsal | HK-UPG-002, HK-OPS-002 |
| T-UPG-02 | Storage-layout diff between implementations (if upgradeable) | CI | HK-UPG-003 |
| T-UPG-03 | Upgrade through timelock with separate ProxyAdmin | Integration | HK-UPG-003 |
| T-UPG-04 | Implementation cannot be initialised | Unit | HK-UPG-004 |
| T-DOC-01 | On-chain hash equals hash of the published document | Integration | HK-DOC-001 |
| T-DOC-02 | Document update / removal events | Unit | HK-DOC-002 |
| T-LCA-01..03 | Snapshot correctness; debt data; paginated holder list (profile-specific) | Unit | HK-LCA-001, -003, -004 |
| T-STL-01 | Cash-token adapter behaviour under pause, blacklist, decimals (if in scope) | Integration | HK-STL-003 |
| T-CUS-01 | Lost-key recovery drill end to end | Rehearsal | HK-CUS-001, -002 |
| T-PRV-01 | Scan all calldata and events in test fixtures and operator tools for personal-data patterns | Static | HK-PRV-001, HK-TRF-002 |
| T-PRV-02 | Operator tools reject non-opaque `data` | Unit | HK-PRV-002 |
| T-INT-01 | ERC-165 `supportsInterface` for advertised IDs | Unit | HK-INT-001 |
| T-INT-02 | Cross-chain functions absent or revert; no CCIP admin | Unit | HK-INT-002 |
| T-INT-03 | Forwarder configuration; meta-tx disabled | Unit | HK-INT-003 |
| T-OBS-01 | Every privileged function emits its event | Unit | HK-OBS-001, HK-ISS-005 |
| T-OBS-02 | Indexer reconstructs the enforcement log | Integration | HK-ENF-005 |
| T-OBS-03 | Alerts on allowlist-mode change, role grants, privileged transactions | Integration | HK-OBS-003, HK-TRF-009, HK-CUS-004 |
| T-OBS-04 | Role-inventory reconciliation report | Integration | HK-GOV-006 |
| T-SEC-01..05 | Invariants of HK-SEC-003 (supply conservation, freeze, pause, eligibility, supply-change paths) | Invariant / fuzz | HK-SEC-003, HK-TRF-008 |
| T-SEC-06 | Reentrancy tests with malicious engine / receiver mocks | Unit | HK-SEC-005 |
| T-SEC-07 | Deployment dry-run on the target chain fork (EVM version) | Deployment | HK-SEC-006 |
| T-OPS-01 | Runbook tabletop for each RB-xx | Tabletop | HK-OPS-001 |
| T-OPS-02 | Reconciliation break drill | Rehearsal | HK-OBS-002, HK-ISS-007, HK-STL-004 |
| T-OPS-03 | 24/7 pause drill out of hours | Rehearsal | HK-EMG-004 |
| T-OPS-04 | Enforcement due-process tabletop | Tabletop | HK-ENF-004 |
| T-OPS-05 | Reorg handling in the indexer | Integration | HK-OPS-006 |

Requirements verified by document or process review rather than tests: HK-TOK-006, HK-RED-001, -004, HK-UPG-001, -005, HK-DOC-003, HK-LCA-002, -005, HK-STL-001, -002, HK-PRV-003, -004, HK-SEC-001, -002, HK-OPS-003..005.

### 12.2 Assurance activities

| ID | Activity | Evidence | Requirements |
|---|---|---|---|
| A-01 | Independent smart-contract audit of the exact commit and configuration (token + any engine / rules) | Final report, remediation verification | HK-SEC-001 |
| A-02 | Static analysis (Slither, Aderyn) and fuzzing in CI | CI artefacts, triage log | HK-SEC-004 |
| A-03 | Key ceremony and key-management review | Ceremony minutes, attestation | HK-GOV-005 |
| A-04 | Security review of off-chain components (eligibility service, operator tools, indexer) | Pen-test report | T-07, T-13 |
| A-05 | Legal opinion on ownership representation, finality and enforcement powers (on request for AUTH) | Opinion | HK-RED-001, HK-ENF-003, 26EC22 ¶16 |
| A-06 | BCP / DR test, including chain migration | Test report | HK-OPS-001, -002 |
| A-07 | Third-party verification of the tokenisation arrangement (on SFC request) | Report | 26EC22 ¶15 |

---

## 13. Deployment and operations checklist

**Before deployment**

- [ ] Legal classification and regulatory route confirmed by counsel (§3); prior consultation with the SFC/HKMA completed (HK-OPS-005).
- [ ] Profile selected (P1/P2/P3) and decision log complete (§14).
- [ ] Exact commit pinned; independent audit complete; findings closed (HK-SEC-001).
- [ ] Target chain supports the compiler / EVM version; dry-run on a fork (HK-SEC-006).
- [ ] Decimals, name, symbol, tokenId, terms URI + hash reviewed four-eyes (HK-OPS-003).
- [ ] Forwarder = disabled; cross-chain roles not granted; unused variants not deployed (HK-INT-002, -003).
- [ ] Key ceremony complete; multisigs and timelock deployed and tested (HK-GOV-005).

**At deployment**

- [ ] Deploy Standalone; verify source on the public verifier.
- [ ] Grant operational roles to their designated holders (§8.2), then move `DEFAULT_ADMIN_ROLE` to the governance multisig/timelock and revoke it from the deployer (two-step) (HK-GOV-004).
- [ ] Enable the allowlist before the first mint (HK-TRF-009).
- [ ] Register documents (HK-DOC-001).
- [ ] Indexer and monitoring live before the first mint (HK-OBS-001..003).

**Operations (runbooks)**

| Runbook | Trigger | Key steps |
|---|---|---|
| RB-01 Deployment | New product / class | Checklist above |
| RB-02 Role rotation | Staff change, key rotation, suspected compromise | Grant new → verify → revoke old → reconcile |
| RB-03 Pause / suspension | Incident, dealing suspension, reconciliation break | Emergency pause → notify SFC and investors as required (26EC23 ¶22) → resolve → governance unpause |
| RB-04 Freeze / partial freeze | AML alert, court order, pledge | Legal basis → approval → on-chain action with reference → record |
| RB-05 Recovery | Lost or compromised key | Freeze → re-KYC → approval → forced transfer or burn-and-re-issue → record |
| RB-06 Migration | Chain issue, version change | Consultation (HK-UPG-005) → pause → record date → redeploy → re-issue → deactivate old |
| RB-07 Deactivation | Maturity, termination | Burn outstanding → flags → pause → deactivate → archive |
| RB-08 Chain fork / outage | Network event | Canonical-chain decision → freeze register updates → reconcile |
| RB-09 Key compromise | Alert | Pause → rotate → assess forced actions → disclose |

---

## 14. Decisions and open questions

| ID | Owner | Question | Default proposal | Blocking? |
|---|---|---|---|---|
| D-LEG-01 | Legal | What is the legal classification of each product (security, CIS, VA, non-SFO product)? Which offer route applies? | Per product | Yes |
| D-LEG-02 | Legal | Is the on-chain ledger the register of title, or a secondary record? Which event extinguishes rights on redemption? | Off-chain register is the golden source | Yes |
| D-LEG-03 | Legal | What legal basis supports forced transfer and recovery (terms, court order, statute), and what due process applies? | Enabled only with an explicit terms clause | Yes, for HK-ENF-003 |
| D-LEG-04 | Legal | Is an on-chain address, or a hash, personal data under the PDPO in this design? | Treat as possibly personal data; use opaque references | No |
| D-LEG-05 | Legal | What notice period applies to upgrades and material changes, toward the SFC and investors? | Sets the timelock delay | If upgradeable |
| D-CMP-01 | Compliance | Which eligibility criteria map to allowlist classes? Are per-class contracts required? | One contract per class | No |
| D-CMP-02 | Compliance | Is P2P transfer between investors permitted for each class? | Not permitted unless terms allow | Yes, for P2 |
| D-CMP-03 | Compliance | What is the reconciliation frequency, and the tolerance for breaks? | Daily + cut-off; zero tolerance | No |
| D-PRD-01 | Product | Which asset profile (§3.2) and scenario (§3.1) applies? | — | Yes |
| D-PRD-02 | Product | Decimals and minimum unit? | Per terms | Yes |
| D-PRD-03 | Product | Are snapshots or distributions needed on-chain? | No (off-chain) | No |
| D-PRD-04 | Product / Eng | Must pause also stop issuer mint and burn? CMTAT does not. | Accept the CMTAT behaviour; document it | No |
| D-CUS-01 | Custody | Holding model: direct, custodian, nominee or omnibus? | Distributor nominee (precedent D-06) | Yes |
| D-CUS-02 | Custody | Who holds the admin, emergency and operational keys, and with what thresholds? | §8.2 | Yes |
| D-ENG-01 | Engineering | Immutable or upgradeable? | Immutable (HK-UPG-002) | Yes |
| D-ENG-02 | Engineering | Allowlist variant (P1) or RuleEngine (P2)? | P1 unless HK-TRF-005 P2P blocking or caps are needed | Yes |
| D-ENG-03 | Engineering | Which network: public-permissionless, public-permissioned or private? | Public EVM + permissioned token (precedent D-06), subject to HK-PRV-004 | Yes |
| D-ENG-04 | Engineering | Fork CMTAT to remove "admin has all roles", using the v3.3.0 `_authorize*` hooks? | No fork; mitigate with governance (a fork increases audit scope) | No |
| D-ENG-05 | Engineering | Implement a supply cap, as a rule or an extension? | Yes for fixed-size profiles | Per profile |
| D-ENG-06 | Engineering | Is DvP in scope, and against which cash token? | Out of scope for P1 | No |
| D-ENG-07 | Engineering | v3.3.0 (unaudited, more fixes) or v3.0.0 (audited)? | v3.3.0 + new audit; fallback v3.0.0 | Yes |
| D-ENG-08 | Engineering | Does `batchTransfer` apply the full validation, including the allowlist? Does `forwarder = address(0)` fully disable ERC-2771? | Verify in audit | Yes |

---

## 15. Research gaps and confidence

| Area | Confidence | Basis | Gaps |
|---|---|---|---|
| SFC circular status and paragraphs (23EC52, 26EC22, 26EC23, 26EC31, 25EC57, 26EC26) | **High** | Each PDF read via the SFC e-Distribution API | The human-facing URLs render client-side; paragraph quotes should be re-checked against the published PDF before formal citation |
| HKMA guidance (custody 2026, DLT 2024, tokenised products 2024) | High / Medium | PDFs from BRDR | Current status of 20240220-10 confirmed only indirectly |
| Statutes (SFO, AMLO, Cap. 656, PDPO) | **Low** | Cross-references in circulars only | Verbatim statutory text not retrieved |
| Government bond precedents | High | HKMA / info.gov.hk releases | e-HKD / e-CNY settlement mechanics (D-03); banks providing tokenised deposits (D-04) |
| HSBC Gold Token | Medium–High | HSBC release, product page | KFS / T&C fetch failed; some facts from search snippets |
| ChinaAMC / CMTAT-lineage finding | **High (on-chain), Medium (attribution)** | Sourcify exact match and RPC calls, re-verified for this document; prospectus describes Libeara on Ethereum | Issuer does not name the addresses or CMTAT; class-to-address mapping inferred from `name()` |
| Other tokenised MMFs (BlackRock, Bosera, Harvest, others) | Low–Medium | Mixed primary and secondary | No SFC tokenised-product register found; Harvest conflicting |
| CMTAT v3.0.0 / v3.3.0 code facts | **High** | Source read at pinned tags | Halborn report date format ambiguous; RuleEngine conditional-transfer rules and IncomeVault conformance not verified |
| CMTAT framework spec | High | June 2026 PDF from cmta.ch | Swiss share and debt tokenisation standards not reviewed |
| ERC-7943, ERC-7551, ERC-8343 status | Low | Repository references only | EIP status pages not checked |
| Confidential-token alternatives (CMTAT-Confidential, private-CMTAT-aztec, CMTAT-Canton, available locally) | Not assessed | — | Out of scope; relevant to HK-PRV-004 |

---

## 16. Sources and bibliography

All sources were accessed on **2026-11-18** unless stated. For SFC circulars, the gateway URL is the canonical page and the `openFile` URL returns the PDF.

### Hong Kong regulatory

1. SFC, *Circular on intermediaries engaging in tokenised securities-related activities*, 23EC52, 2 Nov 2023. Page: https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52 · PDF: https://apps.sfc.hk/edistributionWeb/api/circular/openFile?lang=EN&refNo=23EC52 · Appendix: https://apps.sfc.hk/edistributionWeb/api/circular/openAppendix?lang=EN&refNo=23EC52&appendix=0
2. SFC, *Circular on tokenisation of SFC-authorised investment products*, 23EC53, 2 Nov 2023 (superseded): https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC53
3. SFC, *Circular on tokenisation of SFC-authorised investment products* (revised 20 Apr 2026), 26EC22: https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22 · PDF: https://apps.sfc.hk/edistributionWeb/api/circular/openFile?lang=EN&refNo=26EC22
4. SFC, *Circular on secondary trading of tokenised SFC-authorised investment products*, 26EC23, 20 Apr 2026: https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC23
5. SFC press release 26PR59, 20 Apr 2026: https://apps.sfc.hk/edistributionWeb/gateway/EN/news-and-announcements/news/doc?refNo=26PR59
6. SFC press release 26PR174, 26 Oct 2026: https://apps.sfc.hk/edistributionWeb/gateway/EN/news-and-announcements/news/doc?refNo=26PR174
7. SFC & HKMA, *Joint circular on intermediaries' virtual asset-related activities*, 23EC67, 22 Dec 2023: https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC67 · Supplemental, 25EC50, 30 Sep 2025: https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=25EC50
8. SFC, *Circular on SFC-authorised funds with exposure to virtual assets* (revised 27 May 2026), 26EC31: https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC31
9. SFC, *Circular on expansion of products and services of VATPs*, 25EC57, 3 Nov 2025: https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=25EC57
10. SFC, *Circular on provision of Relevant Stablecoin service*, 26EC26, 27 May 2026: https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC26
11. SFC, *ASPIRe roadmap*, 19 Feb 2025: https://www.sfc.hk/-/media/EN/files/ER/ASPIRe/ASPIRe-roadmap-for-Hong-Kongs-virtual-asset-market-Eng.pdf
12. SFC Annual Report 2025-26 (technology chapter): https://www.sfc.hk/-/media/EN/files/COM/Annual-Report/2025-26/10_Leading-financial-market-transformation-through-technology-and-ESG_ENG.pdf
13. SFC Annual Report 2023-24 highlights (brief reference): https://www.sfc.hk/-/media/EN/files/COM/Annual-Report/2023-24/06_Highlights.pdf
14. SFC press release 24PR140 (Ensemble Sandbox), 28 Aug 2024: https://apps.sfc.hk/edistributionWeb/api/news/list-content?lang=EN&refNo=24PR140
15. HKMA, *Sale and distribution of tokenised products*, 20 Feb 2024: https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20240220-10-EN/20240220-10-EN.pdf
16. HKMA, *Updated Guidance on Provision of Custodial Services for Digital Assets*, 27 May 2026: https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20260527-6-EN/20260527-6-EN.pdf · Annex: https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20260527-7-EN/20260527-7-EN.pdf
17. HKMA, *Risk management considerations related to the use of DLT*, 16 Apr 2024 (BRDR 20240416-1-EN / -2-EN): https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20240416-1-EN/20240416-1-EN.pdf
18. HKSAR Government, *Second Policy Statement on Development of Digital Assets* (LEAP), 26 Jun 2025: https://www.info.gov.hk/gia/general/202506/26/P2025062600269.htm
19. LegCo LCQ10, 30 Jul 2025: https://www.info.gov.hk/gia/general/202507/30/P2025073000312.htm
20. LegCo LCQ1, 4 Nov 2026: https://www.info.gov.hk/gia/general/202611/04/P2026110400341.htm
21. HKMA, *Project Ensemble* (7 Mar 2024): https://www.hkma.gov.hk/eng/news-and-media/press-releases/2024/03/20240307-5/ · Sandbox (28 Aug 2024): https://www.hkma.gov.hk/eng/news-and-media/press-releases/2024/08/20240828-3/ · EnsembleTX (13 Nov 2025): https://www.hkma.gov.hk/eng/news-and-media/press-releases/2025/11/20251113-3/ · 24/7 CeBM (2 Nov 2026): https://www.hkma.gov.hk/eng/news-and-media/press-releases/2026/11/20261102-5/
22. HKMA Quarterly Bulletin, Mar 2025, *The Hong Kong Bond Market in 2024* (Box 2): https://www.hkma.gov.hk/media/eng/publication-and-research/quarterly-bulletin/qb202503/fa1.pdf
23. HKMA EvergreenHub (Digital Bond Knowledge Repository): https://www.hkma.gov.hk/eng/key-functions/international-financial-centre/bond-market-development/digital-bond-knowledge-repository/

### Hong Kong precedents

24. HKMA, tokenised green bond, 16 Feb 2023: https://www.hkma.gov.hk/eng/news-and-media/press-releases/2023/02/20230216-3/
25. HKMA, multi-currency digital green bonds, 7 Feb 2024: https://www.hkma.gov.hk/eng/news-and-media/press-releases/2024/02/20240207-6
26. HKMA, digital green bonds, 11 Nov 2025: https://www.hkma.gov.hk/eng/news-and-media/press-releases/2025/11/20251111-6/
27. HKMA, digital green bonds, 29 Sep 2026: https://www.hkma.gov.hk/eng/news-and-media/press-releases/2026/09/20260929-6/
28. HSBC, *Introducing HSBC Gold Token*, 27 Mar 2024: https://www.about.hsbc.com.hk/-/media/hong-kong/en/news-and-media/240412-introducing-hsbc-gold-token-en.pdf · Product page: https://www.hsbc.com.hk/investments/products/gold-token/
29. OSL, ChinaAMC HKD Digital MMF distribution, 28 Feb 2025: https://www.osl.com/hk-en/press-release/osl-distribute-apac-first-retail-tokenised-money-market-hong-kong
30. Standard Chartered, ChinaAMC tokenised MMF, 13 Feb 2025: https://av.sc.com/hk/content/docs/hk-stanchart-supports-chinaamc-to-launch-first-tokenised-money-market-fund-en.pdf
31. ChinaAMC Digital OFC prospectus (26 Oct 2026), Schedule 6: https://www.chinaamc.com.hk/jeecg-boot/sys/common/static/temp/E-Prospectus-ChinaAMCDigitalOFC-EN_1792964983455.pdf
32. HashKey / Bosera tokenised MMF ETF, 28 Mar 2025: https://group.hashkey.com/en/hashkey-group-and-bosera-launch-worlds-first-tokenised-money-market-etf/
33. BlackRock HKD Digital Liquidity Fund: https://www.blackrock.com/hk/en/investment-ideas/hkd-digital-liquidity-fund
34. UBS tokenised warrant, 7 Feb 2024: https://www.ubs.com/global/en/media/display-page-ndp/en-20240207-tokenized-warrant.html
35. Sourcify verification of `0x37686928DDf77BE20fc4199f03f0638d90D9907E` (chain 1), `CMTAT_PROXY`, exact match: https://sourcify.dev/server/v2/contract/1/0x37686928ddf77be20fc4199f03f0638d90d9907e

### Standards and code

36. EIP-20 Token Standard (Final): https://eips.ethereum.org/EIPS/eip-20
37. RFC 2119: https://www.rfc-editor.org/rfc/rfc2119.html · RFC 8174: https://www.rfc-editor.org/rfc/rfc8174.html
38. CMTA, *CMTAT Framework: Blockchain agnostic functional specifications*, June 2026: https://cmta.ch/content/8cad806da33b5cd9a43849f6d0bafe5f/cmtat-framework-functional-specifications-june-2026.pdf · Sep 2025 edition: https://cmta.ch/content/cc34d91eddc448b66ab4c1cfe93b1138/cmtat-framework-functional-specifications-september-2025.pdf · Standard page: https://cmta.ch/standards/cmta-token-cmtat
39. CMTAT repository: https://github.com/CMTA/CMTAT · Releases: https://github.com/CMTA/CMTAT/releases · v3.0.0: https://github.com/CMTA/CMTAT/tree/v3.0.0 · v3.3.0: https://github.com/CMTA/CMTAT/tree/v3.3.0 · CHANGELOG at v3.3.0: https://github.com/CMTA/CMTAT/blob/v3.3.0/CHANGELOG.md · Documentation: https://github.com/CMTA/CMTAT/blob/v3.3.0/doc/README.md
40. Halborn, *CMTAT Smart Contract Security Assessment* (v3.0.0): `doc/audits/Halborn-CMTATv3.0.0-2025/Taurus_CMTAT_Smart_Contract_Security_Assessment_Report_Halborn.pdf` at tag v3.0.0
41. CMTA RuleEngine (v3.0.0-rc7), Rules (v0.7.0), DocumentEngine (v0.4.0), SnapshotEngine (v0.5.0), DebtEngine (v0.3.0), IncomeVault (v2.0.0-rc0), CMTAT-Factory (v0.5.0): https://github.com/CMTA (local checkouts under `cmtat-analysis/EVM/`)

---

## 17. Summary of key architectural decisions

1. **The base token is generic and small; behaviour varies by profile.** A permissioned ERC-20 with role-gated mint and burn, freeze and partial freeze, pause, deactivation, allowlist and document references. Snapshots, debt data, rule engines, DvP and distributions are profile-specific modules, never defaults.
2. **CMTAT is a suitable foundation.** It maps directly onto the controls the SFC and HKMA name, and a CMTAT-lineage contract is already used by SFC-authorised tokenised funds on Ethereum. The recommended starting point is the **v3.3.0 allowlist variant, standalone (immutable)**, **subject to an independent audit**. v3.0.0 is the audited fallback.
3. **The off-chain register is the golden source**, with mandatory reconciliation. Eligibility and all personal data stay off-chain; only boolean allowlist entries and opaque references go on-chain.
4. **Immutability over upgradeability by default.** Change happens through consultation, migration and re-issue, consistent with 26EC22 ¶21 and fn 3.
5. **CMTAT's "admin holds all roles" design is mitigated, not forked.** The admin key is a high-threshold multisig behind a timelock. Operational and emergency keys are separate.
6. **Excluded from the initial release:** cross-chain, meta-transactions, permit, ERC-1363, on-chain NAV, on-chain distributions, DvP, and holder self-burn.

**Remaining questions that block implementation** (§14): legal classification and register-of-title designation (D-LEG-01/02); legal basis for forced transfer and recovery (D-LEG-03); holding model and key custody (D-CUS-01/02); network choice (D-ENG-03); allowlist vs RuleEngine (D-ENG-02); v3.3.0-plus-audit vs v3.0.0 (D-ENG-07); and audit confirmation of `batchTransfer` validation and ERC-2771 disablement (D-ENG-08).
