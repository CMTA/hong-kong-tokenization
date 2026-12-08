# Hong Kong Asset Tokenisation — Token Framework Specification

> **Status:** Draft specification v0.1 · **Research date:** 2026-11-18 · **Phase:** specification only (no implementation code)
>
> **Not legal advice.** This document is an engineering and research specification. It does not determine that any asset, issuer, intermediary, token or offering is lawful, compliant or SFC/HKMA-authorised. Every legal or regulatory conclusion is marked *subject to counsel* and must be confirmed by Hong Kong counsel and compliance before use.
>
> **Not engineering advice either.** The architecture, profile, version and role recommendations are a best-effort engineering proposal based on public sources and the code at the pinned versions, as of the research date. They come with **no guarantee** of correctness, completeness, security or fitness for a particular product. They do not replace an independent security audit, a design review by the team that will operate the token, or testing on the target network. CMTAT v3.3.0, the RuleEngine and the Rules referred to here have **not** been independently audited. Anyone using this document remains responsible for their own technical decisions.

## Summary

The main points of the document in one page. Each point names the section that gives the detail and the sources.

- **Goal.** A specification for a token framework to tokenise assets in Hong Kong: fund units, securities, physical-asset interests and receivables. It separates what Hong Kong regulators require (provenance A) from engineering interpretation (B) and practice (C), in uniquely numbered, testable requirements (§6–§7).
- **What the regulators require of the token is short** (§2.1, §4): registered form for authorised products; a **permissioned token** on public-permissionless networks ([26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶13); whitelisting and administrative controls such as mint and burn, transfer restrictions and reversals ([23EC52](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52) ¶31, [23EC52 App. A](https://apps.sfc.hk/edistributionWeb/api/circular/openAppendix?lang=EN&refNo=23EC52&appendix=0)); an audited smart contract; ownership records; a continuity plan, including chain migration; data privacy and disclosure.
- **Hong Kong precedents exist on public chains.** The SFC-authorised ChinaAMC tokenised money market funds run on Ethereum mainnet as permissioned tokens built on a modified CMTAT v2.x fork (§5). Government digital bonds and the HSBC Gold Token run on private platforms.
- **The CMTAT standard is a sound base on any ledger.** Every mandatory function of the chain-agnostic CMTAT standard serves a Hong Kong requirement, and none conflicts with one. On public-permissionless networks Hong Kong requires a permissioned token, so this specification makes the whitelist and access control mandatory. It also adds the controls around the functions: approvals, change control, events, reconciliation, redemption and migration (§8, Part A).
- **Recommended EVM configuration (HK-P1).** CMTAT v3.3.0 `CMTATStandardStandalone` (immutable) with the Rules v0.7.0 `RuleWhitelist` rule as its rule engine. A RuleEngine with several rules (P2) replaces the single rule when yes/no eligibility is not enough, for example for a supply cap or venue-only transfers (§2.2, §10).
- **The off-chain register is the golden source.** Eligibility and all personal data stay off-chain; the chain holds only yes/no whitelist entries and opaque references, reconciled daily and at each cut-off (§9).
- **Keys follow impact.** The token and rule admins sit on a high-threshold multisig, or an MPC or HSM quorum key, behind a timelock, since the CMTAT admin implicitly holds every role. Pause and freeze sit on fast keys, minter and burner on separate keys, and unused roles (cross-chain, self-burn) are never granted (§8.8).
- **Audit status decides the version.** Only CMTAT v3.0.0 has an independent audit. v3.3.0, the RuleEngine and the Rules are unaudited at the pinned commits, so P1 is conditional on an audit of the exact commits and configuration (§2.1, §10.1, §15). Halborn is auditing the latest versions of the RuleEngine and the Rules in December 2026, and CMTA plans an audited release for February 2027; the report is not yet published. Once it is out, P1 and P2 should move to the audited RuleEngine and Rules release.
- **CMTAT could do more for Hong Kong products** (§8.9). The main proposal is NAV data with explicit valuation time, precision, source and corrections, designed from the Hong Kong requirements rather than from an existing fork. On EVM it comes in two forms: an integrated module in a new deployment variant (`CMTATStandaloneNAV`) and an external engine (`CMTATStandaloneNAVEngine`). Others: a pause that can also stop issuance, a separate unpause role, an option to drop the admin's implicit roles, a two-step admin hand-over and a native supply cap.
- **Still open before implementation** (§14): the legal classification and register of title, the legal basis for forced transfer and recovery, the holding model and key custody, the network choice, a single whitelist rule versus a RuleEngine, and v3.3.0 with an audit versus v3.0.0.

## Main documents used

The documents the specification rests on, what each one is, and what the specification takes from it. The full list, with status and paragraph references, is in the regulatory register (§4) and the bibliography (§16).

**Hong Kong regulation**

| Document | What it is | What this specification takes from it | Used in |
|---|---|---|---|
| SFC circular [23EC52](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52) (2 Nov 2023) and its [Appendix](https://apps.sfc.hk/edistributionWeb/api/circular/openAppendix?lang=EN&refNo=23EC52&appendix=0) | The SFC's rules for licensed intermediaries dealing in, advising on or managing tokenised securities. Current. | The token-level controls the SFC names: transfer restrictions or whitelisting (¶31), administrative controls, an audit showing the contract is free of vulnerabilities "with a high level of confidence" (App. A (b)(i)), reconciliation of records (App. A (c)(iii)) and a chain-migration plan (App. A (d)). | §2, §7, §11, §13 |
| SFC circular [26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) (revised 20 Apr 2026) | The SFC's rules for tokenising SFC-authorised investment products, such as funds. It replaced the 2023 circular [23EC53](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC53). | Registered form only, a **permissioned token** on public-permissionless networks (¶13), the product provider's responsibility for ownership records (¶10–11), burn and re-issue (fn 3), and prior consultation on material changes (¶21). | §2, §7, §9, §10 |
| SFC circular [26EC23](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC23) (20 Apr 2026) | The SFC's rules for secondary trading of tokenised authorised products on licensed trading platforms. | Venue transfers, market makers, iNAV and suspension duties, which drive the secondary-trading profile and the venue rule of P2. | §3, §7, §10 |
| SFC circulars [25EC57](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=25EC57), [26EC31](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC31) and [26EC26](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC26) | Trading-platform products and custody, funds with virtual-asset exposure, and licensed stablecoins. | Whitelisting of client wallet addresses as a custody safeguard (25EC57 ¶13), key management (26EC31 ¶21(c)) and the regulated cash leg (26EC26). | §7, §9 |
| HKMA [Sale and distribution of tokenised products](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20240220-10-EN/20240220-10-EN.pdf) (20 Feb 2024) | HKMA guidance for banks that sell tokenised products not regulated under the SFO, such as tokenised precious metal. | The same administrative controls in the HKMA's words: restrictions on transfer, minting and burning, transaction reversals and redemption procedures, plus audits and disclosures. | §3, §7 |
| HKMA [custody guidance](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20260527-6-EN/20260527-6-EN.pdf) and [Annex](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20260527-7-EN/20260527-7-EN.pdf) (27 May 2026) | HKMA guidance for banks that hold digital assets for clients. | Permissioned tokens that allow recovery of lost assets (¶9), cold-wallet whitelist controls (¶10) and key management (¶11(a)). | §7, §8.8, §13 |
| HKMA [DLT risk management](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20240416-1-EN/20240416-1-EN.pdf) and [Annex](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20240416-2-EN/20240416-2-EN.pdf) (16 Apr 2024) | Non-binding HKMA guidance on the use of distributed ledgers by banks. | Audit before deployment, backward compatibility and data migration on upgrades, and a preference for widely accepted standards. | §7, §10, §12 |

**Market precedent**

| Document | What it is | What this specification takes from it | Used in |
|---|---|---|---|
| [ChinaAMC Digital OFC prospectus](https://www.chinaamc.com.hk/jeecg-boot/sys/common/static/temp/E-Prospectus-ChinaAMCDigitalOFC-EN_1792964983455.pdf) (26 Oct 2026), Schedule 6 | The offering document of the SFC-authorised tokenised money market funds on Ethereum. | The operating model of a live Hong Kong product: the roles (Standard Chartered/Libeara as tokenisation agent), Ethereum as the ledger, the transfer model, distributor nominee holdings, and the off-chain register that prevails over the chain. | §5, §9 |
| [Sourcify verification](https://sourcify.dev/server/v2/contract/1/0x37686928ddf77be20fc4199f03f0638d90d9907e) of the ChinaAMC token implementation | The verified source code of the deployed contract on Ethereum mainnet. | Evidence that the product uses a modified CMTAT v2.x fork, which supports CMTAT as a base. | §5 |

**CMTA standard and code**

| Document | What it is | What this specification takes from it | Used in |
|---|---|---|---|
| CMTA, *CMTAT Framework: Blockchain agnostic functional specifications* (June 2026) | The chain-agnostic CMTAT standard: 14 mandatory functions and optional modules. | The baseline for the chain-agnostic comparison (Part A of §8). | §8 |
| CMTA, *CMTAT Equivalency Assessment Criteria* (template v0.4.0) | CMTA's template for checking an implementation on any ledger against the standard. | The criterion numbers in Part A, and the layer vocabulary (ledger, contract, off-chain). | §8 |
| CMTAT v3.0.0 and v3.3.0, Rules v0.7.0, RuleEngine v3.0.0-rc7 (`submodule/cmtat-analysis`) | The EVM implementation of CMTAT and its transfer rules, including `RuleWhitelist`. | The EVM analysis (Part B of §8), the role map and the recommended configuration. | §8, §10, §13 |

---

## Table of contents

The document moves from context to requirements to design. §1–§5 set the frame, the regulatory sources and the market precedents. §6–§7 state the requirements. §8 compares them with the CMTAT standard (Part A) and the CMTAT EVM code (Part B). §9–§10 turn them into an architecture and profiles. §11–§17 cover risks, tests, operations, open decisions, confidence, sources and a final summary. A reader in a hurry can read the Summary above, then §2 and §17.

1. [Purpose, scope, non-goals, assumptions and terminology](#1-purpose-scope-non-goals-assumptions-and-terminology)
2. [Executive summary and recommended architecture](#2-executive-summary-and-recommended-architecture)
3. [Asset and Hong Kong regulatory scenario profiles](#3-asset-and-hong-kong-regulatory-scenario-profiles)
4. [Regulatory reference register](#4-regulatory-reference-register)
5. [Hong Kong product / deployment precedent register](#5-hong-kong-product--deployment-precedent-register)
6. [Normative language (RFC 2119 / RFC 8174)](#6-normative-language-rfc-2119--rfc-8174)
7. [Requirements catalogue](#7-requirements-catalogue)
8. [Comparison with the CMTAT standard and analysis of the CMTAT EVM implementation](#8-comparison-with-the-cmtat-standard-and-analysis-of-the-cmtat-evm-implementation)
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

This section sets the frame for the rest of the document: what it is for, what it covers and leaves out, the assumptions it rests on, the vocabulary used in the tables, and how tokenisation in Hong Kong differs from tokenisation in Switzerland, where CMTA and CMTAT come from.

### 1.1 Purpose

Why this specification exists and what it delivers. Use it to judge whether material in a later section belongs in the document.

Define a **high-level but precise specification** for a token smart contract framework used to tokenise assets in Hong Kong. It compares the requirements with the chain-agnostic CMTA Token (CMTAT) standard, then with [ERC-20](https://eips.ethereum.org/EIPS/eip-20) and the CMTAT EVM implementation, which is the basis of the recommended configuration. The specification:

- separates **regulatory source requirements** from **engineering interpretations**;
- defines an **asset-neutral base token** plus **configurable profiles/modules** for asset-specific behaviour;
- gives uniquely identified, testable requirements (`HK-<AREA>-NNN`);
- compares [ERC-20](https://eips.ethereum.org/EIPS/eip-20), the CMTAT framework specification, CMTAT **v3.0.0** and CMTAT **v3.3.0** feature by feature, pinned to tags, together with the CMTA Rules **v0.7.0** and RuleEngine **v3.0.0-rc7**.

### 1.2 Scope

The table draws the boundary of this phase. Items in the right-hand column are not rejected: each one needs its own analysis before it can be added.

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

Things a reader might expect from a "Hong Kong token specification" that this document deliberately does not claim or impose.

- This is **not** a single "Hong Kong compliant token". No such certification exists in the sources reviewed. Compliance is a property of the **product, the offering, the intermediaries and the operating model**, not of bytecode.
- It does **not** assert that any existing Hong Kong product uses a specific standard, except where on-chain or documentary evidence is cited (§5).
- It does **not** make upgradeability, forced transfer or on-chain snapshots mandatory by default.

### 1.4 Assumptions

Each assumption is a premise the requirements depend on. The right-hand column says what changes if the premise is false for a given product, so check these first when applying the specification to a new case.

| ID | Assumption | Consequence if wrong |
|---|---|---|
| ASM-01 | The token represents an interest **in registered form**; the authoritative register of ownership is held by the product provider / registrar / transfer agent off-chain, or the on-chain ledger is designated as register by the legal documents. | Bearer designs need a different custody and AML model ([23EC52](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52) ¶10, Appendix B). |
| ASM-02 | The target ledger is an EVM chain: public-permissionless (e.g. Ethereum mainnet or an L2), public-permissioned, or private-permissioned. | On a non-EVM ledger, use Part A of §8 and §8.4; the EVM analysis (Part B) does not apply. CMTAT's non-EVM ports are not evaluated. |
| ASM-03 | Holder eligibility (KYC/AML, investor type, jurisdiction) is determined **off-chain** by a regulated party. | On-chain identity designs (e.g. ONCHAINID / [ERC-3643](https://eips.ethereum.org/EIPS/eip-3643) identity registry) require a separate privacy assessment. |
| ASM-04 | Cash settlement happens off-chain or through a separate cash-token system (licensed stablecoin, tokenised deposit, tokenised central-bank money). | An integrated DvP module would enter scope and require its own threat model. |
| ASM-05 | Distribution to investors is carried out by SFC-licensed corporations or registered institutions ([26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶18). | Direct-to-retail issuance raises licensing questions (subject to counsel). |
| ASM-06 | Research date is 2026-11-18; regulatory and code status may change after that date. | Re-verify §4, §5 and §8 before reliance. |

### 1.5 Terminology

Abbreviations and labels used throughout. The scenario codes (TS, AUTH, PHYS, …) appear in the *Applies* columns, and the provenance letters A–D appear on every requirement.

| Term | Meaning in this document |
|---|---|
| **TS** | Tokenised securities: "securities" under SFO Sch. 1 Pt 1 s.1 that use DLT in their lifecycle ([23EC52](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52) ¶5). |
| **AUTH** | SFC-authorised investment products (e.g. funds) offered to the public, tokenised ([26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22)). |
| **PHYS** | Tokens representing interests in physical assets (e.g. gold). |
| **RCV** | Contractual claims, receivables, revenue or profit-sharing rights. |
| **WHS** | Wholesale / private placement / professional-investor (PI) only offering. |
| **RTL** | Retail (public) offering. |
| **Register** | The legally authoritative record of ownership. |
| **Golden source** | The record that prevails when on-chain and off-chain records conflict. |
| **Eligible address** | An address that the eligibility service has attested to be allowed to hold the token. |
| **Provenance A / B / C / D** | A = explicit regulatory or standard source requirement; B = technical control *inferred* to mitigate a regulatory/operational risk; C = recommended engineering practice; D = open question for counsel/compliance. |
| **v3.0.0 / v3.3.0** | CMTAT Solidity releases at tags `v3.0.0` (commit `69eecc97`, 2025-08-28) and `v3.3.0` (commit `08b4fd02`, 2026-11-04). |
| **CMTAT standard (CMTAT spec)** | *CMTAT Framework: Blockchain agnostic functional specifications*, CMTA, June 2026 edition: the chain-agnostic functional specification, as opposed to any implementation of it. Part A of §8 compares against it. |
| **VATP** | SFC-licensed virtual asset trading platform. |
| **NAV / iNAV** | Net asset value per unit / indicative NAV published during trading hours. |
| **AI** | Authorized institution: a bank or deposit-taking company supervised by the HKMA. |
| **KFS** | Key facts statement of an SFC-authorised product. |
| **OFC** | Open-ended fund company (ChinaAMC Digital OFC). |
| **DvP** | Delivery versus payment: the token and the cash move together or not at all. |
| **CeBM** | Central-bank money. |
| **CMU** | Central Moneymarkets Unit, the HKMA's securities settlement system. |
| **SFO, AMLO, C(WUMP)O, PDPO** | Securities and Futures Ordinance (Cap. 571); Anti-Money Laundering and Counter-Terrorist Financing Ordinance (Cap. 615); Companies (Winding Up and Miscellaneous Provisions) Ordinance (Cap. 32); Personal Data (Privacy) Ordinance (Cap. 486). |
| **UT Code** | SFC Code on Unit Trusts and Mutual Funds. |
| **IPD, SOM** | SFC Investment Products Division; SFC Supervision of Markets Division. |
| **A-derived** | A requirement whose control is named by a regulatory source, but whose exact form (role, event, threshold) is this specification's choice. |
| **Multisig, quorum key** | Two ways to put a role under M-of-N approval. An **on-chain multisig** is a wallet contract (on EVM, for example Safe) that checks the M signatures on the ledger. A **quorum key** is an ordinary account whose single key is controlled off-chain by an M-of-N policy: either split by MPC so the full key never exists, or held in an HSM that signs only after a quorum of approvers agrees. Where this document recommends a multisig, a quorum key is the alternative. Hong Kong sources accept both for custody, except that a cold wallet should not be a smart contract on a public blockchain (§8.8). |
| **MPC, HSM** | Multi-party computation (here, threshold signing: several parties each hold a key share and sign together); hardware security module. |
| **BCP** | Business continuity plan (with DR, disaster recovery). Not to be confused with **BCP 14**, the IETF document that defines the RFC 2119 keywords (§6). |
| **EQA** | *CMTAT Equivalency Assessment Criteria*: CMTA's template for checking an implementation on any ledger against the standard (61 numbered criteria). |
| **Rule, `RuleWhitelist`, RuleEngine** | On EVM, a rule is a contract the token calls on every movement of value to accept or reject it. `RuleWhitelist` (CMTA Rules v0.7.0) accepts only listed addresses. A RuleEngine combines several rules. The token holds one address in its rule-engine slot: a single rule (P1) or a RuleEngine (P2). |
| **EVM binding** | A requirement tied to an EVM standard ([ERC-20](https://eips.ethereum.org/EIPS/eip-20), [ERC-165](https://eips.ethereum.org/EIPS/eip-165), [ERC-2771](https://eips.ethereum.org/EIPS/eip-2771), proxies). It needs an equivalent on another ledger (§8.4). |

### 1.6 Differences from tokenisation in Switzerland

CMTA is a Swiss association, and CMTAT was first designed for Swiss law. A reader who knows CMTAT may assume Swiss conditions. This subsection lists the differences that change the design, as context only: it sets no requirement, and every legal statement is *subject to counsel*. The Swiss column cites the consolidated Swiss acts (the German text is authoritative; the English versions are unofficial translations) and the CMTA standards.

**The main difference: in Switzerland the token can be the security; in Hong Kong it mirrors a register kept off-chain.** Since 1 Feb 2021, Swiss law lets the parties agree that a right exists in a ledger and "may be exercised and transferred to others only via this securities ledger" ([CO](https://www.fedlex.admin.ch/eli/cc/27/317_321_377/en) Art. 973d para. 1). No equivalent statute was found in the Hong Kong sources reviewed. There, the product provider keeps the ownership records ([26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶10–11), and the register prevails over the chain in the ChinaAMC precedent (D-06). That is why this specification keeps the off-chain register as the golden source (§9.2) and puts reconciliation at the centre of operations (§9.3).

| Topic | Switzerland | Hong Kong |
|---|---|---|
| Legal basis | A statute: ledger-based securities, [CO](https://www.fedlex.admin.ch/eli/cc/27/317_321_377/en) Art. 973d–973i | Supervisory circulars on top of existing law ([23EC52](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52), [26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22)); no tokenisation statute found |
| Register of title | The ledger, through the registration agreement. For shares, a share register is still kept ([CO](https://www.fedlex.admin.ch/eli/cc/27/317_321_377/en) Art. 686; [CMTA equity standard](https://cmta.ch/content/bad08d0c80bfa0cf1d5c84cae7fa8d59/cmta-standard-for-the-tokenization-of-equity-securities-en.pdf) Requirement 18) | The off-chain register of the product provider ([26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶10–11); the ledger only if the documents say so (D-LEG-02) |
| Requirements on the ledger | Set by statute: creditors, "but not the obligor", control the rights; integrity protected; terms recorded; holders can check their own entries ([CO](https://www.fedlex.admin.ch/eli/cc/27/317_321_377/en) Art. 973d para. 2) | A permissioned token on public-permissionless networks ([26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶13) and an audit "with a high level of confidence" ([23EC52 App. A](https://apps.sfc.hk/edistributionWeb/api/circular/openAppendix?lang=EN&refNo=23EC52&appendix=0) (b)(i)) |
| Issuer powers | Limited by "not the obligor". A lost key goes through court cancellation, which the terms may simplify ([CO](https://www.fedlex.admin.ch/eli/cc/27/317_321_377/en) Art. 973h). The smart contract must still let the issuer comply with court orders ([CMTA equity standard](https://cmta.ch/content/bad08d0c80bfa0cf1d5c84cae7fa8d59/cmta-standard-for-the-tokenization-of-equity-securities-en.pdf) §3.3.3) | Administrative controls are expected: transfer restrictions, mint and burn, transaction reversals, redemption ([23EC52 App. A](https://apps.sfc.hk/edistributionWeb/api/circular/openAppendix?lang=EN&refNo=23EC52&appendix=0) (b)(iv) note). The legal basis for forced transfer is an open question (D-LEG-03) |
| Transfer restrictions | Debt: contractual restrictions allowed if the smart contract enforces them ([CMTA debt standard](https://cmta.ch/content/bc1df51db0a9b72e2b9428c0930ee2a3/cmta-standard-for-the-tokenization-of-debt-instruments-using-distributed-ledger-technology-may-2025.pdf) Requirement 21). Shares: restrictions needing board approval are excluded by the [CMTA equity standard](https://cmta.ch/content/bad08d0c80bfa0cf1d5c84cae7fa8d59/cmta-standard-for-the-tokenization-of-equity-securities-en.pdf) of 12 Sep 2024 (§3.1.4), which predates the conditional-transfer functions 21–22 of the [June 2026 CMTAT specification](https://cmta.ch/content/8cad806da33b5cd9a43849f6d0bafe5f/cmtat-framework-functional-specifications-june-2026.pdf) | Whitelisting or transfer restrictions are the control the SFC names ([23EC52](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52) ¶31) |
| Good faith and insolvency | Statutory good-faith acquisition ([CO](https://www.fedlex.admin.ch/eli/cc/27/317_321_377/en) Art. 973e para. 3); a holder's earlier transfers stand in its insolvency if recorded within 24 hours (Art. 973f para. 2); crypto-based assets are segregated in a custodian's bankruptcy ([DEBA](https://www.fedlex.admin.ch/eli/cc/11/529_488_529/en) Art. 242a) | Not addressed by a statute in the sources reviewed; custody safeguards for intermediaries ([25EC44](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=25EC44); HKMA custody guidance, R-11) |
| Trading venue | A DLT trading facility may admit private persons and combine trading, custody and settlement ([FinMIA](https://www.fedlex.admin.ch/eli/cc/2015/853/en) Art. 73a–73f); first licence in March 2025 ([FINMA](https://www.finma.ch/en/news/2025/03/20250318-mm-dlt-handelssystem/)) | Licensed virtual-asset trading platforms; secondary trading of tokenised SFC-authorised products ([26EC23](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC23)) |
| Applicable law | The law chosen in the instrument governs its form and transfer ([PILA](https://www.fedlex.admin.ch/eli/cc/1988/1776_1776_1776/en) Art. 145a) | Not covered by this specification |
| Standards | CMTA standards for equity and debt, non-binding, with certification marks; they name CMTAT | None prescribed. The ChinaAMC tokenised products, its digital money market funds (D-06) and its Digital Gold ETF (D-08), run on a modified CMTAT v2.x fork that no issuer document names; the BlackRock HKD Digital Liquidity Fund token (D-09, deployed but with no units on-chain yet) matches the same fork in bytecode (§5) |

**What it changes for a CMTAT-based design.** The same functions are read differently in the two places:

- **Whitelisting and issuer powers** (freeze, forced transfer, burn and re-issue) are the controls Hong Kong expects. Under Swiss law they must fit the rule that creditors, not the issuer, control the rights.
- **The audit and integrity duty** falls on the token in Hong Kong. In Switzerland the statute also asks it of the ledger itself.
- **A Hong Kong token can be migrated** by re-issuing from the off-chain register (§9.5). A Swiss ledger-based security needs the move to another ledger to be provided for in the registration agreement.

### Main Hong Kong references for §1

Hong Kong sources behind the scope, assumptions and terminology.

- [SFC circular 23EC52 (2 Nov 2023), tokenised securities-related activities](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52): ¶5 tokenised securities, ¶6 digital securities, ¶10 bearer-form risk, ¶31 transfer restrictions or whitelisting (§1.6).
- [23EC52 Appendix (Parts A and B)](https://apps.sfc.hk/edistributionWeb/api/circular/openAppendix?lang=EN&refNo=23EC52&appendix=0): Part B custody of bearer-form tokens on public-permissionless networks; Part A (b)(i) audit and (b)(iv) administrative controls (§1.6).
- [SFC circular 26EC22 (revised 20 Apr 2026), tokenisation of SFC-authorised investment products](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22): authorised products and ¶18 licensed distributors; ¶10–11 ownership records and ¶13 permissioned token (§1.6).
- [SFC circular 26EC23 (20 Apr 2026), secondary trading of tokenised SFC-authorised products](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC23) and [SFC circular 25EC44 (15 Aug 2025), custody of virtual assets](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=25EC44): trading venue and custody rows of §1.6.

---

## 2. Executive summary and recommended architecture

A short version of the whole document for decision makers: what the research found, and which configuration is proposed as a starting point.

### 2.1 Key findings

Five findings drive the rest of the specification. They cover the regulatory baseline, how little regulators prescribe about the token itself, what Hong Kong precedents show, how far CMTAT fits, and why audit status decides the version choice.

1. **Regulatory baseline (verified 2026-11-18).**
   - The SFC circular on intermediaries engaging in tokenised securities-related activities (**[23EC52](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52)**, 2 Nov 2023) is **current**.
   - The 2023 product-tokenisation circular (**[23EC53](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC53)**) has been **superseded** by **[26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22)** (revised 20 Apr 2026).
   - Secondary trading of tokenised SFC-authorised products is governed by circular **[26EC23](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC23)** (20 Apr 2026). The circular was announced in press release [26PR59](https://apps.sfc.hk/edistributionWeb/gateway/EN/news-and-announcements/news/doc?refNo=26PR59). The first secondary trading under it, of the ChinaAMC HKD and USD digital money market funds, began on 26 Oct 2026 ([26PR174](https://apps.sfc.hk/edistributionWeb/gateway/EN/news-and-announcements/news/doc?refNo=26PR174)).
2. **What regulators actually ask of the token** (provenance A) is short. Several items come from [23EC52 App. A](https://apps.sfc.hk/edistributionWeb/api/circular/openAppendix?lang=EN&refNo=23EC52&appendix=0), a non-exhaustive list of factors that intermediaries are expected to consider ([23EC52](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52) ¶14), not rules addressed to the token itself:
   - registered (non-bearer) form for authorised products ([26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) fn 2);
   - a **permissioned token** when public-permissionless networks are used ([26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶13);
   - administrative controls ("transfer restrictions, mint-and-burn mechanism, transaction reversals or redemption procedures"; App. A (b)(iv) note);
   - smart-contract integrity with "a high level of confidence", backed by an audit (App. A (b)(i); [26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) fn 5);
   - proper ownership records ([26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶10–11);
   - a business continuity plan, including chain migration (App. A (d));
   - data privacy (App. A (e));
   - disclosure of settlement finality, transfer limits and audit status ([23EC52](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52) ¶20).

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
   - a transfer-restriction hook that takes a single rule (for example `RuleWhitelist`) or a RuleEngine combining several rules, or a built-in allowlist variant;
   - document references and metadata.

   Gaps relative to this specification:
   - no supply cap;
   - no redemption workflow;
   - a single pause scope that does not stop issuer mint/burn;
   - the default admin **implicitly holds every role**;
   - no built-in timelock or two-step admin transfer.
5. **Audit status is decisive.** Only **v3.0.0** has an independent external audit (Halborn, July 2025, on v3.0.0-rc5 plus fixes). The **v3.3.0** README states that v3.1.0–v3.3.0 "have NOT been formally audited". The RuleEngine, Rules, DocumentEngine and SnapshotEngine repositories are also unaudited at the checked versions. Halborn is auditing the latest versions of the RuleEngine and the Rules in December 2026, and CMTA plans an audited release for February 2027; the report is not yet published.

### 2.2 Recommended first implementation profile (engineering proposal, not regulatory approval)

One concrete configuration, HK-P1, chosen to cover the most common case (a permissioned fund unit or security on a public EVM chain) with the smallest code surface to audit. Each row gives a decision and the reason for it. The later sections give the detail.

**Profile HK-P1: "Permissioned registered fund unit / tokenised security on a public EVM chain".**

| Decision | Recommendation | Rationale |
|---|---|---|
| Code base | **CMTAT v3.3.0 `CMTATStandardStandalone` with the `RuleWhitelist` rule** (Rules v0.7.0) set directly as its rule engine, **conditional on an independent audit of the exact commits and configuration** (token and rule) before production. Fallback: CMTAT v3.0.0 Standard (Halborn-audited) with the same rule; Rules v0.7.0 is tested against v3.0.0 but is not audited either; a Halborn audit of the latest Rules and RuleEngine is under way, with an audited release planned for February 2027. | Whitelisting is the token-level control the SFC names ([23EC52](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52) ¶31; permissioned token, [26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶13). Custodians are separately expected to whitelist wallet addresses ([25EC57](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=25EC57) ¶13, [HKMA custody Annex](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20260527-7-EN/20260527-7-EN.pdf) ¶10). With the whitelist kept in a separate rule: adding and removing entries are separate roles; only the governance admin can detach the rule; and the same token can later take a RuleEngine with more rules (P2) without redeployment. The Standard features P1 does not use are disabled by configuration (§10.1). v3.3.0 fixes partial-freeze and approve-during-pause issues found after v3.0.0 (§8.7). |
| Eligibility | Off-chain eligibility service (KYC, investor class, jurisdiction) adds and removes addresses in the **`RuleWhitelist`** only: a yes/no entry per address. | No personal data on-chain (HK-PRV-001). |
| Upgradeability | **Immutable (Standalone) deployment.** Migration is by documented pause → record date → redeploy → re-issue from the register. | Upgrades are likely "material changes" ([26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶21). Burn-and-re-issue is a mechanism the SFC itself names ([26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) fn 3). This keeps the admin attack surface small. |
| Governance | `DEFAULT_ADMIN_ROLE` held by a high-threshold multisig or quorum key (MPC or HSM) behind a timelock. Operational roles go on separate keys. Pause sits on a fast, lower-threshold emergency key. | Admin implicitly holds all roles in CMTAT (HK-GOV-002). |
| Optional modules | Excluded for P1: snapshots, on-chain distributions, DvP, cross-chain, meta-transactions, [ERC-1363](https://eips.ethereum.org/EIPS/eip-1363), permit. Replace the single rule by a RuleEngine (P2) when rules beyond yes/no eligibility are needed (supply cap, venue-only transfers, holder limits, per-transfer approval). | Minimise audited surface; add modules only with a documented need. |
| Register | Off-chain register is the **golden source**, with daily and cut-off reconciliation against on-chain state. | [26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶10–11; [23EC52 App. A](https://apps.sfc.hk/edistributionWeb/api/circular/openAppendix?lang=EN&refNo=23EC52&appendix=0) (c)(iii). This matches the ChinaAMC model, where the administrator's register prevails. |

**Why the keys are split this way.** In CMTAT the default admin implicitly holds every role (HK-GOV-002), so the admin is the one key whose compromise no other role can contain. It is therefore the slowest and hardest key to use. Pausing has to happen within minutes at any hour, but it is reversible and moves no assets, so it goes to a separate fast key. Each remaining role is given to the function that owns that decision. §8.8 gives the reasoning role by role.

### Main Hong Kong references for §2

Hong Kong sources behind the key findings and the HK-P1 recommendation.

- [SFC circular 23EC52 (2 Nov 2023), tokenised securities-related activities](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52): current intermediaries circular; ¶31 transfer restrictions and whitelisting.
- [23EC52 Appendix (Parts A and B)](https://apps.sfc.hk/edistributionWeb/api/circular/openAppendix?lang=EN&refNo=23EC52&appendix=0): Part A (b)(i) audit, (b)(iv) administrative controls, (c)(iii) reconciliation, (d) chain migration.
- [SFC circular 23EC53 (2 Nov 2023, superseded)](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC53): the 2023 product circular, now superseded.
- [SFC circular 26EC22 (revised 20 Apr 2026), tokenisation of SFC-authorised investment products](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22): its replacement: ¶10–11 ownership records, ¶13 permissioned token, ¶21 material changes, fn 3 burn and re-issue.
- [SFC circular 26EC23 (20 Apr 2026), secondary trading of tokenised SFC-authorised products](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC23): secondary trading framework.
- [SFC press release 26PR174 (26 Oct 2026)](https://apps.sfc.hk/edistributionWeb/gateway/EN/news-and-announcements/news/doc?refNo=26PR174): go-live of secondary trading for the ChinaAMC funds.
- [SFC circular 25EC57 (3 Nov 2025), expansion of VATP products and services](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=25EC57): ¶13 whitelisting of client wallet addresses.
- [HKMA custody guidance Annex (27 May 2026)](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20260527-7-EN/20260527-7-EN.pdf): ¶10 whitelist controls.
- [ChinaAMC Digital OFC prospectus (26 Oct 2026), Schedule 6](https://www.chinaamc.com.hk/jeecg-boot/sys/common/static/temp/E-Prospectus-ChinaAMCDigitalOFC-EN_1792964983455.pdf): the ChinaAMC operating model (Libeara, Ethereum, off-chain register prevails).

---

## 3. Asset and Hong Kong regulatory scenario profiles

Before the token can be configured, the product must be placed in a regulatory scenario (how it is offered and to whom) and an asset profile (what it represents). This section maps both to the controls, custody, lifecycle and CMTAT variant they imply.

> All regime mappings are **subject to counsel**. The legal classification (security / CIS / virtual asset / non-SFO product / deposit) is an **input** to configuration, not an output of this specification.

### 3.1 Offering-structure scenarios

Each row is one way of bringing a tokenised product to market in Hong Kong. The columns show which rules may apply and what they mean for transfer controls, custody, lifecycle, disclosure, settlement and governance. A real product often combines rows, for example S-AUTH with S-RTL.

| Scenario | Potentially relevant regime (subject to counsel) | Transfer controls | Custody | Lifecycle | Disclosure | Settlement | Governance |
|---|---|---|---|---|---|---|---|
| **S-TS** Tokenised securities (bonds, shares, structured notes that are "securities") | SFO / C(WUMP)O prospectus regime; SFC [23EC52](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52) for intermediaries; [VATP Guidelines](https://www.sfc.hk/en/Rules-and-standards/Codes-and-guidelines/Guidelines) if traded on a VATP; [custody guidance](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20260527-6-EN/20260527-6-EN.pdf) for banks | Administrative controls (transfer restrictions, whitelisting) expected, particularly on public-permissionless networks ([23EC52 App. A](https://apps.sfc.hk/edistributionWeb/api/circular/openAppendix?lang=EN&refNo=23EC52&appendix=0) (b)(iv) note; ¶31). No mandatory PI-only restriction (¶26), but public offers must comply with the prospectus regime (¶27). | Custody per [23EC52](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52) ¶15 (App. B applies only to bearer-form permissionless tokens); [HKMA custody guidance 20260527](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20260527-6-EN/20260527-6-EN.pdf) for AIs | Mint/burn, reversal and redemption controls (App. A (b)(iv)) | [23EC52](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52) ¶20(a)–(e) | Disclose on-chain vs off-chain finality (¶20(a)) | Issuer remains responsible despite outsourcing (¶13) |
| **S-AUTH** SFC-authorised investment products / funds (public) | SFO Part IV authorisation; UT Code; [26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22); [26EC23](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC23) if secondary trading; [26EC31](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC31) if >10% VA exposure | Permissioned token required on public-permissionless networks ([26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶13); no bearer form (fn 2). Transfers between primary and VATP markets if secondary trading is approved ([26EC23](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC23) ¶15(d)). | Product custodian; token custodian (ChinaAMC precedent: SCB(HK)) | Primary dealing at NAV; burn and re-issue to mitigate theft (fn 3) | [26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶17; [26EC23](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC23) ¶19–20 (iNAV typically at least every 15 s) | Off-chain register may prevail (precedent) | Prior consultation for material changes (¶21); competent staff (¶19) |
| **S-PHYS** Physical-asset-backed tokens (e.g. gold) | Either an SFC-authorised product (HSBC Gold Token: SFC authorised its brochure; ChinaAMC Digital Gold ETF) **or** a non-SFO product distributed by AIs under [HKMA 20240220](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20240220-10-EN/20240220-10-EN.pdf) ("tokenised spot precious metal"). Fractionalised interests "may amount to a collective investment scheme" ([HKMA 20240220](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20240220-10-EN/20240220-10-EN.pdf), general principle). | Permissioned; issuer-only trading is possible (HSBC model) | Vault custody of the underlying; the distributor must "assure themselves of the existence of the asset" ([HKMA 20240220](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20240220-10-EN/20240220-10-EN.pdf) (A)) | Redemption may be cash-only (HSBC Gold Token) | Asset backing, vault, redemption terms | Usually off-chain cash | Asset-existence attestation process |
| **S-RCV** Contractual claims, receivables, revenue/profit rights | Possibly "Digital Securities" that are not traditional securities and may be a CIS ([23EC52](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52) ¶6); "likely complex products" (¶33). If a fund: [26EC55](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC55) (private-market assets) may be relevant. | Strict eligibility; likely PI-only unless authorised | Depends on the SPV/trust structure | Waterfall and distribution schedules; defaults | Complex-product disclosures | Off-chain | Servicer / trustee roles |
| **S-WHS** Wholesale / private placement (PI only) | Offer exemptions (PI-only, [23EC52](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52) ¶27); intermediaries still under [23EC52](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52) | Whitelist restricted to PI-verified addresses; selling restrictions (¶32) | Institutional custodians, omnibus wallets | Bespoke | Offering memorandum | Possibly DvP against tokenised deposits (EnsembleTX) | Bilateral |
| **S-RTL** Retail distribution (public) | Requires authorisation or a prospectus-compliant offer; distributors licensed ([26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶18); suitability | Strongest restrictions; distributor nominee model (ChinaAMC precedent: distributors hold on-chain, end investors in distributor books) | Distributor and custodian | Investor protection; complaint handling | KFS, risk disclosures | Disclosed finality | Highest change-control scrutiny |

### 3.2 Asset-type profiles: what differs from the generic base

The base token is the same for every asset. This table lists only what changes from one asset type to another, ending with the CMTAT v3.3.0 variant suggested for each.

| Dimension | **P-DEBT** Bonds / notes | **P-FUND** Fund units / MMF | **P-EQ** Shares / equity-like | **P-PHYS** Gold / physical | **P-RCV** Receivables / revenue rights | **P-WHS** Private / wholesale overlay |
|---|---|---|---|---|---|---|
| Supply | Fixed at issuance; cap = issued nominal (HK-ISS-004 SHOULD) | Open-ended; mint/burn on dealing days; no cap | Fixed by issued share capital; changes on corporate actions | Bounded by vaulted quantity; cap = attested inventory | Fixed per tranche | Per deal |
| Decimals | 0 or minimum denomination unit | Fractional units typical (ChinaAMC tokens observed at 18 decimals on-chain) | Usually 0 | Weight unit (HSBC: 0.001 troy oz per token) | Per terms | Per terms |
| Redemption | At maturity / call: burn all and flag redeemed | At NAV via administrator: burn on confirmed redemption | Buy-back / cancellation | Cash or physical per terms; burn on redemption | Amortisation; burn on final payment | Per terms |
| Transfer restrictions | Eligible holders; possibly a minimum denomination | Primary-only vs primary-and-secondary classes; distributor/VATP addresses only | Shareholder register rules; pre-emption (off-chain) | Possibly issuer-only counterparty | PI-only likely | PI-only |
| Snapshots | Record dates for coupons (optional module) | Usually off-chain (register) | Record dates for dividends and votes (optional module) | Rarely | Distribution record dates | Optional |
| Distributions | Coupons (off-chain or separate module) | Distributing classes (off-chain) | Dividends | None (or fees) | Revenue waterfall | Per terms |
| Settlement | DvP vs cash (CMU, tokenised deposits, tokenised CeBM precedents) | Subscription/redemption cash via the administrator; secondary via VATP with pre-funding | Off-chain | Off-chain | Off-chain | DvP possible |
| Legal documents | Terms and conditions, offering circular; debt attributes (CMTAT spec §3.1.1) | Prospectus, KFS ([26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶17) | Articles, register rules | Product terms, vault/custody attestation | SPV / trust deed | OM |
| Forced transfer | Court orders, key loss | Key loss, court orders, compulsory redemption | Court orders, statutory transfers | Key loss | Enforcement on default (off-chain) | Bilateral |
| Suggested CMTAT variant (v3.3.0) | Debt or DebtEngine variant (only if on-chain debt data or snapshots are needed); otherwise Standard + RuleEngine with `RuleWhitelist` and a supply-cap rule (P2) | Standard + `RuleWhitelist` (P1) or Standard + RuleEngine (P2) | Snapshot variant if on-chain record dates are needed | Standard + RuleEngine (whitelist + supply cap tied to inventory) | Standard + RuleEngine | Standard + `RuleWhitelist` |

### Main Hong Kong references for §3

Hong Kong sources used to place a product in a scenario and an asset profile.

- [SFC circular 23EC52 (2 Nov 2023), tokenised securities-related activities](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52): tokenised securities: ¶6 digital securities, ¶9 network types, ¶20 disclosure, ¶26–27 offering, ¶31–33.
- [23EC52 Appendix (Parts A and B)](https://apps.sfc.hk/edistributionWeb/api/circular/openAppendix?lang=EN&refNo=23EC52&appendix=0): Part B custody of bearer-form tokens.
- [SFC circular 26EC22 (revised 20 Apr 2026), tokenisation of SFC-authorised investment products](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22): authorised products: fn 2 no bearer form, ¶13, ¶17–21.
- [SFC circular 26EC23 (20 Apr 2026), secondary trading of tokenised SFC-authorised products](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC23): secondary trading: ¶15(d) cross-market transfers, ¶19–20 disclosure and iNAV.
- [SFC circular 26EC31 (revised 27 May 2026), funds with virtual-asset exposure](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC31): funds with virtual-asset exposure.
- [HKMA, Sale and distribution of tokenised products (20 Feb 2024)](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20240220-10-EN/20240220-10-EN.pdf): tokenised products sold by banks, including tokenised precious metal.
- [HKMA, Updated guidance on custodial services for digital assets (27 May 2026)](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20260527-6-EN/20260527-6-EN.pdf): bank custody of digital assets.
- [HSBC, Introducing HSBC Gold Token (27 Mar 2024)](https://www.about.hsbc.com.hk/-/media/hong-kong/en/news-and-media/240412-introducing-hsbc-gold-token-en.pdf): physical-asset precedent (S-PHYS).
- [ChinaAMC Digital OFC prospectus (26 Oct 2026), Schedule 6](https://www.chinaamc.com.hk/jeecg-boot/sys/common/static/temp/E-Prospectus-ChinaAMCDigitalOFC-EN_1792964983455.pdf): retail fund precedent (S-AUTH, S-RTL).
- [HKMA, EnsembleTX 24/7 settlement in tokenised central-bank money (2 Nov 2026)](https://www.hkma.gov.hk/eng/news-and-media/press-releases/2026/11/20261102-5/): tokenised-deposit and tokenised central-bank-money settlement.

---

## 4. Regulatory reference register

The register lists every Hong Kong source the requirements cite, plus the two technical standards ([EIP-20](https://eips.ethereum.org/EIPS/eip-20) and BCP 14) and the CMTAT specification. For each source it gives the current status and the paragraphs that matter for token design. Requirements in §7 cite these sources by reference and paragraph (for example [23EC52](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52) ¶31).

Status checked 2026-11-18 via SFC e-Distribution (PDF of each circular read), HKMA BRDR, and info.gov.hk.

**Applicability codes:** TS, AUTH, PHYS, RCV, WHS, RTL (see §1.5).

| # | Title | Issuer · Ref · Date | Status (2026-11-18) | Relevant paragraphs (token design) | Applicability |
|---|---|---|---|---|---|
| R-01 | Circular on intermediaries engaging in tokenised securities-related activities (+ Appendix Parts A, B) | SFC · **[23EC52](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52)** · 2 Nov 2023 | **Current**. Superseded the 2019 Statement on STOs (¶21) | ¶5–6 definitions; ¶8 ownership and technology risk; ¶9 network types; ¶10 bearer-form risk; ¶13 issuer responsibility; ¶17–18 due diligence; ¶20 disclosure (finality, transfer limits, audit, admin controls/BCP, custody); ¶26–27 no mandatory PI-only restriction / public-offer rules; ¶31 transfer restrictions or whitelisting; ¶33 complex products. App. A (b)(i) audit "with a high level of confidence"; (b)(iv) note on administrative controls; (c)(iii) reconciliation; (d) chain-migration BCP; (e) data privacy; (f) AML transfer controls. App. B custody. | TS, RCV, WHS, RTL |
| R-02 | Circular on tokenisation of SFC-authorised investment products (2023) | SFC · [23EC53](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC53) · 2 Nov 2023 | **Superseded** by R-03 ("replaced by an updated version") | Historical only | — |
| R-03 | Circular on tokenisation of SFC-authorised investment products ("Revised on 20 April 2026") | SFC IPD · **[26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22)** · 20 Apr 2026 | **Current** (¶6, 7, 21 amended) | ¶10 product provider responsible for the arrangement and ownership records; ¶11 proper records, operational compatibility; fn 2 no bearer form; ¶12 cybersecurity, data privacy, BCP; fn 3 burn and re-issue; ¶13 public-permissionless only with a permissioned token; ¶14–15 smart-contract integrity, third-party audit on request; ¶16 legal opinion on request; ¶17 disclosure (finality, ownership representation, risks); ¶18 licensed distributors; ¶19 competent staff; ¶20–21 prior consultation, including material changes to the tokenisation arrangement | AUTH, RTL |
| R-04 | Circular on secondary trading of tokenised SFC-authorised investment products | SFC (IPD, Intermediaries, SOM) · **[26EC23](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC23)** · 20 Apr 2026 | **Current** | ¶8 on-platform VATP trading; ¶10 pre-funding; ¶12 price-deviation alert vs iNAV, trading bands; ¶15(a) ≥1 market maker with 3 months' notice; ¶15(d) transfer across primary and secondary markets; ¶19 disclosure; ¶20 iNAV "typically updated at least every 15 seconds"; ¶22 suspension notification; ¶26 material changes | AUTH, RTL |
| R-05 | Press releases: framework ([26PR59](https://apps.sfc.hk/edistributionWeb/gateway/EN/news-and-announcements/news/doc?refNo=26PR59), 20 Apr 2026); first approval of secondary trading ([26PR174](https://apps.sfc.hk/edistributionWeb/gateway/EN/news-and-announcements/news/doc?refNo=26PR174), 26 Oct 2026) | SFC | Current | [26PR59](https://apps.sfc.hk/edistributionWeb/gateway/EN/news-and-announcements/news/doc?refNo=26PR59): 13 tokenised products offered to the public at Mar 2026; use of regulated stablecoins and tokenised deposits. [26PR174](https://apps.sfc.hk/edistributionWeb/gateway/EN/news-and-announcements/news/doc?refNo=26PR174): ChinaAMC HKD and USD digital MMFs, 24/7 | AUTH |
| R-06 | Joint circular on intermediaries' virtual asset-related activities (+ Supplemental [25EC50](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=25EC50), 30 Sep 2025) | SFC & HKMA · **[23EC67](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC67)** · 22 Dec 2023 | **Current as supplemented** | ¶22, 25, 29: tokenised-securities activities follow existing securities requirements and SFC tokenisation guidance. Relevant mainly if the token is a **virtual asset** (AMLO s.53ZRA). | VA-classified tokens; cross-reference for TS |
| R-07 | Circular on SFC-authorised funds with exposure to virtual assets ("Revised on 27 May 2026") | SFC IPD · **[26EC31](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC31)** · 27 May 2026 | **Current**. Supersedes the 7 Apr 2025 circular | ¶2: requirements do **not** apply to exposure to licensed stablecoins and tokenised deposits; ¶21(c) key management (HK storage, non-deterministic generation, multisig/sharding, backups) | AUTH funds with VA exposure; cash-leg classification |
| R-08 | Circular on expansion of products and services of VATPs | SFC · **[25EC57](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=25EC57)** · 3 Nov 2025 | Current | ¶7 no 12-month track record for tokenised securities; ¶13 custody of tokenised securities may be permitted case by case if the VATP shows safeguards such as "administrative controls for transfer restrictions, whitelisting of client wallet addresses" | TS, AUTH via VATPs |
| R-09 | Circular on provision of Relevant Stablecoin service by VATPs and LCs | SFC · **[26EC26](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC26)** · 27 May 2026 | Current | ¶1 two issuer licences granted 10 Apr 2026; ¶8 licensed stablecoin is a non-complex product | Cash leg |
| R-10 | Sale and distribution of tokenised products | HKMA · [BRDR 20240220-10-EN](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20240220-10-EN/20240220-10-EN.pdf) · 20 Feb 2024 | Current (per BRDR listing snippet; still cited by [25EC50](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=25EC50)) | (A) smart-contract audits; administrative controls "restriction on transfer, minting and burning functions, transaction reversals or redemption procedures"; asset-existence assurance; (B) disclosures incl. finality and transfer limits | PHYS, non-SFO RWA tokens via AIs |
| R-11 | Updated Guidance on Provision of Custodial Services for Digital Assets (+ Annex) | HKMA · [BRDR 20260527-6-EN](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20260527-6-EN/20260527-6-EN.pdf) / [-7-EN](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20260527-7-EN/20260527-7-EN.pdf) · 27 May 2026 | **Current**. Supersedes the 20 Feb 2024 custody circular | Annex ¶9 permissioned tokens with access controls "may enable recovery of lost assets"; ¶10 cold-wallet whitelist controls; ¶11(c) no smart contracts in cold wallets; ¶11(a) HSM, offline key generation | Bank custody of TS, AUTH, PHYS |
| R-12 | Risk management considerations related to the use of DLT (+ Annex) | HKMA · [BRDR 20240416-1](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20240416-1-EN/20240416-1-EN.pdf)/[-2-EN](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20240416-2-EN/20240416-2-EN.pdf) · 16 Apr 2024 | Current. "Non-binding, non-exhaustive" | Item 3 smart contracts "fit for purpose", audit before deployment, upgrade backward compatibility and data migration; item 4 finality; item 6 interoperability, preference for widely accepted standards; item 8 key management | Bank issuers, tokenised deposits |
| R-13 | Stablecoins Ordinance (Cap. 656) | LegCo / HKMA · commenced 1 Aug 2025 | In force | Licensed fiat-referenced stablecoins as a regulated cash leg. **Statutory text not verified** (e-Legislation not machine-readable at research time). | Cash leg |
| R-14 | [Second Policy Statement on Development of Digital Assets](https://www.info.gov.hk/gia/general/202506/26/P2025062600269.htm) ("LEAP") | FSTB · 26 Jun 2025 | Current policy (not binding) | Regularise tokenised Government bonds; legal review of RWA tokenisation, including "settlement, registration and record requirements" | All (policy direction) |
| R-15 | [ASPIRe roadmap](https://www.sfc.hk/-/media/EN/files/ER/ASPIRe/ASPIRe-roadmap-for-Hong-Kongs-virtual-asset-market-Eng.pdf) | SFC · [25PR20](https://apps.sfc.hk/edistributionWeb/gateway/EN/news-and-announcements/news/doc?refNo=25PR20) · 19 Feb 2025 | Current policy (not binding) | ¶24 updating legacy rules for hybrid models (e.g. tokenised securities) | All (policy direction) |
| R-16 | Project Ensemble / EnsembleTX: 24/7 settlement in tokenised central-bank money | HKMA · [press release 20261102-5](https://www.hkma.gov.hk/eng/news-and-media/press-releases/2026/11/20261102-5/) · 2 Nov 2026 | Live **pilot** | Tokenised-deposit interbank settlement in tokenised CeBM. Use cases include tokenised MMF transactions and secondary trading of tokenised funds. | Settlement (cash leg) |
| R-17 | [LCQ1](https://www.info.gov.hk/gia/general/202611/04/P2026110400341.htm): Policy on the development of digital assets | LegCo / FSTB · 4 Nov 2026 | Status update | 13 tokenised MMFs and one tokenised gold product authorised (end-Sep 2026); AMLO amendment bill for VA dealing and custody "by the end of 2026". *Quotes obtained via a summariser; re-check before formal citation.* | All |
| R-18 | SFO (Cap. 571) Sch. 1 "securities", "collective investment scheme"; AMLO (Cap. 615) s.53ZRA "virtual asset"; PDPO (Cap. 486) | Statute | In force | **Verbatim text not verified**. [23EC52](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52) fn 2 paraphrases the four CIS elements. | Classification gate, privacy |
| R-19 | [EIP-20](https://eips.ethereum.org/EIPS/eip-20) Token Standard | Ethereum · Final · created 2015-11-19 | Final | OPTIONAL `name`/`symbol`/`decimals`; "Transfers of 0 values MUST be treated as normal transfers"; "Callers MUST NOT assume that `false` is never returned!"; mint SHOULD emit `Transfer` from `0x0` | Interface baseline |
| R-20 | RFC 2119 / RFC 8174 (BCP 14) | IETF | Current | Requirement keywords (§6) | This document |
| R-21 | CMTAT Framework: Blockchain agnostic functional specifications (June 2026) | CMTA · June 2026 (prior: Sep 2025) | Current | §2.1 mint/burn mirror the instrument, optional burn-and-mint; §2.4 audit responsibility on users; §3.1 mandatory functions #1–14; §3.2 optional modules #15–42 | Specification baseline |
| R-22 | Circular to licensed VATP operators on custody of virtual assets | SFC · **[25EC44](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=25EC44)** · 15 Aug 2025 | Current | Names HSMs, MPC and multi-sig as custody solutions without preferring one (technology-neutral, per ASPIRe); ¶2–4 keys generated offline and stored in an HSM where practicable; ¶5 cold wallets should not include smart contracts on public blockchains; ¶11 and ¶28 human-readable transaction details, no blind signing | Custody of client assets by VATPs; by analogy, key management (§8.8) |

**Not found:** no 2026 SFC circular specific to **tokenised bonds** was found in a scan of all SFC circular and press-release titles through 17 Nov 2026. No dedicated **SFC register of tokenised products** was found; the general list of publicly offered products does not flag tokenisation.

### Main Hong Kong references for §4

The register above is itself the list of Hong Kong sources. The ones cited most often in the requirements are linked here; every source is in §16, items 1–26.

- [SFC circular 23EC52 (2 Nov 2023), tokenised securities-related activities](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52): R-01.
- [23EC52 Appendix (Parts A and B)](https://apps.sfc.hk/edistributionWeb/api/circular/openAppendix?lang=EN&refNo=23EC52&appendix=0): R-01 appendix.
- [SFC circular 26EC22 (revised 20 Apr 2026), tokenisation of SFC-authorised investment products](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22): R-03.
- [SFC circular 26EC23 (20 Apr 2026), secondary trading of tokenised SFC-authorised products](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC23): R-04.
- [SFC & HKMA joint circular 23EC67 (22 Dec 2023), virtual asset-related activities](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC67): R-06.
- [Supplemental joint circular 25EC50 (30 Sep 2025)](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=25EC50): R-06 supplement.
- [SFC circular 26EC31 (revised 27 May 2026), funds with virtual-asset exposure](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC31): R-07.
- [SFC circular 25EC57 (3 Nov 2025), expansion of VATP products and services](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=25EC57): R-08.
- [SFC circular 26EC26 (27 May 2026), relevant stablecoin services](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC26): R-09.
- [HKMA, Sale and distribution of tokenised products (20 Feb 2024)](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20240220-10-EN/20240220-10-EN.pdf): R-10.
- [HKMA, Updated guidance on custodial services for digital assets (27 May 2026)](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20260527-6-EN/20260527-6-EN.pdf): R-11.
- [HKMA, Risk management considerations related to the use of DLT (16 Apr 2024)](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20240416-1-EN/20240416-1-EN.pdf): R-12.
- [HKSAR Government, Second Policy Statement on Development of Digital Assets, LEAP (26 Jun 2025)](https://www.info.gov.hk/gia/general/202506/26/P2025062600269.htm): R-14.
- [SFC, ASPIRe roadmap (19 Feb 2025)](https://www.sfc.hk/-/media/EN/files/ER/ASPIRe/ASPIRe-roadmap-for-Hong-Kongs-virtual-asset-market-Eng.pdf): R-15.
- [HKMA, EnsembleTX 24/7 settlement in tokenised central-bank money (2 Nov 2026)](https://www.hkma.gov.hk/eng/news-and-media/press-releases/2026/11/20261102-5/): R-16.
- [LegCo LCQ1, policy on the development of digital assets (4 Nov 2026)](https://www.info.gov.hk/gia/general/202611/04/P2026110400341.htm): R-17.

---

## 5. Hong Kong product / deployment precedent register

The precedent register records Hong Kong tokenised products that are live or piloted, and what is known about their ledgers and token contracts. It shows what the market does in practice. It is not evidence of what regulators require. Each row carries a confidence label, so verified facts are not mixed with inferences.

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
| D-06 | **ChinaAMC HKD / USD / RMB Digital Money Market Funds** (tokenised classes) | ChinaAMC (HK) / ChinaAMC Digital OFC; **Standard Chartered Bank (HK)**: administrator, tokenisation agent, digital platform operator, token custodian, registrar (via **Libeara**); Standard Chartered Trustee (HK): custodian; distributors e.g. OSL Digital Securities | HKD / USD / RMB MMF | HKD launch 28 Feb 2025; USD/RMB Jul 2025 (S) | SFC-authorised, retail | Production. Secondary trading on a VATP from 26 Oct 2026 ([26PR174](https://apps.sfc.hk/edistributionWeb/gateway/EN/news-and-announcements/news/doc?refNo=26PR174)) | "Ethereum smart contracts as primary blockchain", permissioned via Libeara (prospectus, 26 Oct 2026) | **Yes (OC)**, e.g. USD Class I proxy [`0x85d38585c3ac08268f598282a84b7c0ddfc0d04f`](https://etherscan.io/address/0x85d38585c3ac08268f598282a84b7c0ddfc0d04f); HKD Class A [`0x2833a5d960c56437c242e9594eec463f58996995`](https://etherscan.io/address/0x2833a5d960c56437c242e9594eec463f58996995) | **CMTAT-derived (OC)**: [ERC-1967](https://eips.ethereum.org/EIPS/eip-1967) proxies, each class with its own implementation, all Sourcify exact matches `CMTAT_PROXY`, solc 0.8.17, plus non-upstream `NAVModule` (USD Class I → [`0x37686928DDf77BE20fc4199f03f0638d90D9907E`](https://etherscan.io/address/0x37686928DDf77BE20fc4199f03f0638d90D9907E); HKD Class A → [`0x01c89b93b224ece8ad10023abf7fef7a4ccfdfd0`](https://etherscan.io/address/0x01c89b93b224ece8ad10023abf7fef7a4ccfdfd0)). Both classes use the same RuleEngine, [`0x938ac352e422985b86FE0Fa8bf2D0216A30bEef2`](https://etherscan.io/address/0x938ac352e422985b86FE0Fa8bf2D0216A30bEef2) (Sourcify exact match `RuleEngine`). Deployer [`0xe677fde68873c4b55490646a8951155f149adb77`](https://etherscan.io/address/0xe677fde68873c4b55490646a8951155f149adb77), 31 Jul 2025. Not named as CMTAT by the issuer. | Whitelisted wallets; distributor-level on-chain ownership (nominee); **off-chain register prevails**; P2P not permitted except "Primary and Secondary" classes on the named trading platform | P + OC |
| D-07 | Bosera HKD / USD Money Market ETF (Tokenised Class) | Bosera AM (HK); HashKey Tokenisation (agent) | MMF ETF | Announced 28 Mar 2025 | "Approved by SFC" (issuer partner release) | Production (launch not independently verified) | HashKey Chain | Not found | Not publicly verified | Not sourced | P (HashKey release) |
| D-08 | ChinaAMC Digital Gold ETF (Tokenised Unlisted Class) | ChinaAMC Digital OFC | Physical gold | Launched 29 May 2026 (S) | SFC-authorised (prospectus) | Production | Libeara / Ethereum | Yes (OC), e.g. [`0xbdD558389D3e9Efea4ef3787D7A914AAc188CF69`](https://etherscan.io/address/0xbdD558389D3e9Efea4ef3787D7A914AAc188CF69) | CMTAT-derived: the token is an `ERC1967Proxy` whose implementation [`0x6528173f33d3078dcb920364a7e002c2d7cd889d`](https://etherscan.io/address/0x6528173f33d3078dcb920364a7e002c2d7cd889d) is a Sourcify exact match `CMTAT_PROXY` (solc 0.8.17), with the same 37 source files as the D-06 implementation and the same deployer; the deployed code differs only in the contract's own address (checked 2026-12-08) | As D-06 | P + OC |
| D-09 | BlackRock HKD Digital Liquidity Fund (a different issuer and product from D-06, on the same tokenisation platform) | BlackRock; SCB as tokenisation partner (S) | HKD MMF | Token contract deployed 2 Sep 2026 (OC); the class checked had a supply of 0 on 2026-12-08 | SFC-authorised (S) | Token deployed; no units of the class checked on-chain yet (OC) | Ethereum (OC; same deployer as D-06) | Yes (OC), e.g. "Class I OnChain - Distributing" (`BLKODI`, `tokenId` `HK0699_ODI`) [`0x8A0Ba801F9E0e3EcBA29Aa50e5BF80896b9034b2`](https://etherscan.io/address/0x8A0Ba801F9E0e3EcBA29Aa50e5BF80896b9034b2) | **CMTAT-derived (OC, from bytecode)**: implementation [`0x9bf4ef371ffdcebb2f07426478a017875df2f4f9`](https://etherscan.io/address/0x9bf4ef371ffdcebb2f07426478a017875df2f4f9) is not verified on Sourcify, but its bytecode is the D-06 fork with changes. Same deployer, same 59 functions (including the fork's NAV functions), same role hashes, same compiler (solc 0.8.17); extra revert strings "NAV: zero value not allowed" and "Enforcement: address 0 not allowed". It uses the same RuleEngine as D-06 (`0x938a…`). It does not use Securitize's DS Protocol, the architecture of BlackRock's US fund token BUIDL: none of the DSToken functions (`issueTokens`, `seize`, `getDSService`, `preTransferCheck`) are in its code | Not sourced | S + OC |
| D-10 | UBS tokenised warrant (non-retail) | UBS AG → OSL Digital Securities | Warrant | 7 Feb 2024 | Not SFC-authorised | Pilot / first issuance | Ethereum, "permissioned environment" | Not checked | CMTAT was used (CMTA); the UBS release does not name it | Not sourced | P (UBS) + S (CMTA) |
| D-11 | Project Ensemble → Sandbox → **EnsembleTX** | HKMA (SFC co-leads asset-management tokenisation in the Sandbox) | Tokenised deposits, tokenised CeBM, tokenised assets | 7 Mar 2024 / 28 Aug 2024 / 13 Nov 2025 / 2 Nov 2026 | Central-bank programme | Sandbox = **experimental** money; EnsembleTX = **real-value pilot** ("throughout 2026"); 24/7 tokenised CeBM settlement from Nov 2026 | Ledger not named | n/a | n/a | n/a | P |

**Aggregate counts:**

- (P) SFC [26PR59](https://apps.sfc.hk/edistributionWeb/gateway/EN/news-and-announcements/news/doc?refNo=26PR59): 13 tokenised products offered to the public at March 2026.
- (P) [SFC Annual Report 2025-26](https://www.sfc.hk/-/media/EN/files/COM/Annual-Report/2025-26/10_Leading-financial-market-transformation-through-technology-and-ESG_ENG.pdf): 13 tokenised retail products at 31 Mar 2026, about HK$10.8bn AUM.
- (P, quotes via a summariser) LegCo [LCQ1](https://www.info.gov.hk/gia/general/202611/04/P2026110400341.htm) (4 Nov 2026): 13 tokenised MMFs and one tokenised gold product authorised at end-Sep 2026.
- (S) A count of 17 products as of 2 Nov 2026 comes from a secondary report of an SFC speech that was not fetched.

**Interpretation for this specification:**

- The only Hong Kong retail tokenised products with public, verifiable token contracts that were found (D-06 and D-08, with verified source; D-09, whose unverified implementation matches the same fork in bytecode) use a **permissioned, CMTAT-lineage [ERC-20](https://eips.ethereum.org/EIPS/eip-20) with RuleEngine, whitelisting and an off-chain golden-source register**. This is evidence of **market practice**, not a regulatory endorsement of CMTAT.
- The fork's NAV module shows that issuers extend the base for product-specific needs. This specification keeps NAV out of P1 and proposes it as a separate optional variant, either integrated or as an external engine (§8.9.1).
- **The precedent is not a template.** The fork is a modified, older CMTAT line with non-upstream code, and the audit status of those changes was not checked for this document. This specification uses it as evidence of what a live product needed, never as code or design to copy. Every recommendation is derived from the requirements of §7 and from upstream CMTA releases (§8.9.1 shows this for NAV data).
- Holdings in the observed deployments are at **distributor (nominee) level**, which reduces on-chain exposure of end-investor data.

### Main Hong Kong references for §5

Primary sources for each precedent, plus the on-chain verification of the ChinaAMC contracts.

- [HKMA, tokenised green bond (16 Feb 2023)](https://www.hkma.gov.hk/eng/news-and-media/press-releases/2023/02/20230216-3/): D-01.
- [HKMA, multi-currency digital green bonds (7 Feb 2024)](https://www.hkma.gov.hk/eng/news-and-media/press-releases/2024/02/20240207-6): D-02.
- [HKMA, digital green bonds (11 Nov 2025)](https://www.hkma.gov.hk/eng/news-and-media/press-releases/2025/11/20251111-6/): D-03.
- [HKMA, digital green bonds (29 Sep 2026)](https://www.hkma.gov.hk/eng/news-and-media/press-releases/2026/09/20260929-6/): D-04.
- [HSBC, Introducing HSBC Gold Token (27 Mar 2024)](https://www.about.hsbc.com.hk/-/media/hong-kong/en/news-and-media/240412-introducing-hsbc-gold-token-en.pdf): D-05.
- [ChinaAMC Digital OFC prospectus (26 Oct 2026), Schedule 6](https://www.chinaamc.com.hk/jeecg-boot/sys/common/static/temp/E-Prospectus-ChinaAMCDigitalOFC-EN_1792964983455.pdf): D-06 and D-08 (roles, ledger, transfer model).
- [Standard Chartered, ChinaAMC tokenised MMF (13 Feb 2025)](https://av.sc.com/hk/content/docs/hk-stanchart-supports-chinaamc-to-launch-first-tokenised-money-market-fund-en.pdf): D-06 launch.
- [OSL, ChinaAMC HKD Digital MMF distribution (28 Feb 2025)](https://www.osl.com/hk-en/press-release/osl-distribute-apac-first-retail-tokenised-money-market-hong-kong): D-06 distribution.
- [Sourcify verification of the ChinaAMC token implementation](https://sourcify.dev/server/v2/contract/1/0x37686928ddf77be20fc4199f03f0638d90d9907e): D-06 code verification (CMTAT_PROXY).
- [HashKey / Bosera tokenised MMF ETF (28 Mar 2025)](https://group.hashkey.com/en/hashkey-group-and-bosera-launch-worlds-first-tokenised-money-market-etf/): D-07.
- [BlackRock HKD Digital Liquidity Fund](https://www.blackrock.com/hk/en/investment-ideas/hkd-digital-liquidity-fund): D-09.
- [UBS tokenised warrant (7 Feb 2024)](https://www.ubs.com/global/en/media/display-page-ndp/en-20240207-tokenized-warrant.html): D-10.
- [HKMA, EnsembleTX 24/7 settlement in tokenised central-bank money (2 Nov 2026)](https://www.hkma.gov.hk/eng/news-and-media/press-releases/2026/11/20261102-5/): D-11.
- [SFC press release 26PR59 (20 Apr 2026)](https://apps.sfc.hk/edistributionWeb/gateway/EN/news-and-announcements/news/doc?refNo=26PR59): aggregate count of tokenised products.
- [SFC Annual Report 2025-26, technology chapter](https://www.sfc.hk/-/media/EN/files/COM/Annual-Report/2025-26/10_Leading-financial-market-transformation-through-technology-and-ESG_ENG.pdf): aggregate count and AUM.
- [LegCo LCQ1, policy on the development of digital assets (4 Nov 2026)](https://www.info.gov.hk/gia/general/202611/04/P2026110400341.htm): aggregate count at end-Sep 2026.

---

## 6. Normative language (RFC 2119 / RFC 8174)

This section fixes the meaning of the requirement keywords so every row in §7 reads unambiguously. It also adds two rules on how requirement levels and provenance labels are assigned.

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

### Main Hong Kong references for §6

This section uses no Hong Kong source. Its basis is BCP 14 ([RFC 2119](https://www.rfc-editor.org/rfc/rfc2119.html), [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174.html)). The provenance rule for person-addressed sources applies mainly to:

- [SFC circular 23EC52 (2 Nov 2023), tokenised securities-related activities](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52): addressed to intermediaries.
- [SFC circular 26EC22 (revised 20 Apr 2026), tokenisation of SFC-authorised investment products](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22): addressed to product providers.

---

## 7. Requirements catalogue

The catalogue is the normative core of the specification. Requirements are grouped by area. Each has a unique ID, a level, a provenance label, the products it applies to, its source, its design consequence and the test that proves it.

**How to read the tables:**

- Columns: **ID** · **Lvl** (normative level) · **Prov.** (A/B/C/D, §1.5) · **Applies** (scenario/profile; ALL = every profile) · **Statement** · **Rationale and source** · **Design implication** · **Acceptance criteria / test**.
- Test IDs refer to §12.
- "CMTAT" references give the v3.3.0 path unless stated otherwise.
- The statements are written to hold on any ledger. A few requirements are tied to EVM standards; their *Applies* column says **EVM binding**, and §8.4 explains how to replace them on another ledger.

### 7.1 Token basics (TOK)

Properties every token needs regardless of the asset: the [ERC-20](https://eips.ethereum.org/EIPS/eip-20) interface, error behaviour, fixed decimals, identification, and the rule that the base token does no financial arithmetic.

| ID | Lvl | Prov. | Applies | Statement | Rationale and source | Design implication | Acceptance / test |
|---|---|---|---|---|---|---|---|
| HK-TOK-001 | MUST | C | ALL (EVM binding) | The token MUST implement the [EIP-20](https://eips.ethereum.org/EIPS/eip-20) interface: `totalSupply`, `balanceOf`, `transfer`, `transferFrom`, `approve`, `allowance`, events `Transfer`, `Approval`. | Integrator compatibility ("operationally compatible", [26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶11; [HKMA DLT Annex](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20240416-2-EN/20240416-2-EN.pdf) item 6 prefers widely accepted standards). CMTAT spec §3: [ERC-20](https://eips.ethereum.org/EIPS/eip-20) recommended on EVM. | Use the OZ `ERC20Upgradeable` base (CMTAT `ERC20BaseModule`). | T-TOK-01 interface conformance suite |
| HK-TOK-002 | MUST | C | ALL (EVM binding) | Failed transfers MUST revert with a specific error. The token MUST NOT return `false`. Integrators MUST still handle a `false` return. | [EIP-20](https://eips.ethereum.org/EIPS/eip-20): "Callers MUST NOT assume that `false` is never returned!" | CMTAT reverts (OZ v5 custom errors; [ERC-7943](https://eips.ethereum.org/EIPS/eip-7943) / CMTAT errors). | T-TOK-02 |
| HK-TOK-003 | MUST | A (CMTAT spec) / C (immutability) | ALL | `decimals` MUST be fixed at deployment, immutable, and equal to the minimum legal unit in the terms. It MUST be 0 unless fractional holdings are legally permitted. | CMTAT spec §3.1.1, note after the attribute list: decimals "must be set to zero … unless the law governing the tokenized security allows the transfer of fractions". | CMTAT `decimalsIrrevocable`. | T-TOK-03 |
| HK-TOK-004 | MUST | A ([EIP-20](https://eips.ethereum.org/EIPS/eip-20), zero-value) / C (mint and burn events) | ALL (EVM binding) | Zero-value transfers MUST be treated as normal transfers. Mint MUST emit `Transfer(0x0, to, v)`; burn MUST emit `Transfer(from, 0x0, v)`. | [EIP-20](https://eips.ethereum.org/EIPS/eip-20). | OZ `_update`. | T-TOK-04 |
| HK-TOK-005 | SHOULD | C | ALL | The token SHOULD expose `name`, `symbol`, a product identifier (`tokenId`, e.g. ISIN or fund class code) and a `version()`. Changes to name or symbol MUST be admin-only and evented. | Identification across custodians and VATPs. | CMTAT `TokenAttributeModule` (`Name`, `Symbol` events, `DEFAULT_ADMIN_ROLE`); `ExtraInformationModule.tokenId`. | T-TOK-05 |
| HK-TOK-006 | SHOULD NOT | C | P-FUND, P-DEBT | The base token SHOULD NOT perform NAV, price, coupon or interest arithmetic. Any such calculation MUST have documented rounding (direction, precision) and be reproducible off-chain. | Keeps the base auditable. The precedent fork (D-06) added on-chain NAV, which shows the risk of base-token bloat. | NAV and coupons live off-chain or in separate modules. | Design review |

### 7.2 Issuance (ISS)

Rules for creating tokens: who may mint and to whom, under what approval and limits, and in which order relative to the off-chain register.

| ID | Lvl | Prov. | Applies | Statement | Rationale and source | Design implication | Acceptance / test |
|---|---|---|---|---|---|---|---|
| HK-ISS-001 | MUST | B | ALL | Minting MUST be restricted to a minter role. Holders of that role MUST NOT hold unrelated operational roles, except the recovery multisig (§8.8). In CMTAT, `MINTER_ROLE` also unlocks `batchTransfer`. | [23EC52 App. A](https://apps.sfc.hk/edistributionWeb/api/circular/openAppendix?lang=EN&refNo=23EC52&appendix=0) (b)(iv) note ("mint-and-burn mechanism"); [HKMA 20240220](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20240220-10-EN/20240220-10-EN.pdf) fn 5. | CMTAT `MINTER_ROLE` (`ERC20MintModule`). | T-ISS-01 unauthorised mint reverts |
| HK-ISS-002 | MUST | B | ALL | Mint MUST revert to non-eligible, frozen, or zero addresses, and when the contract is deactivated. | Permissioned token ([26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶13). | CMTAT validates frozen recipient and deactivation (`_canMintBurnByModule`). `RuleWhitelist` rejects a mint to an address that is not listed, and a mint while `allowMint` is false (Rules `RuleWhitelistBase._detectTransferRestriction`). | T-ISS-02 |
| HK-ISS-003 | SHOULD | B | ALL | Mint and burn SHOULD require dual control (maker-checker) through a multisig minter or an off-chain approval workflow with a recorded approval reference. | Precedent: two-level approval for mint/burn (D-06 prospectus). Mitigates single-key error and fraud. | Minter = multisig, or service key with off-chain four-eyes and the `data` reference in `Mint`. | T-ISS-03 (process test) |
| HK-ISS-004 | SHOULD | C | P-DEBT, P-EQ, P-PHYS | Fixed-size instruments SHOULD enforce an on-chain supply cap equal to the issued amount or attested inventory. Open-ended funds MAY omit it. | Defence-in-depth against over-issuance. | **Not in CMTAT v3.0.0 or v3.3.0.** Implement as a rule evaluated on mint (from = 0x0) or as an extension. Rules v0.7.0 provides `RuleMaxTotalSupply` (caps the live supply: a burn frees room) and `RuleIssuanceCap` (caps cumulative issuance: a burn does not free room), both unaudited. Both check `totalSupply() + value` on a mint, which is correct because CMTAT calls the rule before it moves the value. A token takes one rule directly, so combining a cap with the whitelist needs a RuleEngine (P2). | T-ISS-04 mint above cap reverts |
| HK-ISS-005 | MUST | C | ALL | Every mint MUST emit an event carrying the operator, recipient, amount and an opaque reference (e.g. a dealing ticket hash). | Reconciliation (HK-OBS-002). | CMTAT `Mint(minter, account, value, data)`. Only `mint(account, value, data)` carries the reference: `mint(account, value)` emits an empty `data`, and `batchMint` emits `BatchMint` with no reference field. Operator tools MUST use the three-argument `mint`, or record batch references off-chain against the transaction hash. | T-OBS-01 |
| HK-ISS-006 | MAY | C | ALL | Batch mint MAY be enabled. If enabled, it MUST be atomic, MUST check array lengths, and SHOULD be bounded by an operational maximum. | Gas/DoS and partial-failure risk. | CMTAT `batchMint`. | T-ISS-05 |
| HK-ISS-007 | MUST | B | ALL | Mint and burn MUST be executed only after the corresponding register entry (subscription or redemption confirmed by the administrator or registrar) exists. The register is the golden source. | [26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶10–11; [23EC52 App. A](https://apps.sfc.hk/edistributionWeb/api/circular/openAppendix?lang=EN&refNo=23EC52&appendix=0) (c)(iii). | Off-chain workflow; on-chain reference in `data`. | T-OPS-02 reconciliation drill |

### 7.3 Burn / redemption (RED)

Rules for destroying tokens on redemption, cancellation or recovery. They also require the documents to say which event ends the holder's rights: the on-chain burn or the off-chain cancellation.

| ID | Lvl | Prov. | Applies | Statement | Rationale and source | Design implication | Acceptance / test |
|---|---|---|---|---|---|---|---|
| HK-RED-001 | MUST | B | ALL | Product documents MUST state which event extinguishes holder rights: the on-chain burn, or the off-chain register cancellation and payment. On-chain burn MUST NOT be presented as payment. | Ownership representation and finality disclosure ([26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶17(a)–(b); [23EC52](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52) ¶20(a)). | Documented redemption state machine (§9.4). | Doc review |
| HK-RED-002 | MUST | C | ALL | Issuer burn MUST require a burner role. Holder self-burn MUST be disabled unless the terms define self-cancellation. | CMTAT spec #5 (cancel tokens, an issuer function) and #41 (user-approved cancellation is optional). | Do not grant `BURNER_FROM_ROLE` or `BURNER_SELF_ROLE` (v3.3.0) / `BURNER_FROM_ROLE` (v3.0.0). Both exist in the Standard variant. | T-RED-01 |
| HK-RED-003 | SHOULD | B | ALL | The framework SHOULD support burn-and-re-issue (atomic `burnAndMint` or a documented two-step) for theft or key-compromise remediation and migration. | [26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) fn 3 ("can incorporate a burning and re-issuance mechanism"); CMTAT spec §2.1. | CMTAT `burnAndMint`: caller needs **both** `BURNER_ROLE` and `MINTER_ROLE`. Assign it to a dedicated recovery multisig. | T-RED-02 |
| HK-RED-004 | SHOULD | C | P-FUND, P-DEBT | Redemption requests and cash payment SHOULD be handled off-chain or by a separate redemption module. The base token SHOULD NOT custody cash. | Separation of concerns; neither CMTAT version has a redeem function. | §9.4. | Design review |
| HK-RED-005 | SHOULD | C | P-DEBT | At final redemption the issuer SHOULD burn all outstanding tokens, set `flagRedeemed` (if a debt variant is used), pause, and then deactivate. | Lifecycle closure. | CMTAT `CreditEvents.flagRedeemed`; `deactivateContract`. | T-RED-03 |

### 7.4 Transfer restrictions (TRF)

The controls that make the token *permissioned*. They cover who decides eligibility, how integrators pre-check a transfer, how investor classes and trading venues are handled, and how bypass paths are closed.

| ID | Lvl | Prov. | Applies | Statement | Rationale and source | Design implication | Acceptance / test |
|---|---|---|---|---|---|---|---|
| HK-TRF-001 | MUST | A (AUTH: [26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶13) / B (others) | ALL on public networks | On public-permissionless networks the token MUST be permissioned: every `transfer` MUST check the sender and recipient against an eligibility control, and every `transferFrom` also the spender. | [26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶13 ("permissioned token"); [23EC52 App. A](https://apps.sfc.hk/edistributionWeb/api/circular/openAppendix?lang=EN&refNo=23EC52&appendix=0) (b)(iv) note, (f); [23EC52](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52) ¶31; custodian-side whitelisting, by analogy: [25EC57](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=25EC57) ¶13; [HKMA custody Annex](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20260527-7-EN/20260527-7-EN.pdf) ¶10 (cold-wallet whitelist). | CMTAT Standard + `RuleWhitelist` (P1, `checkSpender` = true), or a RuleEngine with a whitelist rule (P2). The Allowlist variant is an alternative (§10.1). On private-permissioned ledgers, network access control may substitute (decision D-ENG-03). | T-TRF-01 transfer to a non-whitelisted address reverts |
| HK-TRF-002 | MUST | B | ALL | Eligibility (KYC/AML, investor type, PI status, jurisdiction) MUST be determined off-chain by a regulated party. The chain MUST store only list membership per address, with one list or token per investor class (HK-TRF-004). | Privacy (HK-PRV-001); [23EC52 App. A](https://apps.sfc.hk/edistributionWeb/api/circular/openAppendix?lang=EN&refNo=23EC52&appendix=0) (f). | `addAddress(addr)` on the whitelist rule; no attributes on-chain. | T-PRV-01 |
| HK-TRF-003 | MUST | C | ALL | The token MUST expose read-only pre-transfer checks so wallets, VATPs and custodians can simulate a transfer. | Integration ([26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶11). | CMTAT `canTransfer` / `canTransferFrom` (all variants); [ERC-1404](https://github.com/ethereum/EIPs/issues/1404) `detectTransferRestriction` + `messageForTransferRestriction` (RuleEngine variants); [ERC-7943](https://eips.ethereum.org/EIPS/eip-7943) `canSend` / `canReceive` (v3.3.0). In the RuleEngine variants `canSend` and `canReceive` check only the freeze status, not the rule (`ValidationModule._canSend`), so integrators MUST use `canTransfer` / `canTransferFrom`. | T-TRF-02 view result equals actual outcome (differential fuzz) |
| HK-TRF-004 | SHOULD | B | WHS, RTL | Different investor classes (e.g. PI-only vs retail; primary-only vs primary-and-secondary) SHOULD be separate token contracts or separately configured rules, never a holder attribute stored on-chain. | [23EC52](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52) ¶27, ¶32 (selling restrictions); precedent D-06 (class-level transfer rules). | One deployment per class (precedent) or a per-class RuleEngine. | T-TRF-03 |
| HK-TRF-005 | MUST | A-derived ([26EC23](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC23) ¶15(d)) / B | AUTH with secondary trading | Where secondary trading is approved, the whitelist MUST admit the VATP custody and omnibus addresses and permit transfers between primary-register addresses and VATP addresses. Where terms prohibit P2P transfers, transfers between investor addresses MUST revert. | [26EC23](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC23) ¶15(d), fn 8; precedent D-06. | Whitelist entries for venues. A P2P prohibition needs a rule that accepts a transfer when the sender **or** the recipient is a venue or administrator address. Rules v0.7.0 has none: the RuleEngine requires every rule to accept, and `RuleReceiverWhitelist`, `RuleSpenderWhitelist` and `RuleERC2980` each check one side only. Until such a rule exists (§8.9.2), the option is `RuleConditionalTransferLight` in P2, where an operator approves each transfer in advance (mint and burn are exempt). | T-TRF-04 |
| HK-TRF-006 | MUST | C | ALL | A frozen or non-eligible spender MUST NOT be able to move tokens via `transferFrom`. | Bypass prevention. | CMTAT checks spender freeze. `RuleWhitelist` checks the spender only when `checkSpender` is true, so deploy it with `checkSpender` = true. | T-TRF-05 |
| HK-TRF-007 | MUST | B | ALL | Changing the transfer-rule configuration MUST be admin-only and evented. That covers the rule-engine address on the token, and the `allowMint`, `allowBurn` and `checkSpender` settings of the rule. It SHOULD be timelocked and MUST follow change control. | [26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶21 (material change). | CMTAT `setRuleEngine` (`DEFAULT_ADMIN_ROLE`, event `RuleEngine`). `RuleWhitelist` `setAllowMint` / `setAllowBurn` / `setCheckSpender` (rule `DEFAULT_ADMIN_ROLE`; events `AllowMintUpdated`, `AllowBurnUpdated`, `CheckSpenderUpdated`). | T-TRF-06, T-OBS-03 |
| HK-TRF-008 | MUST | C | ALL | Every code path that moves or creates tokens MUST enforce the transfer restrictions. That covers batch transfer, [ERC-1363](https://eips.ethereum.org/EIPS/eip-1363) callbacks, permit, meta-transactions, cross-chain mint/burn, multicall and snapshots. Explicitly privileged enforcement paths (HK-ENF-003) are documented exceptions. | Restriction bypass is the main control failure (T-05). | Prefer variants without unused paths (§10); invariant tests. | T-SEC-03 invariant: a non-eligible address never gains a balance except via documented enforcement |
| HK-TRF-009 | MUST | B | ALL | The whitelist rule MUST be set on the token before the first mint. Detaching or replacing it (`setRuleEngine` to `address(0)` or to another contract) MUST be treated as a material change and alerted. | Detaching the rule makes the token permissionless: CMTAT skips rule checks when the rule-engine address is zero. | Monitor the `RuleEngine` event on the token and the rule's configuration events. | T-OBS-03 |

### 7.5 Freeze and enforcement (ENF)

The powers that let the issuer act on a specific holder's tokens (freeze, partial freeze, forced transfer), and the due-process and logging conditions attached to each.

| ID | Lvl | Prov. | Applies | Statement | Rationale and source | Design implication | Acceptance / test |
|---|---|---|---|---|---|---|---|
| HK-ENF-001 | MUST | A (CMTAT spec §3.1.2) / B | ALL | The token MUST support freezing and unfreezing an address by a dedicated enforcer role, with an event carrying the operator and an opaque reason reference. | CMTAT spec mandatory #12–14; AML controls ([23EC52 App. A](https://apps.sfc.hk/edistributionWeb/api/circular/openAppendix?lang=EN&refNo=23EC52&appendix=0) (f)). | CMTAT `setAddressFrozen` (`ENFORCER_ROLE`, `AddressFrozen(account, isFrozen, enforcer, data)`). | T-ENF-01 |
| HK-ENF-002 | SHOULD | C | ALL except P-PHYS (optional) | The token SHOULD support partial-amount freeze (pledge, court order, pending redemption). A holder MUST NOT be able to move more than `max(0, balance − frozen)`. | CMTAT spec optional #38–40. | CMTAT `ERC20EnforcementModule` (`ERC20ENFORCER_ROLE`). `freezePartialTokens` rejects a frozen amount above the balance; `setFrozenTokens` ([ERC-7943](https://eips.ethereum.org/EIPS/eip-7943), v3.3.0) allows it by design, and the holder can then move only `max(0, balance − frozen)` (`ERC20EnforcementModuleInternal.sol`). Operator tools MUST use `freezePartialTokens`, or check the balance before `setFrozenTokens`. | T-ENF-02 invariant: no account moves more than `max(0, balance − frozen)` |
| HK-ENF-003 | MAY | A-derived / D | Per profile | Forced transfer MAY be enabled only where the legal documents grant the power: court order, statutory transfer, lost-key recovery, compulsory redemption. If enabled: (a) it MUST be restricted to the high-threshold admin or recovery authority; (b) it MUST emit a dedicated event with an opaque legal-basis reference; (c) the destination MUST be an eligible address or burn; (d) it MUST be disclosed in offering documents. | [23EC52 App. A](https://apps.sfc.hk/edistributionWeb/api/circular/openAppendix?lang=EN&refNo=23EC52&appendix=0) (b)(iv) ("transaction reversals"); [HKMA 20240220](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20240220-10-EN/20240220-10-EN.pdf) fn 5; disclosure of admin controls ([23EC52](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52) ¶20(d)). Due process is a legal question (D). | CMTAT `forcedTransfer(from, to, value, data)`, which emits `ForcedTransfer(operator, from, to, value, data)`; only `DEFAULT_ADMIN_ROLE` can call it, and the recovery multisig can use only `burnAndMint`. It **bypasses pause and the transfer validation path** and, in v3.3.0, survives deactivation. The eligible-destination check must be procedural or added. | T-ENF-03 |
| HK-ENF-004 | MUST | B / D | ALL | Every enforcement action (freeze, partial freeze, forced transfer, recovery) MUST follow a documented off-chain procedure: legal basis, approvals, record retention, and holder notification where lawful. | Due process; evidential record. | Runbooks RB-04, RB-05 (§13). | T-OPS-04 tabletop |
| HK-ENF-005 | MUST | C | ALL | Enforcement events MUST be reconstructable into a complete audit log (who, what, when, legal-basis reference). | Supervisory and audit evidence. | Indexer (§9.3). | T-OBS-02 |

### 7.6 Emergency controls and deactivation (EMG)

Controls used in an incident or at end of life: pausing transfers, the exact scope of a pause, and irreversible deactivation. Also covers the speed and authority needed to use them.

| ID | Lvl | Prov. | Applies | Statement | Rationale and source | Design implication | Acceptance / test |
|---|---|---|---|---|---|---|---|
| HK-EMG-001 | MUST | A (CMTAT spec #6–8) / B | ALL | The token MUST support pausing and unpausing holder transfers by a pauser role, with events. | CMTAT spec mandatory; suspension of dealing ([26EC23](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC23) ¶22, fn 5). | CMTAT `PauseModule` (`PAUSER_ROLE`, `Paused` / `Unpaused`). | T-EMG-01 |
| HK-EMG-002 | MUST | D | ALL | The pause scope MUST be documented. If independent pausing of issuance and burning is required, it MUST be implemented as an extension. | CMTAT spec: "up to the issuer to decide whether token creation and deletion … are also affected". In CMTAT, issuer `mint`, `burn` and `forcedTransfer` are **not** blocked by pause (Halborn HAL-01, for mint and burn: status "Future release" in the report, acknowledged by CMTA as a design choice; v3.3.0 documents it in `doc/security/AUDIT.md` NM-20). `forcedTransfer` bypasses pause by design. | Decision D-PRD-04. | T-EMG-02 asserts the documented behaviour |
| HK-EMG-003 | MUST | A (CMTAT spec #9–10) / C (prior pause, admin role) | ALL | The token MUST support irreversible deactivation (end of life, migration, termination). Deactivation MUST require prior pause and the admin role. | CMTAT spec mandatory. | `deactivateContract`. v3.3.0: `IERC8343`; forced transfer, including a burn to `address(0)`, still works afterwards. This departs from CMTAT spec #9 (no creation or cancellation after deactivation); document it. | T-EMG-03 |
| HK-EMG-004 | MUST | B | AUTH with 24/7 trading | Pause and freeze MUST be operable 24/7, with an on-call rota and pre-approved emergency authority. | [26EC23](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC23) ¶20(c) (trading outside Hong Kong hours and at weekends), ¶22 (suspension notification). | Emergency multisig with a low threshold for pause only. | T-OPS-03 drill |
| HK-EMG-005 | SHOULD | C | ALL | Pausing SHOULD be fast (low threshold, no timelock). Unpausing SHOULD require a higher threshold and an incident-closure record. | Asymmetric risk. | Separate `PAUSER_ROLE` holder; unpause through the governance multisig (procedural). | T-GOV-05 |

### 7.7 Roles and governance (GOV)

Who holds which power and how those powers are protected: role separation, the admin key, timelocks, admin rotation, key management and role reconciliation. §8.8 applies these rules to the concrete CMTAT roles.

| ID | Lvl | Prov. | Applies | Statement | Rationale and source | Design implication | Acceptance / test |
|---|---|---|---|---|---|---|---|
| HK-GOV-001 | MUST | C | ALL | The framework MUST implement role-based access control with separate roles for at least: mint, burn, address freeze, partial freeze, pause, documents/metadata, whitelist entries, and rule configuration. | Least privilege. | CMTAT roles plus the rule's roles (§8.8). | T-GOV-01 role matrix test |
| HK-GOV-002 | MUST | C | ALL | `DEFAULT_ADMIN_ROLE` MUST be held only by a high-threshold on-chain multisig or quorum key (MPC or HSM policy). It MUST NOT be used for routine operations, and operational roles MUST be granted to other keys. | In CMTAT, `hasRole` returns true for **every** role if the account holds `DEFAULT_ADMIN_ROLE` (`AccessControlModule.sol`, both versions). Admin compromise therefore means total compromise. | Admin = governance multisig + timelock. | T-GOV-02 |
| HK-GOV-003 | SHOULD | C | ALL | Sensitive administrative actions SHOULD be executed through a timelock with a delay agreed with compliance: role grants, rule-engine change or rule configuration change, upgrade, deactivation, name or symbol change. Emergency pause MUST NOT be timelocked. | Detect-and-respond window; investor notice. | Not built into CMTAT; use an external timelock contract as admin. | T-GOV-03 |
| HK-GOV-004 | MUST | C | ALL | Admin transfer MUST be a two-step, documented procedure: grant the new admin, verify, then revoke the old admin. Role revocation MUST be tested before go-live. | OZ `AccessControlUpgradeable` (used by CMTAT) has no built-in two-step admin transfer. | Runbook RB-02. | T-GOV-04 |
| HK-GOV-005 | MUST | A-derived / B | ALL | Keys for administrative roles MUST be generated, stored and backed up under a documented key-management policy (HSM or MPC, offline generation where practicable, multi-party control), with loss and compromise procedures. | [23EC52 App. A](https://apps.sfc.hk/edistributionWeb/api/circular/openAppendix?lang=EN&refNo=23EC52&appendix=0) (b)(iv) (private-key controls); [23EC52](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52) ¶20(d) fn 5 ("loss of administrative cryptographic keys"); [HKMA custody Annex](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20260527-7-EN/20260527-7-EN.pdf) ¶11(a); [26EC31](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC31) ¶21(c) as baseline; [25EC44](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=25EC44) ¶2–5, ¶28 (VATP custody, by analogy). | Custody provider or HSM; key ceremony records. | Key-ceremony audit A-03 |
| HK-GOV-006 | MUST | C | ALL | The role inventory MUST be reconciled at least monthly, and on every change, against `RoleGranted` / `RoleRevoked` events. | Detect drift and unauthorised grants. | Indexer report. | T-OBS-04 |

**Why governance is designed this way.** One CMTAT property shapes this whole group: the default admin implicitly holds every role (HK-GOV-002). Splitting the operational roles across separate keys limits what each operational key can do if it is compromised, but it does nothing to limit the admin. Two rules follow:

- the admin must be the hardest key to use (high threshold, timelock, no routine use);
- the actions that must be fast (pause, freeze) belong to separate, lower-threshold keys, which is acceptable because those actions are reversible and move no assets.

Role reconciliation (HK-GOV-006) checks after the fact that this split still holds on-chain.

### 7.8 Upgradeability and immutability (UPG)

Whether the code can change after deployment and, if it can, under which controls. The default is an immutable contract, replaced by migration and re-issue.

| ID | Lvl | Prov. | Applies | Statement | Rationale and source | Design implication | Acceptance / test |
|---|---|---|---|---|---|---|---|
| HK-UPG-001 | MUST | B | ALL | The deployment model (immutable or upgradeable, and the proxy pattern) MUST be decided explicitly, recorded, and disclosed in product documents. | Disclosure of the tokenisation arrangement ([26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶17); key administrative controls ([23EC52](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52) ¶20(d)). | Decision D-ENG-01. | Doc review |
| HK-UPG-002 | SHOULD | C | ALL (default) | The default SHOULD be an **immutable** (standalone) deployment, with migration by pause → record date → new deployment → re-issue from the register → deactivate the old contract. | Smaller admin attack surface. Upgrade is likely a "material change" ([26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶21). Burn and re-issue is SFC-recognised (fn 3). CMTAT v3.2→v3.3 upgrades need a reinitializer and document re-registration (`doc/technical/breaking-changes.md`), so upgrades are not free. | CMTAT `*Standalone*` variants. | T-UPG-01 migration rehearsal on a testnet |
| HK-UPG-003 | MUST (if upgradeable) | B / C | Where chosen (EVM binding: proxy patterns) | If upgradeable, all of the following apply. (a) The upgrade authority MUST be separate from token operational roles; a transparent proxy with a dedicated ProxyAdmin is preferred over UUPS, where the admin is the upgrader. (b) Upgrades MUST be timelocked with a delay at least as long as the notice period agreed with the regulator and investors. (c) Storage layout MUST be checked ([ERC-7201](https://eips.ethereum.org/EIPS/eip-7201) namespaces). (d) Every new implementation MUST be independently audited before activation. | [26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶21; [HKMA DLT Annex](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20240416-2-EN/20240416-2-EN.pdf) item 3 fn 2 (backward compatibility, data migration); CMTAT README notes UUPS has "no segregation between contract rights (admin) and the proxy". | CMTAT `*Upgradeable*` (transparent/beacon) or `CMTATUpgradeableUUPS` (`PROXY_UPGRADE_ROLE`). | T-UPG-02 storage-layout diff; T-UPG-03 |
| HK-UPG-004 | MUST | C | Upgradeable (EVM binding) | Implementation contracts MUST be locked against initialisation (`_disableInitializers`), and proxies MUST be initialised atomically at deployment. | Front-running initialisation. | CMTAT implementations call `_disableInitializers()` (AUDIT.md NM-1). | T-UPG-04 |
| HK-UPG-005 | MUST | A (AUTH) | AUTH | Any upgrade, rule-engine replacement, chain change or migration MUST be assessed as a potential "material change to the tokenisation arrangements" requiring prior SFC consultation, and possibly approval, before execution. | [26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶21; [26EC23](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC23) ¶26. | Change-control gate in the runbook. | Process audit |

### 7.9 Legal and product documents (DOC)

How the token links to the legal documents that define the rights it represents, and how those links are kept accurate and free of personal data.

| ID | Lvl | Prov. | Applies | Statement | Rationale and source | Design implication | Acceptance / test |
|---|---|---|---|---|---|---|---|
| HK-DOC-001 | MUST | A (CMTAT spec §3.1.1) / B | ALL | The token MUST reference the legally required documentation (terms, prospectus or offering circular, KFS where applicable) by URI and cryptographic hash. | CMTAT spec attribute "Reference to legally required documentation"; disclosure ([26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶17). | v3.3.0: `setTerms` (`ExtraInformationModule`) and native [ERC-1643](https://github.com/ethereum/EIPs/issues/1643) `setDocument(bytes32 name, string uri, bytes32 hash)` (`DOCUMENT_ROLE`). v3.0.0: `terms` in-token; [ERC-1643](https://github.com/ethereum/EIPs/issues/1643) only via an external (unaudited) DocumentEngine. | T-DOC-01 hash equals the published document |
| HK-DOC-002 | MUST | C | ALL | Document updates MUST emit events. Version history MUST be kept in the authoritative off-chain repository, which MUST be identified in the documents. | Integrity verification. | `DocumentUpdated` / `DocumentRemoved`, `Terms` events. | T-DOC-02 |
| HK-DOC-003 | MUST NOT | B | ALL | Documents referenced on-chain MUST NOT contain personal data. Non-public documents MUST be referenced by hash only, with access-controlled URIs. | Privacy ([23EC52 App. A](https://apps.sfc.hk/edistributionWeb/api/circular/openAppendix?lang=EN&refNo=23EC52&appendix=0) (e)). | Review gate before `setDocument`. | Doc review |

### 7.10 Lifecycle and corporate actions (LCA)

Events during the life of the instrument: record dates, distributions, debt data and credit events, holder lists and NAV publication. Most are optional, or are deliberately kept out of the base token.

| ID | Lvl | Prov. | Applies | Statement | Rationale and source | Design implication | Acceptance / test |
|---|---|---|---|---|---|---|---|
| HK-LCA-001 | MAY | C | P-DEBT, P-EQ, P-RCV | On-chain balance snapshots MAY be provided through a separate module when record-date entitlements must be computed on-chain. Otherwise the off-chain register computes entitlements. | CMTAT spec optional #15–20. | v3.3.0: only the Snapshot, Debt and DebtEngine variants plus the external SnapshotEngine (unaudited). v3.0.0: SnapshotEngine hook in all non-Light variants. | T-LCA-01 |
| HK-LCA-002 | SHOULD NOT | C | ALL | The base token SHOULD NOT pay distributions (coupons, dividends). A separate distribution module or off-chain paying agent SHOULD be used. | Separation; cash-leg risk. | IncomeVault exists as an **unaudited prototype**; not recommended for P1. | Design review |
| HK-LCA-003 | SHOULD | C | P-DEBT | Debt instruments SHOULD publish key instrument data and credit events (default, redeemed, rating), or reference them in the terms. | CMTAT spec debt attributes and #33–36. | CMTAT Debt / DebtEngine variants (`DEBT_ROLE`; payload-less log events). | T-LCA-02 |
| HK-LCA-004 | MAY | C | ALL | On-chain holder enumeration MAY be enabled. If it is, reads MUST be paginated and bounded. | Holder lists aid reconciliation but increase gas and privacy exposure. | v3.3.0 `HolderListModule`: `holders()` is unbounded, so use `holdersInRange` (CHANGELOG security note). | T-LCA-03 |
| HK-LCA-005 | MUST | B | AUTH | If NAV or price data is published on-chain, its source and update frequency MUST be disclosed, and it MUST NOT be the sole price reference for dealing. | [26EC23](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC23) ¶20 (iNAV with data source and update frequency). | Off-chain iNAV; any on-chain oracle is outside the base token. | Doc review |

### 7.11 Settlement integration (STL)

How the token relates to the cash leg: where finality sits, how a DvP component must be built if one is needed, which cash tokens are acceptable, and when minting and burning happen relative to payment.

| ID | Lvl | Prov. | Applies | Statement | Rationale and source | Design implication | Acceptance / test |
|---|---|---|---|---|---|---|---|
| HK-STL-001 | MUST | A ([23EC52](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52) ¶20(a); [26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶17(a)) | ALL | Product documents MUST state whether on-chain or off-chain settlement is final. The token contract and its documentation MUST NOT claim legal settlement finality beyond what the legal model provides. | Direct disclosure requirement; [HKMA DLT Annex](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20240416-2-EN/20240416-2-EN.pdf) item 4. | Precedent D-06: the off-chain register prevails. | Doc review |
| HK-STL-002 | MUST (if in scope) | C | WHS, P-DEBT | DvP or escrow, if implemented, MUST be a separate contract that is atomic, supports timeout and cancellation, holds no discretionary admin power over escrowed assets, and has its own threat model and audit. | Base-token minimalism. | Out of P1 scope. | — |
| HK-STL-003 | SHOULD | B | ALL | Cash-leg tokens SHOULD be licensed stablecoins (Cap. 656) or tokenised deposits. Integrations MUST NOT assume uniform [ERC-20](https://eips.ethereum.org/EIPS/eip-20) behaviour of the cash token (pausing, blacklists, fees, decimals). | [26PR59](https://apps.sfc.hk/edistributionWeb/gateway/EN/news-and-announcements/news/doc?refNo=26PR59); [26EC31](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC31) ¶2; [26EC26](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC26); EnsembleTX (R-16). | Adapter per cash token. | T-STL-01 (if in scope) |
| HK-STL-004 | SHOULD | C | P-FUND | Primary-market minting SHOULD occur only after the administrator confirms cash settlement. Redemption burns SHOULD occur when the redemption is accepted, with payment tracked off-chain. | Avoid unfunded tokens. | Workflow §9.4. | T-OPS-02 |

### 7.12 Custody and recovery (CUS)

How tokens are held (directly, through a custodian or through a nominee) and how a holder gets tokens back after a lost or compromised key.

| ID | Lvl | Prov. | Applies | Statement | Rationale and source | Design implication | Acceptance / test |
|---|---|---|---|---|---|---|---|
| HK-CUS-001 | MUST | A-derived / B | ALL | A documented lost-key and compromised-wallet procedure MUST exist: freeze the affected address → verify identity off-chain → recover via forced transfer or burn-and-re-issue to a newly verified eligible address. | [26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) fn 3; [HKMA custody Annex](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20260527-7-EN/20260527-7-EN.pdf) ¶9 ("permissioned tokens with access controls … may enable recovery of lost assets"). | CMTAT `setAddressFrozen` + `forcedTransfer` or `burnAndMint`. | T-CUS-01 recovery drill |
| HK-CUS-002 | MUST | B | ALL | Recovery MUST require off-chain identity re-verification and multi-party approval, and MUST be logged (HK-ENF-004). | Social-engineering risk (T-12). | Runbook RB-05. | T-CUS-01 |
| HK-CUS-003 | MUST | B | ALL | The holding model MUST be defined per product: direct wallet, custodian, nominee or omnibus (e.g. distributor). The whitelist MUST support custodian and omnibus addresses. | [23EC52 App. B](https://apps.sfc.hk/edistributionWeb/api/circular/openAppendix?lang=EN&refNo=23EC52&appendix=0); precedent D-06 (distributor nominee). | Whitelist governance for institutional addresses. | T-TRF-04 |
| HK-CUS-004 | SHOULD | B (by analogy with [HKMA custody Annex](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20260527-7-EN/20260527-7-EN.pdf) ¶10, which concerns the custodian\'s cold-wallet whitelist) | ALL | Whitelist changes for custodian and venue addresses SHOULD follow stringent change control (dual approval, monitoring). | [HKMA custody Annex](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20260527-7-EN/20260527-7-EN.pdf) ¶10 ("stringent controls and oversight on any change to the cold wallet whitelist", by analogy). | `ADDRESS_LIST_ADD_ROLE` for these entries behind a multisig, or an off-chain dual approval before the service adds them; alerting. | T-OBS-03 |

### 7.13 Privacy (PRV)

Keeping personal data off a public ledger: what may appear in storage, events and reference fields, and how the choice of network is justified against the product's privacy needs.

| ID | Lvl | Prov. | Applies | Statement | Rationale and source | Design implication | Acceptance / test |
|---|---|---|---|---|---|---|---|
| HK-PRV-001 | MUST NOT | B | ALL | Personal data MUST NOT be stored on-chain. This covers names, identity numbers, contact details, investor-classification attributes, and nationality or jurisdiction per holder. | [23EC52 App. A](https://apps.sfc.hk/edistributionWeb/api/circular/openAppendix?lang=EN&refNo=23EC52&appendix=0) (e); [26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶12; PDPO (statutory text not verified; subject to counsel). | Pseudonymous addresses; off-chain identity registry. | T-PRV-01 static scan of all calldata and events in tests |
| HK-PRV-002 | MUST | C | ALL | `bytes data` and string fields (`information`, freeze or enforcement `data`, `Mint` data) MUST contain only opaque references, such as random case IDs. | Event logs are permanent and public. | Operator-tool validation. | T-PRV-02 |
| HK-PRV-003 | SHOULD | D | ALL | Hashes of personal data SHOULD NOT be used as references. Use random identifiers, because hashes may still be personal data. | Re-identification risk (subject to counsel). | Reference generator. | Design review |
| HK-PRV-004 | MUST | B | ALL | The network choice (public vs permissioned vs confidential) MUST be justified against the product's privacy requirements. | [HKMA DLT Annex](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20240416-2-EN/20240416-2-EN.pdf) item 2 (permissionless networks "may not be a natural first choice" for sensitive data); [23EC52](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52) ¶9. | Decision D-ENG-03. | Doc review |

### 7.14 Interoperability (INT)

Which external standards the token exposes to other systems, and which features (bridges, meta-transactions, permit, callbacks) stay disabled unless there is a documented need.

| ID | Lvl | Prov. | Applies | Statement | Rationale and source | Design implication | Acceptance / test |
|---|---|---|---|---|---|---|---|
| HK-INT-001 | SHOULD | C | ALL (EVM binding) | The token SHOULD advertise supported interfaces via [ERC-165](https://eips.ethereum.org/EIPS/eip-165). | Integrator detection. | v3.3.0 advertises [ERC-7943](https://eips.ethereum.org/EIPS/eip-7943), [ERC-1643](https://github.com/ethereum/EIPs/issues/1643), [ERC-8343](https://github.com/ethereum/ERCs/pull/1900), [ERC-5679](https://eips.ethereum.org/EIPS/eip-5679), etc. (§8). | T-INT-01 |
| HK-INT-002 | MUST NOT | C | ALL (base) | Cross-chain or bridge functionality MUST NOT be enabled in the base scope. If later required, it MUST be separately threat-modelled, with supply reconciliation across chains. | Bridge risk; supply integrity. | The Standard variant contains [ERC-7802](https://eips.ethereum.org/EIPS/eip-7802) and CCIP code: never grant `CROSS_CHAIN_ROLE`; never set a CCIP admin. | T-INT-02 role absent / functions revert |
| HK-INT-003 | SHOULD NOT | C | ALL (EVM binding) | Meta-transactions ([ERC-2771](https://eips.ethereum.org/EIPS/eip-2771)) SHOULD NOT be enabled unless required. If enabled, the forwarder MUST be audited and MUST NOT hold any role (in particular `CROSS_CHAIN_ROLE`). | AUDIT.md NM-4. | The forwarder is fixed at construction in CMTAT. Pass `address(0)` as the forwarder to both the token and `RuleWhitelist` (which has its own `forwarderIrrevocable`); CMTAT documents `address(0)` as disabling [ERC-2771](https://eips.ethereum.org/EIPS/eip-2771) (`doc/technical/erc7551.md`), and the code confirms it: OpenZeppelin `ERC2771Context.isTrustedForwarder` compares the caller with the stored forwarder, so with `address(0)` no call is ever treated as forwarded (OpenZeppelin upgradeable `14f52c5` for the token, OpenZeppelin `cab1993` for the rule, both as pinned in the submodule). | T-INT-03 |
| HK-INT-004 | MAY | C | ALL (EVM binding) | [ERC-2612](https://eips.ethereum.org/EIPS/eip-2612) permit and [ERC-1363](https://eips.ethereum.org/EIPS/eip-1363) callbacks MAY be enabled. If they are, they MUST pass the same validation as `approve` and `transfer` (HK-TRF-008). | Bypass and reentrancy surface. | v3.3.0 Permit and [ERC-1363](https://eips.ethereum.org/EIPS/eip-1363) variants; `ValidationModuleAllowance`. | T-SEC-03 |

### 7.15 Observability (OBS)

What the token must emit and what the operator must watch, so that every privileged action is visible and the ledger can be reconciled with the register.

| ID | Lvl | Prov. | Applies | Statement | Rationale and source | Design implication | Acceptance / test |
|---|---|---|---|---|---|---|---|
| HK-OBS-001 | MUST | C | ALL | Events MUST be emitted for: mint, burn, freeze/unfreeze, partial freeze/unfreeze, forced transfer, pause/unpause, deactivation, role changes, rule-engine and rule configuration, whitelist entries, metadata and document updates. | Auditability. | CMTAT events (§8.6, row 41 "Events for sensitive actions"). | T-OBS-01 every privileged function emits |
| HK-OBS-002 | MUST | A-derived ([23EC52 App. A](https://apps.sfc.hk/edistributionWeb/api/circular/openAppendix?lang=EN&refNo=23EC52&appendix=0) (c)(iii)) | ALL | An independent indexer MUST reconcile on-chain total supply and balances (and frozen amounts) with the register at least daily and at every dealing cut-off. Breaks MUST raise an incident. | Regular reconciliation between extrinsic-rights records and ledger tokens. | §9.3. | T-OPS-02 |
| HK-OBS-003 | MUST | C | ALL | Privileged-role transactions MUST be monitored in real time and alerted to independent staff. | Detect key compromise (T-01). | Monitoring service. | T-OBS-03 |

### 7.16 Security assurance (SEC)

Assurance needed before and after deployment: an independent audit, disclosure of audit status, invariant tests, static analysis, review of external calls, and toolchain compatibility.

| ID | Lvl | Prov. | Applies | Statement | Rationale and source | Design implication | Acceptance / test |
|---|---|---|---|---|---|---|---|
| HK-SEC-001 | MUST | A / C (A for the audit itself: [23EC52 App. A](https://apps.sfc.hk/edistributionWeb/api/circular/openAppendix?lang=EN&refNo=23EC52&appendix=0) (b)(i); [26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶14 fn 5, ¶15; [HKMA 20240220](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20240220-10-EN/20240220-10-EN.pdf)) | ALL | An independent smart-contract audit of the **exact code and configuration to be deployed** (token, rule engine, rules and any modules) MUST be completed and findings resolved before production. Automated or AI tools and coverage MUST NOT be represented as an audit. | Audit "with a high level of confidence". CMTAT v3.3.0, RuleEngine v3.0.0-rc7 and Rules v0.7.0 are not independently audited. | Audit procurement A-01. | Audit report on file |
| HK-SEC-002 | MUST | A ([23EC52](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52) ¶20(c); [HKMA 20240220](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20240220-10-EN/20240220-10-EN.pdf) (B)) | ALL | Audit status MUST be disclosed to clients and investors. | Direct disclosure item. | Offering-document section. | Doc review |
| HK-SEC-003 | MUST | C | ALL | Invariant tests MUST cover at least: (1) Σ balances = `totalSupply`; (2) no account moves more than `max(0, balance − frozen)`, and no transfer from, to or by a frozen account; (3) no non-eligible holder gains a balance except via documented enforcement; (4) no transfer while paused; (5) supply changes only via mint, burn or `forcedTransfer` to `address(0)`. | Core safety properties. | Foundry or Echidna/Medusa. | T-SEC-01..05 |
| HK-SEC-004 | SHOULD | C | ALL | Static analysis and fuzzing SHOULD run in CI, with every finding triaged and recorded. | Defence-in-depth. | Slither, Aderyn (as used by CMTAT). | CI evidence |
| HK-SEC-005 | MUST | C | ALL | All external calls (rule engine, snapshot engine, [ERC-1363](https://eips.ethereum.org/EIPS/eip-1363) receivers) MUST be reviewed for reentrancy and failure modes. External engines MUST be treated as trusted, audited components under the same change control. | v3.3.0 added `ReentrancyGuardTransient` on the RuleEngine path in some variants only. | P1 has one external call, token → `RuleWhitelist.transferred`, wrapped in `nonReentrant` in `CMTATStandardStandalone`. Add no other external engine in P1. | T-SEC-06 |
| HK-SEC-006 | MUST | C | ALL (EVM binding) | The compiler version and EVM target MUST be supported by the target chain. | v3.3.0 targets the `osaka` EVM (solc 0.8.38); v3.0.0 targets `prague` (solc 0.8.30). | Verify chain hard-fork support. | T-SEC-07 deployment dry-run |

### 7.17 Operations (OPS)

Operational duties around the token: runbooks, chain migration, deployment review, staffing, regulator consultation and fork handling.

| ID | Lvl | Prov. | Applies | Statement | Rationale and source | Design implication | Acceptance / test |
|---|---|---|---|---|---|---|---|
| HK-OPS-001 | MUST | A-derived ([23EC52 App. A](https://apps.sfc.hk/edistributionWeb/api/circular/openAppendix?lang=EN&refNo=23EC52&appendix=0) (d); [26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶12) | ALL | Runbooks MUST exist and be rehearsed for: deployment, role assignment, pause, freeze, forced transfer, recovery, migration, deactivation, chain outage, chain fork, key compromise. | BCP requirement; DLT events ([23EC52](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52) fn 5). | §13. | T-OPS-01..05 |
| HK-OPS-002 | MUST | A-derived ([23EC52 App. A](https://apps.sfc.hk/edistributionWeb/api/circular/openAppendix?lang=EN&refNo=23EC52&appendix=0) (d)) | ALL | A chain-migration plan MUST exist: redeploy on another chain and re-issue from the register. | "Redeployment plans to migrate DLT-related records to a different blockchain". | Off-chain register makes this feasible. | T-UPG-01 |
| HK-OPS-003 | MUST | C | ALL | Deployment parameters MUST be four-eyes reviewed and recorded, and source code MUST be verified on a public explorer or verifier (where the network is public). | Precedent D-06 is Sourcify-verified; transparency. | Deployment checklist. | Checklist |
| HK-OPS-004 | MUST | A ([26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶19) | AUTH | At least one competent staff member MUST operate or supervise the tokenisation arrangement. | Direct requirement. | Staffing. | Process audit |
| HK-OPS-005 | MUST | A ([26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶20–21; [23EC52](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52) ¶35) | AUTH, TS | Prior consultation or notification with the SFC (and the HKMA for registered institutions) MUST be completed before launch and before material changes. | Direct requirement. | Regulatory workstream. | Process audit |
| HK-OPS-006 | MUST | B | ALL | A chain-fork and reorganisation policy MUST define the canonical chain, the confirmation depth used for register updates, and the handling of reorged transactions. | [23EC52](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52) fn 5 (forks), App. A (b)(ii) (51% attack, finality). | Indexer confirmation depth. | T-OPS-05 |

### Main Hong Kong references for §7

The Hong Kong sources cited most often in the *Rationale and source* column. Paragraph numbers are given in each requirement.

- [SFC circular 23EC52 (2 Nov 2023), tokenised securities-related activities](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52): ¶9, ¶20 and fn 5, ¶27, ¶31, ¶32, ¶35.
- [23EC52 Appendix (Parts A and B)](https://apps.sfc.hk/edistributionWeb/api/circular/openAppendix?lang=EN&refNo=23EC52&appendix=0): Part A (b)(i) audit, (b)(iv) mint/burn/reversal controls, (c)(iii) reconciliation, (d) BCP and migration, (e) privacy, (f) AML transfer controls; Part B custody.
- [SFC circular 26EC22 (revised 20 Apr 2026), tokenisation of SFC-authorised investment products](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22): ¶10–21 and fn 2, 3, 5.
- [SFC circular 26EC23 (20 Apr 2026), secondary trading of tokenised SFC-authorised products](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC23): ¶15(d), ¶20, ¶22, ¶26, fn 5, fn 8.
- [SFC circular 25EC57 (3 Nov 2025), expansion of VATP products and services](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=25EC57): ¶13 whitelisting of client wallet addresses as a VATP custody safeguard.
- [SFC circular 26EC31 (revised 27 May 2026), funds with virtual-asset exposure](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC31): ¶2 cash-leg exclusion, ¶21(c) key management.
- [HKMA, Sale and distribution of tokenised products (20 Feb 2024)](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20240220-10-EN/20240220-10-EN.pdf): audits and administrative controls for bank-distributed tokenised products.
- [HKMA custody guidance Annex (27 May 2026)](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20260527-7-EN/20260527-7-EN.pdf): ¶9 recovery of lost assets, ¶10 cold-wallet whitelist change control (cited by analogy), ¶11(a) key generation.
- [HKMA, Risk management considerations related to the use of DLT (16 Apr 2024)](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20240416-1-EN/20240416-1-EN.pdf): smart-contract fitness, finality, interoperability, key management.

---

## 8. Comparison with the CMTAT standard and analysis of the CMTAT EVM implementation

This section has two parts. **Part A (§8.1–§8.4)** compares the Hong Kong requirements of §7 with the **CMTAT standard** itself: the chain-agnostic functional specification published by CMTA. That comparison holds whatever the ledger: EVM, Tezos, Solana, Aztec, Canton or any other. **Part B (§8.5–§8.9)** analyses the **CMTAT EVM implementation** (Solidity), comparing [ERC-20](https://eips.ethereum.org/EIPS/eip-20), the standard, CMTAT v3.0.0 and CMTAT v3.3.0 feature by feature. It ends with the role map of the recommended EVM configuration and, in §8.9, with potential improvements to CMTAT, among them on-chain NAV data.

### Part A: chain-agnostic comparison with the CMTAT standard

Part A uses only the CMTA documents (functional specification and equivalency template), never the code. Its conclusions therefore hold on any ledger.

### 8.1 Method and sources

The comparison reads the standard as a list of functions, not as code. Each Hong Kong requirement is mapped to the function(s) of the standard that serve it, and the result says how far the standard alone covers the requirement. Because nothing in Part A depends on a programming language or a ledger, it can be reused for a non-EVM implementation. It is the Hong Kong layer that sits on top of a CMTAT equivalency assessment.

| Source | Version | Location |
|---|---|---|
| *CMTAT Framework: Blockchain agnostic functional specifications* | June 2026 (functions #1–42) | `submodule/cmtat-analysis/EVM/CMTAT-equivalency-assessment/doc/cmtat-framework-functional-specifications-june-2026.pdf` |
| *CMTAT Equivalency Assessment Criteria* (template for assessing an implementation against the standard) | Template v0.4.0 (`README.md` at commit `bac6380`); PDF v0.3.0 | `submodule/cmtat-analysis/EVM/CMTAT-equivalency-assessment/README.md` and `specification/CMTAT_Equivalency_Assessment_Specificationv0.3.0.pdf` |

Column meanings in §8.2:

- **Std #**: function number in the functional specification (*attr.* = token attribute in spec §3.1.1).
- **EQA #**: criterion number in the equivalency template (61 criteria). Implementations on any ledger are assessed against these numbers.
- **In standard**: *Mandatory*, *Optional*, or *Not in standard*.
- **Coverage**: how far the standard alone meets the Hong Kong requirement:
  - *Covered*: the standard's function meets the requirement.
  - *Partial*: the function exists, but Hong Kong needs more, such as a stricter level, a control around the function, or a disclosure.
  - *Not covered*: the standard is silent; the requirement must be met by the implementation, an extra module or an off-chain process.
- **Layer options**: where the function can live on any ledger, using the vocabulary of the equivalency template:
  - `ledger`: a native feature of the ledger;
  - `contract`: smart contract;
  - `off-chain`: a component outside the ledger.

Two points about the CMTA documents are worth knowing:

- **Access control.** The functional specification lists the Authorization module (#24–26) as *optional*. The equivalency template counts the matching criteria (29–31) among its 19 *mandatory* criteria. This specification follows the stricter reading: HK-GOV-001 is a MUST.
- **Freeze as one or two functions.** The template notes that the reference implementation sets and clears the frozen status with a single function, and that other ledgers may split freeze and unfreeze. Both satisfy criteria 19–20.

### 8.2 Chain-agnostic matrix: Hong Kong requirements vs the CMTAT standard

The matrix lists the Hong Kong requirements in the order of the standard's modules. The rows marked *Not in standard* come after them.

| Feature | Std # | EQA # | In standard | HK requirement(s) | HK level | Coverage | What Hong Kong adds to the standard | Layer options |
|---|---|---|---|---|---|---|---|---|
| Name | attr. | 1 | Mandatory | HK-TOK-005 | SHOULD | Covered | Admin-only, evented changes | `contract` / `ledger` |
| Reference to legally required documentation | attr. | 2 | Mandatory | HK-DOC-001..003 | MUST | Partial | A cryptographic hash next to each URI, an evented version history, and no personal data in referenced documents | `contract` + `off-chain` repository |
| Decimals (zero unless fractions are lawful) | #11 + attr. | 3 | Mandatory | HK-TOK-003 | MUST | Covered | Fixed at deployment and immutable | `contract` / `ledger` |
| Ticker symbol, token ID (ISIN or class code) | attr. | 4–5 | Optional | HK-TOK-005 | SHOULD | Covered | — | `contract` / `ledger` |
| Version | — (EQA only) | 6 | Optional | HK-TOK-005 | SHOULD | Covered | — | `contract` / `ledger` |
| Know total supply, know balance, transfer | #1–3 | 7–9 | Mandatory | HK-TOK-001, -002, -004 | MUST | Covered | Use the ledger's standard fungible-token interface ([ERC-20](https://eips.ethereum.org/EIPS/eip-20) on EVM, §8.6) | `contract` / `ledger` |
| Create tokens | #4 | 10 | Mandatory | HK-ISS-001, -002, -003, -005, -007 | MUST / SHOULD | Partial | A dedicated minter role, an eligible recipient, maker-checker approval, minting only after the register entry exists, and a reference on each mint | `contract` + `off-chain` workflow |
| Supply cap | — | — | Not in standard | HK-ISS-004 | SHOULD (fixed-size) | Not covered | Over-issuance defence for fixed-size instruments | `contract` (rule) |
| Cancel tokens | #5 | 11 | Mandatory | HK-RED-002, -005 | MUST | Covered | Issuer burn only, under a burner role | `contract` / `ledger` |
| Redemption workflow and extinguishment of rights | — | — | Not in standard | HK-RED-001, -004, HK-STL-004 | MUST / SHOULD | Not covered | The documents must say which event ends the holder's rights; cash is handled off-chain | `off-chain` |
| User-approved cancellation (self-burn) | #41 | 12 | Optional | HK-RED-002 | MUST NOT (default) | Covered | Disabled unless the terms allow self-cancellation | `contract` |
| Atomic burn-and-mint | spec §2.1 | — | Optional (multicall, `burnAndMint`, or native batching) | HK-RED-003, HK-CUS-001 | SHOULD | Covered | Reserved to a recovery authority | `contract` / `ledger` (atomic batch) |
| Approve (delegated transfer) | #42 | 13 | Optional, "strongly recommended" | HK-TRF-006, HK-INT-004 | MUST (spender checked) | Partial | A frozen or non-eligible spender must not move tokens | `contract` / `ledger` |
| Pause, unpause, know pause status | #6–8 | 14–16 | Mandatory | HK-EMG-001, -004, -005 | MUST | Covered | 24/7 operability; fast pause, slower unpause | `contract` / `ledger` |
| Pause scope for issuer mint and burn | #6 ("up to the issuer") | — | Issuer choice | HK-EMG-002 | MUST (documented) | Partial | The chosen scope must be documented and tested | `contract` |
| Deactivate, know deactivate status | #9–10 | 17–18 | Mandatory | HK-EMG-003, HK-RED-005, HK-OPS-002 | MUST | Covered | Used as the last step of maturity and migration | `contract` / `ledger` |
| Freeze, unfreeze, know frozen status | #12–14 | 19–21 | Mandatory | HK-ENF-001, -004, -005 | MUST | Partial | An opaque reason reference on each action, documented due process, and a reconstructable log | `contract` / `ledger` |
| Enforce a transfer (forced transfer) | #37 | 22 | Optional | HK-ENF-003, HK-CUS-001 | MAY (legal basis) | Partial | Only with a legal basis in the documents; high-threshold authority; eligible destination; dedicated event; disclosure | `contract` / `ledger` (e.g. clawback) |
| Partial freeze, active and frozen balance | #38–40 | 23–25 | Optional | HK-ENF-002 | SHOULD | Covered | Invariant: frozen amount never exceeds the balance | `contract` |
| Conditional transfer request and approval | #21–22 | 26–27 | Optional | HK-TRF-004, -005 | SHOULD / MUST (if secondary trading) | Partial | Venue-only and no-P2P rules per investor class ([26EC23](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC23) ¶15(d)) need rule-based checks, not only per-transfer approval | `contract` (rules) / `off-chain` approval |
| Assign to whitelist | #23 | 28 | **Optional** | HK-TRF-001, -002, -009, HK-CUS-003, -004 | **MUST** on public-permissionless networks | Partial | Stricter level ([26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶13 "permissioned token"); sender, receiver and spender all checked; eligibility decided off-chain; only a flag on-chain; whitelist active before the first issuance; change control on custodian and venue entries | `contract` / `ledger` (authorisation flags) + `off-chain` eligibility |
| Pre-transfer check (read-only) | — (EQA restriction guideline: read path, non-numbered) | — | Not in standard | HK-TRF-003 | MUST | Not covered | Wallets, custodians and VATPs must be able to simulate a transfer | `contract` / `ledger` |
| No bypass of restrictions | — | — | Not in standard | HK-TRF-008 | MUST | Not covered | Every path that moves value passes the same checks, except documented enforcement | `contract` |
| Grant role, revoke role, role attribution | #24–26 | 29–31 | Optional (spec) / **Mandatory** (EQA) | HK-GOV-001 | MUST | Covered | — | `contract` / `ledger` (multisig, account authorities) |
| Admin protection: threshold, timelock, two-step transfer, key management, role reconciliation | spec §2.7 (governance at token level, delegable) | — | Not in standard | HK-GOV-002..006 | MUST / SHOULD | Not covered | HK-GOV-002..006 (§7); EVM role map in §8.8 | `contract` + `off-chain` |
| Snapshot | #15–20 | 32–37 | Optional | HK-LCA-001 | MAY | Covered | Off-chain register by default | `contract` / `off-chain` |
| Distribution | #27–32 | 38–43 | Optional | HK-LCA-002 | SHOULD NOT (in base) | Covered (as option) | Kept out of the base token; paying agent off-chain | `off-chain` (default) |
| Credit events | #33–36 | 44–47 | Optional | HK-LCA-003 | SHOULD (P-DEBT) | Covered | — | `contract` |
| Debt attributes | attr. (debt) | 48–61 | Optional | HK-LCA-003 | SHOULD (P-DEBT) | Covered | — | `contract` / `off-chain` (terms) |
| NAV / price data | — | — | Not in standard | HK-TOK-006, HK-LCA-005 | SHOULD NOT / MUST | Not covered | No NAV arithmetic in the base token; disclosed source if published | `off-chain` |
| Holder enumeration | — | — | Not in standard | HK-LCA-004 | MAY | Not covered | Bounded reads if enabled | `contract` / `off-chain` indexer |
| Events and audit trail | — | — | Not in standard | HK-ISS-005, HK-OBS-001..003 | MUST | Not covered | Every privileged action emits a record; independent monitoring | `contract` / `ledger` + `off-chain` indexer |
| Register reconciliation | — | — | Not in standard | HK-OBS-002, HK-ISS-007 | MUST | Not covered | Daily and cut-off reconciliation with the golden-source register | `off-chain` |
| Upgrade and migration | — (spec §4.1: proxies are platform-specific) | — | Not in standard | HK-UPG-001..005, HK-OPS-002 | MUST / SHOULD | Not covered | Immutable by default; migration by deactivate and re-issue (uses #9 and #4) | `contract` / `off-chain` |
| Privacy of on-chain data | #14 note (visibility on private ledgers) | — (EQA privacy guideline) | Partly | HK-PRV-001..004 | MUST / MUST NOT | Partial | No personal data in state, events or reference fields; justified network choice | `ledger` + `off-chain` |
| Security audit | spec §2.4 (users must check audit status) | — | Disclaimer only | HK-SEC-001, -002 | MUST | Partial | An independent audit of the exact code and configuration before production, disclosed to investors | `off-chain` (assurance) |
| Cross-chain transfer | — (EQA cross-chain guideline) | — | Not in standard | HK-INT-002 | MUST NOT (base) | n/a | Excluded from the base scope | — |
| Gasless / fee payer | spec §4.1 (EVM feature) | — (EQA extended) | Not in standard | HK-INT-003 | SHOULD NOT | n/a | Disabled unless needed | — |
| Settlement (DvP), cash leg | — | — | Not in standard | HK-STL-001..004 | MUST / SHOULD | Not covered | Finality disclosure; separate DvP component if any | `off-chain` / separate `contract` |

### 8.3 Coverage summary

The 39 rows of §8.2 break down as follows:

| Coverage | Rows | Features |
|---|---:|---|
| Covered | 16 | Name; Decimals (zero unless fractions are lawful); Ticker symbol, token ID (ISIN or class code); Version; Know total supply, know balance, transfer; Cancel tokens; User-approved cancellation (self-burn); Atomic burn-and-mint; Pause, unpause, know pause status; Deactivate, know deactivate status; Partial freeze, active and frozen balance; Grant role, revoke role, role attribution; Snapshot; Distribution; Credit events; Debt attributes |
| Partial | 10 | Reference to legally required documentation; Create tokens; Approve (delegated transfer); Pause scope for issuer mint and burn; Freeze, unfreeze, know frozen status; Enforce a transfer (forced transfer); Conditional transfer request and approval; Assign to whitelist; Privacy of on-chain data; Security audit |
| Not covered | 11 | Supply cap; Redemption workflow and extinguishment of rights; Pre-transfer check (read-only); No bypass of restrictions; Admin protection: threshold, timelock, two-step transfer, key management, role reconciliation; NAV / price data; Holder enumeration; Events and audit trail; Register reconciliation; Upgrade and migration; Settlement (DvP), cash leg |
| n/a | 2 | Cross-chain transfer; Gasless / fee payer |

Every **mandatory** function of the standard serves at least one Hong Kong requirement, and no Hong Kong requirement conflicts with the standard. The standard is therefore a sound functional base. What Hong Kong adds falls into four groups:

1. **Stricter levels.** The whitelist (#23) is optional in the standard but mandatory for Hong Kong on public-permissionless networks ([26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶13). Access control is optional in the functional specification but mandatory here.
2. **Controls around the functions.** These cover who may call each function, with which approval, and with which reference and record: maker-checker on mint, legal basis for forced transfer, change control on the whitelist, and admin protection.
3. **Operational duties the standard leaves out:** events, reconciliation with the register, the redemption workflow, migration, audit and disclosure.
4. **Things this specification keeps out of the token:** on-chain distributions (an optional module of the standard), NAV arithmetic, cross-chain transfers and gasless transactions.

### 8.4 Using Part A on a non-EVM ledger

To apply this specification to a CMTAT implementation on another ledger:

1. Fill a CMTAT equivalency assessment for that implementation (template v0.4.0, criteria 1–61). A mandatory criterion answered `n` means the implementation SHOULD NOT be considered equivalent (template, Summary). A `partial` answer must be read against the matching row of §8.2.
2. For each row of §8.2 marked *Partial* or *Not covered*, record how the implementation meets the Hong Kong addition, and in which layer: `ledger`, `contract` or `off-chain`.
3. Replace the EVM-specific requirements by their equivalent on the target ledger:
   - HK-TOK-001, -002 and -004 ([EIP-20](https://eips.ethereum.org/EIPS/eip-20) interface and semantics);
   - HK-INT-001, -003 and -004 ([ERC-165](https://eips.ethereum.org/EIPS/eip-165), [ERC-2771](https://eips.ethereum.org/EIPS/eip-2771), permit/[ERC-1363](https://eips.ethereum.org/EIPS/eip-1363));
   - HK-UPG-003 and -004 (proxy pattern, initialiser lock);
   - HK-SEC-006 (compiler and EVM version).

   These are marked *EVM binding* in §7.
4. Re-run the threat model (§11) for the ledger's own risks: finality, native authorities such as freeze or clawback, account opt-in, and data visibility.

The CMTA repositories in the project submodule include implementations for Tezos (FA2), Solana, Cardano, Aztec and Canton (`submodule/cmtat-analysis/blockchain/`, `confidentiality/`). They are **not** assessed in this document.

### Part B: analysis of the CMTAT EVM implementation

Part B checks the same requirements against the Solidity code. It compares [ERC-20](https://eips.ethereum.org/EIPS/eip-20), the standard (as a reminder column), CMTAT v3.0.0 and CMTAT v3.3.0, and explains the recommended EVM configuration: CMTAT Standard with the whitelist rule.

### 8.5 Baselines and pinning

The exact versions compared in Part B, so every cell in the matrix can be checked against a fixed text or commit. The code was read in the project submodule, `submodule/cmtat-analysis` (commit `77cb73c`).

| Baseline | Pin | Source |
|---|---|---|
| **[ERC-20](https://eips.ethereum.org/EIPS/eip-20)** | [EIP-20](https://eips.ethereum.org/EIPS/eip-20), status Final | https://eips.ethereum.org/EIPS/eip-20 |
| **CMTAT spec** | *CMTAT Framework: Blockchain agnostic functional specifications*, June 2026 (numbering #1–42). Earlier editions: November 2024 (current when v3.0.0 was released, 2025-08-28) and September 2025; their function numbering was not checked here. | cmta.ch (§16) |
| **v3.0.0** | Tag `v3.0.0`, commit `69eecc97`, released 2025-08-28 | `submodule/cmtat-analysis/EVM/CMTAT-v3.0.0`; paths relative to that root |
| **v3.3.0** | Tag `v3.3.0`, commit `08b4fd02`, released 2026-11-04 | `submodule/cmtat-analysis/EVM/CMTAT`; paths relative to that root |
| **RuleEngine** | `v3.0.0-rc7`, commit `b41b9b69` | `submodule/cmtat-analysis/EVM/RuleEngine` |
| **Rules** (incl. `RuleWhitelist`) | `v0.7.0`, commit `492f7a5a` | `submodule/cmtat-analysis/EVM/Rules` |

**Ethereum standards cited and their status** (checked 2026-12-08 in local clones of `ethereum/ERCs` and `ethereum/EIPs`, and on GitHub for proposals not merged). Only a *Final* standard is stable; the others can still change.

| Standard | Title | Status | Used for |
|---|---|---|---|
| [ERC-20](https://eips.ethereum.org/EIPS/eip-20) | Token Standard | Final | Token interface (all variants) |
| [ERC-165](https://eips.ethereum.org/EIPS/eip-165) | Standard Interface Detection | Final | Interface advertising (HK-INT-001) |
| [ERC-712](https://eips.ethereum.org/EIPS/eip-712) | Typed structured data hashing and signing | Final | Permit signatures (Permit variant) |
| [ERC-1363](https://eips.ethereum.org/EIPS/eip-1363) | Payable Token | Final | [ERC-1363](https://eips.ethereum.org/EIPS/eip-1363) variant (excluded from P1) |
| [ERC-1404](https://github.com/ethereum/EIPs/issues/1404) | Simple Restricted Token Standard | Never merged: discussion issue, closed 2018 | Restriction codes and messages |
| [ERC-1643](https://github.com/ethereum/EIPs/issues/1643) | Document Management Standard | Never merged: discussion issue, closed 2018 | Document module (v3.3.0) |
| [ERC-1967](https://eips.ethereum.org/EIPS/eip-1967) | Proxy Storage Slots | Final | Upgradeable variants |
| [ERC-2612](https://eips.ethereum.org/EIPS/eip-2612) | Permit Extension for [EIP-20](https://eips.ethereum.org/EIPS/eip-20) Signed Approvals | Final | Permit variant (excluded from P1) |
| [ERC-2771](https://eips.ethereum.org/EIPS/eip-2771) | Secure Protocol for Native Meta Transactions | Final | Forwarder, disabled in P1 |
| [ERC-3643](https://eips.ethereum.org/EIPS/eip-3643) | T-REX: Token for Regulated EXchanges | Final | Freeze, batch and compliance interfaces |
| [ERC-5679](https://eips.ethereum.org/EIPS/eip-5679) | Token Minting and Burning | Final | `mint` / `burn` with `data` |
| [ERC-6357](https://eips.ethereum.org/EIPS/eip-6357) | Single-contract Multi-delegatecall | Last Call (deadline 2023-11-10) | Multicall (Permit variant) |
| [ERC-7201](https://eips.ethereum.org/EIPS/eip-7201) | Namespaced Storage Layout | Final | Module storage |
| [ERC-7551](https://github.com/ethereum/ERCs/pull/1211) | Crypto Security Token Smart Contract Interface (eWpG) | Draft: open pull request ethereum/ERCs#1211, not merged (an earlier one, #85, was closed) | [ERC-7551](https://github.com/ethereum/ERCs/pull/1211) variant and enforcement overloads |
| [ERC-7802](https://eips.ethereum.org/EIPS/eip-7802) | Token With Mint/Burn Access Across Chains | Draft | Cross-chain mint and burn, disabled in P1 |
| [ERC-7943](https://eips.ethereum.org/EIPS/eip-7943) | uRWA: Universal Real World Asset Interface | Final | `canSend`, `canReceive`, `setFrozenTokens` |
| [ERC-8343](https://github.com/ethereum/ERCs/pull/1900) | Contract Deactivation | Draft: open pull request ethereum/ERCs#1900, not merged | `deactivateContract` (`IERC8343`) |

**Is v3.3.0 the latest stable release?** Yes, as of 2026-11-18: it is the GitHub "Latest" release, and no newer release, pre-release or tag exists. Note that v3.3.0-rc2 to rc4 were *not* flagged as pre-releases on GitHub, but they are release candidates and are not treated as stable here.

#### Cell vocabulary

The words used in the matrix cells of §8.6 and what each one means.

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

### 8.6 EVM feature matrix

The four-way matrix: [ERC-20](https://eips.ethereum.org/EIPS/eip-20), the CMTAT standard (as a reminder of §8.2), CMTAT v3.0.0 and CMTAT v3.3.0, one row per feature, each tied to its requirement, test and open decision.

> **Matrix scope note.** The [ERC-20](https://eips.ethereum.org/EIPS/eip-20) standard defines interface only. Every regulated-asset control below (mint, burn, freeze, pause, roles, documents) is "Not supported" in [ERC-20](https://eips.ethereum.org/EIPS/eip-20). That does not prevent an [ERC-20](https://eips.ethereum.org/EIPS/eip-20) token from adding them.

| # | Feature | Req ID | Lvl | [ERC-20](https://eips.ethereum.org/EIPS/eip-20) | CMTAT spec (June 2026) | CMTAT v3.0.0 | CMTAT v3.3.0 (latest stable) | Hong Kong rationale | Primary reference | Proposed approach | Test / acceptance | Decision / open question |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Core interface (`transfer`, `transferFrom`, `approve`, `allowance`, `balanceOf`, `totalSupply`, `Transfer` / `Approval`) | HK-TOK-001 | MUST | Core | spec §3 recommends [ERC-20](https://eips.ethereum.org/EIPS/eip-20) on EVM; #1–3 mandatory | Core (OZ `ERC20Upgradeable` 5.4.0 via `ERC20BaseModule`) | Core (OZ 5.7.0) | Integrator compatibility ([26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶11) | [EIP-20](https://eips.ethereum.org/EIPS/eip-20); `contracts/modules/wrapper/core/ERC20BaseModule.sol` | Use as-is | T-TOK-01 | — |
| 2 | `name` / `symbol` / `decimals` | HK-TOK-003, -005 | MUST / SHOULD | OPTIONAL | Name mandatory; ticker optional; decimals 0 unless law permits (#11) | Set at init; `decimalsIrrevocable`; `setName` / `setSymbol` (`DEFAULT_ADMIN_ROLE`) | Same; name/symbol moved to `TokenAttributeModule` (new [ERC-7201](https://eips.ethereum.org/EIPS/eip-7201) slot; breaking for upgrades) | Unit must match legal denomination | v3.3.0 `contracts/modules/wrapper/core/TokenAttributeModule.sol` | Fix decimals per terms | T-TOK-03, -05 | D-PRD-02 decimals per product |
| 3 | Failure semantics | HK-TOK-002 | MUST | Returns `bool`; callers must handle `false` | Not specified | Reverts (never returns `false`) | Reverts; specific pause/deactivation errors (3.2.0); [ERC-7943](https://eips.ethereum.org/EIPS/eip-7943) errors | Predictable integration | [EIP-20](https://eips.ethereum.org/EIPS/eip-20) | Document revert reasons | T-TOK-02 | — |
| 4 | Approve while paused | HK-TRF-008 | SHOULD | N/A | #42 approve "strongly recommended" | **Not** pause-gated | Pause-gated since 3.2.0 (except Light until 3.3.0); revoking (approve 0) always allowed (3.3.0) | Prevent allowance set-up during incidents | v3.3.0 `.../ValidationModule/ValidationModuleAllowance.sol` | Prefer v3.3.0 behaviour | T-EMG-01 | — |
| 5 | Metadata: tokenId, terms, information | HK-TOK-005, HK-DOC-001 | SHOULD / MUST | Not supported | Token ID (optional); reference to legal docs (mandatory attribute) | `ExtraInformationModule` (`EXTRA_INFORMATION_ROLE`); event `Term` | Same; event renamed `Terms`, struct `CMTATTerms` (3.1.0) | Disclosure linkage | `contracts/modules/wrapper/extensions/ExtraInformationModule.sol` | `tokenId` = ISIN or class code; `terms` = URI + hash | T-DOC-01 | — |
| 6 | Mint | HK-ISS-001, -002 | MUST | Not supported ([EIP-20](https://eips.ethereum.org/EIPS/eip-20) only says creation SHOULD emit `Transfer` from 0x0) | #4 mandatory | `ERC20MintModule.mint` (`MINTER_ROLE`); allowed while paused; blocked if deactivated or recipient frozen | Same; RuleEngine now receives the operator on mint (breaking) | [23EC52 App. A](https://apps.sfc.hk/edistributionWeb/api/circular/openAppendix?lang=EN&refNo=23EC52&appendix=0) (b)(iv) | `.../core/ERC20MintModule.sol`; `.../controllers/ValidationModule.sol` | Minter = multisig / service key with four-eyes | T-ISS-01, -02 | D-PRD-04 mint during pause |
| 7 | Batch mint / batch transfer | HK-ISS-006 | MAY | Not supported | Not specified | `batchMint`, `batchTransfer` (minter-only, [ERC-3643](https://eips.ethereum.org/EIPS/eip-3643)) | Same | Operational efficiency | same file | Enable only with bounded batches | T-ISS-05 | v3.3.0: yes, pause, freeze and rule via `_checkTransferred` (`0_CMTATBaseCommon.sol` `_minterTransferOverride`); confirm in audit |
| 8 | Supply cap | HK-ISS-004 | SHOULD (fixed-size) | Not supported | Not specified | **Not supported** | **Not supported** | Over-issuance defence | grep of `contracts/` (no cap / maxSupply) | Rule on mint, or extension | T-ISS-04 | D-ENG-05 implement cap? |
| 9 | Issuer burn / batch burn | HK-RED-002 | MUST | Not supported | #5 mandatory | `ERC20BurnModule.burn`, `batchBurn` (`BURNER_ROLE`) | Same | Redemption and cancellation | `.../core/ERC20BurnModule.sol` | Use | T-RED-01 | — |
| 10 | Holder burn / `burnFrom` | HK-RED-002 | MUST NOT (default) | Not supported | #41 user-approved cancel (optional) | `burnFrom` and `burn(uint256)` with `BURNER_FROM_ROLE` (cross-chain variants) | `burnFrom` (`BURNER_FROM_ROLE`); `burn(uint256)` (new `BURNER_SELF_ROLE`) | Self-cancellation is rarely in the terms | v3.3.0 `.../options/ERC20CrossChainModule.sol` | Do not grant these roles | T-RED-01 | — |
| 11 | Burn-and-mint (atomic) | HK-RED-003 | SHOULD | Not supported | spec §2.1 optional (multicall or `burnAndMint`) | `burnAndMint` (needs `BURNER_ROLE` + `MINTER_ROLE`) | Same | Burn and re-issue ([26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) fn 3) | `contracts/modules/0_CMTATBaseCommon.sol` | Recovery multisig holds both roles | T-RED-02 | — |
| 12 | Redemption workflow | HK-RED-001, -004 | MUST (docs) / SHOULD | Not supported | Debt #35 "flag redeemed" only | **No redeem function.** `flagRedeemed` is informational (Debt variant) | Same | Finality and ownership disclosure | `contracts/interfaces/tokenization/ICMTAT.sol` | Off-chain workflow + burn (§9.4) | T-RED-03 | — |
| 13 | External transfer-rule hook + `RuleWhitelist` | HK-TRF-001, -007, -009 | MUST (one of 13/14) | Not supported | Validation module #21–23 (optional) | `ValidationModuleRuleEngine.setRuleEngine` (`DEFAULT_ADMIN_ROLE`); `IRuleEngine` ([ERC-1404](https://github.com/ethereum/EIPs/issues/1404) + [ERC-7551](https://github.com/ethereum/ERCs/pull/1211) + [ERC-3643](https://eips.ethereum.org/EIPS/eip-3643) compliance) | Same; `IRuleEngine` needs [ERC-165](https://eips.ethereum.org/EIPS/eip-165); [ERC-1404](https://github.com/ethereum/EIPs/issues/1404) split out (3.2.0); operator passed (3.3.0); reentrancy guard on Standard, Snapshot and 7551 variants. A zero rule-engine address skips all rule checks | Permissioned token ([26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶13) | `contracts/modules/3_CMTATBaseRuleEngine.sol`; Rules v0.7.0 `RuleWhitelist` (direct mode) and RuleEngine v3.0.0-rc7 (both **unaudited**) | **P1 default**: `RuleWhitelist` set directly; P2: RuleEngine + rules | T-TRF-01..05 | D-ENG-02 single rule vs RuleEngine |
| 14 | Built-in allowlist | HK-TRF-001 | MUST (one of 13/14) | Not supported | #23 "assign to whitelist" | Allowlist variant: `setAddressAllowlist`, `batchSetAddressAllowlist`, `enableAllowlist` (`ALLOWLIST_ROLE`) | Same; plus [ERC-7551](https://github.com/ethereum/ERCs/pull/1211) enforcement overloads | Whitelisting named in [23EC52](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52) ¶31, [25EC57](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=25EC57) ¶13 | `contracts/modules/wrapper/options/AllowlistModule.sol` | Alternative to P1 (§10.1) | T-TRF-01 | One role controls both the entries and the on/off switch |
| 15 | Pre-transfer check views | HK-TRF-003 | MUST | Not supported | Not specified | `canTransfer` / `canTransferFrom` (all variants); [ERC-1404](https://github.com/ethereum/EIPs/issues/1404) views (RuleEngine variants) | Same + [ERC-7943](https://eips.ethereum.org/EIPS/eip-7943) `canSend` / `canReceive`; [ERC-1404](https://github.com/ethereum/EIPs/issues/1404) advertised via [ERC-165](https://eips.ethereum.org/EIPS/eip-165) | Wallet and VATP pre-checks | `.../controllers/ValidationModule.sol` | Use `canTransferFrom` | T-TRF-02 | — |
| 16 | Address freeze | HK-ENF-001 | MUST | Not supported | #12–14 mandatory | `EnforcementModule.setAddressFrozen` (`ENFORCER_ROLE`); event `AddressFrozen(…, data)` | Same; freezing `address(0)` rejected | AML controls ([23EC52 App. A](https://apps.sfc.hk/edistributionWeb/api/circular/openAppendix?lang=EN&refNo=23EC52&appendix=0) (f)) | `.../core/EnforcementModule.sol` | Use | T-ENF-01 | — |
| 17 | Partial-amount freeze | HK-ENF-002 | SHOULD | Not supported | #38–40 optional | `ERC20EnforcementModule` `freezePartialTokens` / `unfreezePartialTokens` (`ERC20ENFORCER_ROLE`); not in Light | Same + `setFrozenTokens` ([ERC-7943](https://eips.ethereum.org/EIPS/eip-7943)), which may set a frozen amount above the balance; transfers are then limited to `max(0, balance − frozen)` | Pledges, court orders | `.../extensions/ERC20EnforcementModule.sol` | Use v3.3.0 semantics | T-ENF-02 | — |
| 18 | Forced transfer | HK-ENF-003 | MAY (legal basis) | Not supported | #37 optional | `forcedTransfer(from, to, v[, data])` (`DEFAULT_ADMIN_ROLE`); bypasses pause and validation; event `Enforcement` | Same; `from == to` rejected; event `ForcedTransfer`; works after deactivation | "Transaction reversals" ([23EC52 App. A](https://apps.sfc.hk/edistributionWeb/api/circular/openAppendix?lang=EN&refNo=23EC52&appendix=0)) | `.../extensions/ERC20EnforcementModule.sol` | Enable only with a legal basis; procedural eligibility check on destination | T-ENF-03 | D-LEG-03 legal basis |
| 19 | Pause | HK-EMG-001 | MUST | Not supported | #6–8 mandatory | `PauseModule` (`PAUSER_ROLE`) | Same | Suspension ([26EC23](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC23) ¶22) | `.../core/PauseModule.sol` | Emergency multisig | T-EMG-01 | — |
| 20 | Pause scope (issuer mint/burn) | HK-EMG-002 | MUST (documented) | N/A | Issuer decides whether mint/burn are affected | Pause does **not** block issuer mint, burn or forcedTransfer (HAL-01 design) | Same | Incident containment vs corrective action | Halborn report; `hallobrn-review.md` | Document; add an issuance pause only if required | T-EMG-02 | D-PRD-04 |
| 21 | Deactivation | HK-EMG-003 | MUST | Not supported | #9–10 mandatory | `deactivateContract` (`DEFAULT_ADMIN_ROLE`, requires pause); event `Deactivated` | Same; `IERC8343` ([ERC-8343](https://github.com/ethereum/ERCs/pull/1900) draft, open pull request) | End of life, migration | `.../core/PauseModule.sol` | Final step in migration and maturity | T-EMG-03 | — |
| 22 | RBAC | HK-GOV-001 | MUST | Not supported | #24–26 optional | OZ `AccessControlUpgradeable`; per-module roles | Same; `_authorize*` hooks allow swapping the access-control scheme (3.1.0) | Least privilege | `.../security/AccessControlModule.sol` | Role matrix §8.8 | T-GOV-01 | — |
| 23 | Admin implicitly holds all roles | HK-GOV-002 | MUST (mitigate) | N/A | Not specified | **Yes**: `hasRole` returns true for any role if admin | **Yes** (same code) | Admin compromise = total compromise | `AccessControlModule.sol` (v3.0.0 l.34–44; v3.3.0 l.41–51) | Admin = high-threshold multisig + timelock | T-GOV-02 | D-ENG-04 fork to remove? |
| 24 | Timelock / two-step admin transfer | HK-GOV-003, -004 | SHOULD / MUST | N/A | Not specified | **Not supported** (external) | **Not supported** (external) | Change notice | — | External timelock as admin | T-GOV-03, -04 | — |
| 25 | Upgradeability | HK-UPG-001..005 | Decision | N/A | Proxy "platform-specific" (spec §4.1) | Standalone; Upgradeable (transparent / beacon); UUPS (`PROXY_UPGRADE_ROLE`). 13 deployment contracts | Same patterns; 21 deployment contracts. Upgrade from v3.2 needs a reinitializer and document re-registration | Material change ([26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶21) | `contracts/deployment/`; v3.3.0 `doc/technical/upgradeable.md`, `breaking-changes.md` | **Immutable default** | T-UPG-01..04 | D-ENG-01 |
| 26 | Storage layout | HK-UPG-003 | MUST (if upgradeable) | N/A | N/A | [ERC-7201](https://eips.ethereum.org/EIPS/eip-7201) namespaced (11 namespaces) | [ERC-7201](https://eips.ethereum.org/EIPS/eip-7201); adds `TokenAttributeModule`, `DocumentERC1643Module`, `HolderListModule`, `CCIPModule`, `DebtEngineModule` | Safe upgrades | v3.3.0 `doc/technical/upgradeable.md` | Layout diff in CI | T-UPG-02 | — |
| 27 | Legal documents ([ERC-1643](https://github.com/ethereum/EIPs/issues/1643)) | HK-DOC-001..003 | MUST | Not supported | Reference to legal docs (mandatory); Document engine (spec §4.1) | Read-only proxy to an **external** DocumentEngine (`DOCUMENT_ROLE` sets the engine) | **Native** `DocumentERC1643Module`: `setDocument(bytes32, uri, hash)`, `removeDocument` (`DOCUMENT_ROLE`); events `DocumentUpdated` / `DocumentRemoved` | Disclosure integrity | v3.3.0 `.../extensions/DocumentERC1643Module.sol` | Native documents (v3.3.0) or `terms` only (v3.0.0) | T-DOC-01, -02 | — |
| 28 | Snapshots | HK-LCA-001 | MAY | Not supported | #15–20 optional | `SnapshotEngineModule` hook in all non-Light variants (external engine) | Only Snapshot, Debt, DebtEngine variants; engine not in constructor | Record dates | v3.3.0 `contracts/modules/0_CMTATBaseSnapshot.sol`; SnapshotEngine v0.5.0 (**unaudited**) | Off-chain register by default | T-LCA-01 | — |
| 29 | Distributions (coupons, dividends) | HK-LCA-002 | SHOULD NOT (in base) | Not supported | #27–32 optional (distribution module) | **Not supported** in token (IncomeVault prototype is separate) | Same | Cash-leg risk | IncomeVault v2.0.0-rc0 (**unaudited**). Its own mapping covers spec #29–30, partly #27–28, not #31–32 (`doc/cmtat-standard/CMTAT-Distribution-impl.md`) | Off-chain paying agent | — | — |
| 30 | Debt data / credit events | HK-LCA-003 | SHOULD (P-DEBT) | Not supported | Debt attributes; #33–36 | Debt variant (`DEBT_ROLE`; optional DebtEngine) | Debt (on-chain data + snapshots) and DebtEngine variants split (3.2.0) | Bond lifecycle transparency | `contracts/interfaces/tokenization/ICMTAT.sol` | P-DEBT only | T-LCA-02 | — |
| 31 | Holder enumeration | HK-LCA-004 | MAY | Not supported | Not specified | **Not supported** | HolderList variant (`holdersInRange`; `holders()` unbounded) | Reconciliation aid; privacy trade-off | v3.3.0 `contracts/modules/8_CMTATBaseHolderList.sol` | Off-chain indexer instead | T-LCA-03 | — |
| 32 | DvP / settlement | HK-STL-001..004 | Out of base scope | Not supported | Not specified | **Not supported** | **Not supported** | Finality disclosure | — | Separate module if needed | — | D-ENG-06 |
| 33 | Cross-chain mint/burn | HK-INT-002 | MUST NOT (base) | Not supported | Not specified | [ERC-7802](https://eips.ethereum.org/EIPS/eip-7802) `crosschainMint` / `crosschainBurn` (`CROSS_CHAIN_ROLE`) in Standard, UUPS, 1363, 7551 variants | Same + Chainlink CCIP admin (`setCCIPAdmin`, `DEFAULT_ADMIN_ROLE`); more variants | Bridge risk, supply integrity | v3.3.0 `.../options/ERC20CrossChainModule.sol` | P1: never grant `CROSS_CHAIN_ROLE` and leave the CCIP admin unset (§8.8) | T-INT-02 | — |
| 34 | Meta-transactions ([ERC-2771](https://eips.ethereum.org/EIPS/eip-2771)) | HK-INT-003 | SHOULD NOT | Not supported | "Gasless" listed (spec §4.1) | `ERC2771Module` (forwarder fixed at construction): all variants except Debt and Light | Std, UUPS, Snapshot, HolderList, 1363, 7551, Allowlist | Forwarder trust | `.../options/ERC2771Module.sol` | Forwarder = `address(0)` (verify) | T-INT-03 | — |
| 35 | Permit ([ERC-2612](https://eips.ethereum.org/EIPS/eip-2612)) / multicall | HK-INT-004 | MAY | Not supported | Not specified | **Not supported** | Permit variant ([ERC-2612](https://eips.ethereum.org/EIPS/eip-2612) + [ERC-6357](https://eips.ethereum.org/EIPS/eip-6357) multicall) | Gasless approvals | v3.3.0 `contracts/deployment/permit/` | Exclude in P1 | T-SEC-03 | — |
| 36 | [ERC-1363](https://eips.ethereum.org/EIPS/eip-1363) callbacks | HK-INT-004 | MAY | Not supported | Not specified | [ERC-1363](https://eips.ethereum.org/EIPS/eip-1363) variant | [ERC-1363](https://eips.ethereum.org/EIPS/eip-1363) variant (on [ERC-7551](https://github.com/ethereum/ERCs/pull/1211) enforcement base) | Reentrancy surface | `contracts/deployment/ERC1363/` | Exclude in P1 | T-SEC-06 | — |
| 37 | [ERC-165](https://eips.ethereum.org/EIPS/eip-165) | HK-INT-001 | SHOULD | Not supported | Not specified | AccessControl, IERC7802, [ERC-1363](https://eips.ethereum.org/EIPS/eip-1363) | Adds [ERC-5679](https://eips.ethereum.org/EIPS/eip-5679), [ERC-7943](https://eips.ethereum.org/EIPS/eip-7943), [ERC-8343](https://github.com/ethereum/ERCs/pull/1900), [ERC-1643](https://github.com/ethereum/EIPs/issues/1643), [ERC-1404](https://github.com/ethereum/EIPs/issues/1404) (+ extension), HolderList | Integrator detection | v3.3.0 `2_CMTATBaseAccessControl.sol`, `4_CMTATBaseERC1404.sol` | Use | T-INT-01 | — |
| 38 | [ERC-3643](https://eips.ethereum.org/EIPS/eip-3643) compatibility | HK-INT-001 | MAY | N/A | Not specified | Partial interfaces "without on-chain identity" (`IERC3643Partial.sol`) | Same (renamed interfaces; extends [ERC-7943](https://eips.ethereum.org/EIPS/eip-7943)) | Tooling compatibility; identity stays off-chain | `contracts/interfaces/tokenization/IERC3643Partial.sol` | Use partial; no ONCHAINID | T-INT-01 | — |
| 39 | [ERC-7943](https://eips.ethereum.org/EIPS/eip-7943) (uRWA) | HK-TRF-003 | MAY | N/A | Not specified | **Not supported** | `canSend`, `canReceive`, `setFrozenTokens`, `forcedTransfer`, id `0x3edbb4c4` ([ERC-7943](https://eips.ethereum.org/EIPS/eip-7943) is Final) | RWA integrator interface | v3.3.0 `.../controllers/ValidationModule.sol` | Available | T-INT-01 | — |
| 40 | [ERC-7551](https://github.com/ethereum/ERCs/pull/1211) | — | MAY | N/A | Not specified | [ERC-7551](https://github.com/ethereum/ERCs/pull/1211) variant (draft: open pull request, not merged) | Same; enforcement overloads in more variants | German eWpG interface; not HK-specific | `contracts/interfaces/tokenization/draft-IERC7551.sol` | Not needed | — | — |
| 41 | Events for sensitive actions | HK-OBS-001 | MUST | `Transfer`, `Approval` only | Not specified | `Mint`, `Burn`, `AddressFrozen`, `TokensFrozen` / `Unfrozen`, `Enforcement`, `Paused`, `Deactivated`, Role*, `RuleEngine`, `Term`, … | Adds `ForcedTransfer`, `Frozen`, `DocumentUpdated` / `Removed`, `Terms`, `CCIPAdminTransferred`, `HolderAdded` / `Removed` | Audit trail | `contracts/interfaces/`, `contracts/modules/` | Indexer schema | T-OBS-01 | — |
| 42 | Independent audit | HK-SEC-001 | MUST | N/A | spec §2.4: users must check audit status | **Halborn** (1–9 Jul 2025, on v3.0.0-rc5 commit `04dad82` + fixes): 0 critical / 0 high / 0 medium / 2 low / 9 informational. Earlier ABDK audits of v1.0 and v2.3.0 | **Not audited.** README: "v3.1.0, v3.2.0 and v3.3.0 have NOT been formally audited". Reviewed with Slither, Aderyn and AI tools (not audits); Sequent "pre-verification review" | "High level of confidence" ([23EC52 App. A](https://apps.sfc.hk/edistributionWeb/api/circular/openAppendix?lang=EN&refNo=23EC52&appendix=0) (b)(i)) | v3.0.0 `doc/audits/Halborn-CMTATv3.0.0-2025/`; v3.3.0 `README.md` l.193, `doc/security/AUDIT.md` | Commission an audit of the deployed config | Audit report | D-ENG-07 version choice |
| 43 | Toolchain | HK-SEC-006 | MUST | N/A | N/A | solc 0.8.30, EVM `prague`, OZ 5.4.0 | solc 0.8.38, EVM `osaka`, OZ 5.7.0 | Chain compatibility | `hardhat.config.js`, `package.json` | Verify target chain | T-SEC-07 | — |
| 44 | Tests / coverage (claimed) | HK-SEC-003 | — | N/A | N/A | 2,635 tests; README ~99.17%; committed report statements 99.19% | 6,134 tests; doc claims ~99.43%; **committed report shows 99.07% statements** (mismatch, possibly stale) | Coverage ≠ audit | v3.x `doc/test/coverage/index.html` | Own invariant/fuzz suite | T-SEC-01..05 | — |

### 8.7 Material v3.0.0 → v3.3.0 differences (from `v3.3.0:CHANGELOG.md` and `doc/technical/breaking-changes.md`)

The changes between the audited v3.0.0 and the latest v3.3.0 that matter for this specification. They are the input to the version decision D-ENG-07.

| Area | Change | Impact for this specification |
|---|---|---|
| Audit | v3.0.0 audited; v3.1.0–v3.3.0 not | Re-audit required for v3.3.0 (HK-SEC-001) |
| Documents | External read-only DocumentEngine → native in-token [ERC-1643](https://github.com/ethereum/EIPs/issues/1643) (`bytes32` names) | v3.3.0 removes an unaudited external dependency for documents |
| Snapshots | All non-Light variants → only Snapshot, Debt, DebtEngine variants | Fewer external calls in the P1 variant |
| Storage | Name/symbol to a new [ERC-7201](https://eips.ethereum.org/EIPS/eip-7201) slot; documents must be re-registered; no in-place upgrade without a reinitializer | Supports the immutable-by-default decision (HK-UPG-002) |
| RuleEngine interface | Operator passed on mint/burn/cross-chain; `IRuleEngine` needs [ERC-165](https://eips.ethereum.org/EIPS/eip-165); [ERC-1404](https://github.com/ethereum/EIPs/issues/1404) split | RuleEngine versions must be paired with token versions |
| Fixes | Frozen > balance; freeze `address(0)`; `forcedTransfer(from, from)`; allowance revocation while paused; [ERC-1404](https://github.com/ethereum/EIPs/issues/1404) zero-value consistency | Several fixes relevant to enforcement correctness |
| Additions | [ERC-7943](https://eips.ethereum.org/EIPS/eip-7943); `BURNER_SELF_ROLE`; CCIP admin; Permit, Snapshot, HolderList variants | Excluded from P1 unless needed |
| Naming | Standard contracts renamed `CMTATStandardStandalone` / `CMTATStandardUpgradeable` (v3.3.0; `doc/technical/breaking-changes.md` §1.5) | Deployment scripts must use the new names |
| Documentation defects observed | v3.0.0 README links a non-existent `CMTAT_Halborn_final.pdf`; the real file is `Taurus_CMTAT_Smart_Contract_Security_Assessment_Report_Halborn.pdf`. Coverage claim mismatch in v3.3.0 | Cite file paths, not README claims |

### 8.8 CMTAT role map and proposed holders (P1)

Every role in the recommended EVM configuration, the functions it unlocks, and who should hold it in profile HK-P1. The configuration has two contracts: the token (CMTAT v3.3.0 `CMTATStandardStandalone`) and its whitelist rule (Rules v0.7.0 `RuleWhitelist`). Each has its own access control. The reasoning behind each proposed holder follows the table. In the table, "multisig" means any M-of-N approval: an on-chain multisig or an off-chain quorum key (MPC or HSM). Hong Kong sources do not choose between them for a token's administrative roles. For the custody of client assets they are technology-neutral: [25EC44](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=25EC44) names HSMs, MPC and multi-sig as custody solutions alike, and [26EC31](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC31) ¶21(c) gives "multi-signature and key sharding" as examples. They set one limit: cold wallets "should not include smart contracts on public blockchains" ([25EC44](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=25EC44) ¶5; [HKMA custody Annex](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20260527-7-EN/20260527-7-EN.pdf) ¶11(c)), which rules out a smart-contract multisig as a custodian's cold wallet. Beyond that limit, the choice is outside the scope of this document.

The diagram groups the roles by holder: each box on the left is one signer group or key, and each arrow is a role it is granted. The table then gives the functions behind each role, and the reasoning follows it.

```mermaid
flowchart LR
  subgraph HOLD["Key holders (P1)"]
    GOV["Governance multisig<br/>behind a timelock"]
    REC["Recovery multisig<br/>(governance threshold)"]
    ISS["Issuance multisig<br/>or service key"]
    RED["Redemption multisig<br/>or service key"]
    EMG["Emergency multisig<br/>(low threshold)"]
    CMP["Compliance multisig"]
    ELIG["Eligibility service key"]
    PRD["Product operations<br/>(four-eyes)"]
  end
  subgraph TOK["Token: CMTATStandardStandalone"]
    TADM["DEFAULT_ADMIN_ROLE<br/>(implicitly every role)"]
    TMIN["MINTER_ROLE"]
    TBUR["BURNER_ROLE"]
    TPAU["PAUSER_ROLE"]
    TENF["ENFORCER_ROLE<br/>ERC20ENFORCER_ROLE"]
    TDOC["DOCUMENT_ROLE<br/>EXTRA_INFORMATION_ROLE"]
    TNOT["Not granted:<br/>BURNER_FROM_ROLE, BURNER_SELF_ROLE,<br/>CROSS_CHAIN_ROLE"]
  end
  subgraph RUL["Rule: RuleWhitelist"]
    RADM["DEFAULT_ADMIN_ROLE<br/>(implicitly every rule role)"]
    RADD["ADDRESS_LIST_ADD_ROLE"]
    RREM["ADDRESS_LIST_REMOVE_ROLE"]
  end
  GOV --> TADM
  GOV --> RADM
  REC -->|"burnAndMint only (RB-05)"| TMIN
  REC -->|"burnAndMint only (RB-05)"| TBUR
  ISS --> TMIN
  RED --> TBUR
  EMG --> TPAU
  CMP --> TENF
  CMP --> RREM
  ELIG --> RADD
  ELIG --> RREM
  PRD --> TDOC
```

| Contract | Role | Functions (v3.3.0 / Rules v0.7.0) | Proposed holder (P1) | Notes |
|---|---|---|---|---|
| Token | `DEFAULT_ADMIN_ROLE` | Everything (implicit); `setName` / `setSymbol`, `setRuleEngine`, `deactivateContract`, `forcedTransfer`, `setCCIPAdmin` | Governance multisig (e.g. 3-of-5) behind a timelock | Never used for routine operations; the only key that can detach the whitelist rule |
| Token | `MINTER_ROLE` | `mint`, `batchMint`, `batchTransfer` | Issuance multisig or service key with four-eyes | `batchTransfer` moves the minter's own balance; keep it at zero |
| Token | `BURNER_ROLE` | `burn`, `batchBurn` | Redemption multisig or service key, **separate from the minter key** | `burnAndMint` needs both minter and burner |
| Token | `MINTER_ROLE` + `BURNER_ROLE` (combined) | `burnAndMint` | Recovery multisig (governance-level threshold) | The only holder with both roles; used under RB-05 only |
| Token | `BURNER_FROM_ROLE`, `BURNER_SELF_ROLE` | `burnFrom`, `burn(uint256)` | **Not granted** | Present in the Standard variant |
| Token | `CROSS_CHAIN_ROLE` | `crosschainMint` / `crosschainBurn` | **Not granted**; CCIP admin never set | Present in the Standard variant |
| Token | `PAUSER_ROLE` | `pause` / `unpause` | Emergency multisig (low threshold) | Unpause by governance procedure |
| Token | `ENFORCER_ROLE` | `setAddressFrozen`, `batchSetAddressFrozen` | Compliance multisig | |
| Token | `ERC20ENFORCER_ROLE` | `freezePartialTokens`, `unfreezePartialTokens`, `setFrozenTokens` (check the balance first) | Compliance multisig | |
| Token | `DOCUMENT_ROLE`, `EXTRA_INFORMATION_ROLE` | Documents, terms, tokenId, information | Product operations | |
| Token | `SNAPSHOOTER_ROLE`, `DEBT_ROLE`, `DEBT_ENGINE_ROLE`, `ALLOWLIST_ROLE`, `PROXY_UPGRADE_ROLE` | Variant-specific | Not applicable in P1 | Their functions are absent from the Standard standalone variant |
| Rule | `DEFAULT_ADMIN_ROLE` (rule) | Every rule role (implicit); `setAllowMint`, `setAllowBurn`, `setCheckSpender`, role grants | Governance multisig behind a timelock | Same signers as the token admin, separate grant |
| Rule | `ADDRESS_LIST_ADD_ROLE` | `addAddress`, `addAddresses` | Eligibility service key; venue and custodian entries only after off-chain dual approval | Onboarding |
| Rule | `ADDRESS_LIST_REMOVE_ROLE` | `removeAddress`, `removeAddresses` | Eligibility service key **and** compliance multisig | Offboarding; see the burn caveat below |

#### Reasoning for the proposed holders

Four principles decide who holds each role:

1. **Threshold follows impact.** The more value an action can move or destroy, the more signers it needs.
2. **Speed follows urgency.** Actions that must happen within minutes at any hour (pause, AML freeze, removing a compromised address) cannot wait for a large quorum or a timelock.
3. **The role follows the business owner of the decision.** Issuance follows dealing, enforcement follows compliance, eligibility follows onboarding. That way each signer group decides only what it is accountable for (segregation of duties).
4. **Unused roles stay ungranted.** A role that is never granted cannot be misused. This matters more with the Standard variant, which contains cross-chain and self-burn functions that P1 does not use.

The product provider remains responsible even when a tokenisation agent operates the keys ([23EC52](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52) ¶13). In the D-06 precedent the agent is Standard Chartered/Libeara.

- **Token `DEFAULT_ADMIN_ROLE`: governance multisig behind a timelock.** `hasRole` returns true for every role when the caller holds the admin role. This key can therefore mint, burn, freeze, force-transfer, deactivate and grant itself or anyone any role. It can also **detach the whitelist rule**: `setRuleEngine(address(0))` makes CMTAT skip all rule checks. It is the only key whose compromise cannot be contained by another role, so it gets the highest threshold:
  - a 3-of-5 example tolerates two lost keys and two compromised keys;
  - signers should come from different functions and locations;
  - the timelock gives monitoring staff time to detect and react before a change takes effect (HK-GOV-003).

  `forcedTransfer` is admin-only, so it goes through the timelock too. That is acceptable: the enforcer can freeze the account immediately, and the forced transfer follows once the delay has passed.
- **`MINTER_ROLE`: issuance multisig, or a service key with off-chain four-eyes.** Minting follows the dealing cycle, which can be daily for a money market fund. A multisig suits low-volume products. A service key fed by an approved dealing workflow suits high-volume products. In both cases the damage a compromised key can do is bounded by:
  - reconciliation against the register (HK-OBS-002);
  - the whitelist, which only lets it mint to listed addresses;
  - the supply cap, where one exists (HK-ISS-004);
  - the pause key.
- **`BURNER_ROLE`: redemption multisig or service key, separate from the minter.** `burn` can destroy any holder's balance without the holder's consent. A key that holds both `MINTER_ROLE` and `BURNER_ROLE` can therefore move value from one holder to another: it can burn from A and mint to B, with or without `burnAndMint`. That is the effect of a forced transfer, but without the admin's controls. Keeping minter and burner on different keys stops any single operational key from doing it.
- **Recovery multisig: both `MINTER_ROLE` and `BURNER_ROLE`, for `burnAndMint` only.** Burn-and-re-issue (HK-RED-003, HK-CUS-001) needs both roles on the same caller. A dedicated recovery multisig is the only place where they are combined. It is used only under runbook RB-05 and holds the same threshold as governance. Its signers can be the governance signers.
- **`BURNER_FROM_ROLE`, `BURNER_SELF_ROLE`, `CROSS_CHAIN_ROLE`: not granted, and no CCIP admin.** These functions are in the Standard variant, but the P1 terms give holders no self-cancellation right (HK-RED-002) and cross-chain supply is out of scope (HK-INT-002). Not granting the roles is what keeps the functions unusable, so it is checked at deployment (T-INT-02) and by role reconciliation (HK-GOV-006). The admin implicitly holds these roles too, which is one more reason the admin key is never used for routine work.
- **`PAUSER_ROLE`: emergency multisig with a low threshold (for example 2-of-n among on-call staff).** A pause must be possible 24/7 within minutes (HK-EMG-004), so it cannot sit behind the timelock or a large quorum. The worst a misused pause can do is stop transfers for a while; it moves no assets and can be reversed. The same role also unlocks `unpause` in CMTAT (`onlyPauseManager` guards both functions). Only a written procedure can therefore require governance approval to unpause (HK-EMG-005). The emergency signers commit to unpausing only on an incident-closure record.
- **`ENFORCER_ROLE` and `ERC20ENFORCER_ROLE`: compliance multisig.** Compliance owns the decisions behind a freeze: AML alerts, sanctions, court orders and pledges. Giving the role to compliance keeps those decisions away from the people who mint and burn. A small threshold (for example 2-of-3) balances two needs: speed, so funds cannot leave before the freeze lands (T-16), and protection against a single officer freezing an investor wrongly. Like a pause, a freeze moves no assets and can be undone.
- **`DOCUMENT_ROLE` and `EXTRA_INFORMATION_ROLE`: product operations, with four-eyes review.** Updating documents and terms changes no balances, so a high threshold is not needed. However, the URI and hash are what investors and the SFC rely on to identify the governing documents (HK-DOC-001). A second person therefore checks the hash and the absence of personal data before each update (HK-DOC-003).
- **Rule `DEFAULT_ADMIN_ROLE`: governance multisig behind a timelock.** In Rules v0.7.0 the rule's admin also holds every rule role implicitly (`AccessControlModuleStandalone.hasRole`). It sets the switches that change who can hold the token:
  - `allowMint` and `allowBurn`: turning either off stops issuance or redemption;
  - `checkSpender`: turning it off lets an unlisted spender move tokens.

  These are material changes (HK-TRF-007), so this admin gets the same protection as the token admin. Rules v0.7.0 also ships an `Ownable2Step` flavour of the rule with a single owner. The `AccessControl` flavour is preferred because it keeps adding and removing entries as separate roles.
- **`ADDRESS_LIST_ADD_ROLE`: eligibility service key.** Entries are added with every onboarding, so the off-chain eligibility service writes them directly. Unlike the Allowlist variant's `ALLOWLIST_ROLE`, this key **cannot switch the whitelist off**. The worst a compromised key can do is list ineligible addresses (T-07), which reconciliation against the KYC system detects (HK-OBS-002). Custodian and venue addresses carry more weight (HK-CUS-004), so the service adds them only after an off-chain dual approval. Alternatively, a multisig holding the same role adds them.
- **`ADDRESS_LIST_REMOVE_ROLE`: eligibility service key and compliance multisig.** Offboarding is routine for the service. Compliance also needs to remove an address quickly, for example a wallet reported as compromised. Removing an address moves no assets: it blocks transfers to and from that address. One caveat comes from the rule's code: **a burn needs the holder to be listed** (the rule checks `from` on every operation except a mint). An investor must therefore be redeemed and burned **before** being removed. Otherwise the address must be listed again for the burn and then removed, or the admin's `forcedTransfer`, which bypasses the rule, must be used.
- **Variant-specific roles: not applicable in P1.** These are the snapshot, debt, debt-engine, allowlist and proxy-upgrade roles. The Standard standalone variant does not have the corresponding functions. If a later profile adds them, each role gets a holder chosen by the same four principles. `PROXY_UPGRADE_ROLE` in particular must be treated like the admin (HK-UPG-003).

### 8.9 Potential improvements to CMTAT

Changes to the CMTAT standard or its EVM implementation that would make it fit Hong Kong products better. They come from the gaps found in Part A (§8.3) and from the role analysis (§8.8). The ChinaAMC fork (§5) is cited only to show that issuers already meet some of these needs on their own; none of its code or design is taken over. These are proposed changes to CMTAT, not requirements of this specification: P1 works without any of them, using the off-chain controls of §7 and §13. Provenance is C (engineering practice) throughout.

#### 8.9.1 NAV and price data

Hong Kong asks for price data around tokenised funds but nothing in CMTAT carries it. Secondary trading of a tokenised fund needs an indicative NAV (iNAV) published "typically … at least every 15 seconds", with its data source and update frequency disclosed, and a price-deviation alert against it ([26EC23](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC23) ¶12, ¶20; HK-LCA-005). Neither the CMTAT standard nor CMTAT v3.3.0 has a NAV or price function (§8.2, "NAV / price data": not covered). The only structured fields are the document and terms references and a free-text `information` string.

**What the NAV data has to provide.** These properties follow from the Hong Kong requirements and from the rest of this specification. They are not taken from any existing contract:

- **Its own publisher.** The key that publishes the NAV is not the key that mints, for the same separation of duties as minting and burning (HK-ISS-001, §8.8).
- **An explicit valuation point and publication time.** A venue must be able to tell how old a value is, which the 15-second iNAV and the disclosure of update frequency require ([26EC23](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC23) ¶20).
- **Its kind and source.** Each value says whether it is the official dealing NAV or an indicative NAV, and refers to the administrator's report it comes from ([26EC23](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC23) ¶20, data source).
- **Visible corrections.** A correction is recorded as a correction, with a reference to its reason, and the earlier value stays in the event history (HK-OBS-001).
- **No invented values.** A valuation that was not published stays missing; nothing is filled in from a later value.
- **Precision and currency per product.** Each product sets its own number of decimals and its ISO 4217 currency.
- **No effect on balances.** The token does no arithmetic with the NAV (HK-TOK-006), and the on-chain value is never the dealing reference (HK-LCA-005).

**Proposal.** A NAV is data about the token, not part of how balances move. The standard should describe it once, and the EVM implementation should offer it in the two forms CMTAT already uses for debt data.

**Proposal for the standard (chain-agnostic).** An optional *Valuation* module with four functions: publish a NAV, correct a NAV, know the latest NAV of a given kind, and know a NAV by its identifier. Each record holds the value, the valuation time, the publication time, the kind (official dealing NAV or indicative NAV) and a reference to the source report. The precision and the ISO 4217 currency are set once per token. A correction keeps the valuation time and the kind of the record it corrects, so it cannot move a NAV to another date.

**Proposal for EVM: two variants with the same read interface.** CMTAT v3.3.0 already offers debt data in two forms: an integrated `DebtModule` (variant `CMTATStandaloneDebt`, role `DEBT_ROLE`) and an external engine behind `DebtEngineModule` (variant `CMTATStandaloneDebtEngine`, role `DEBT_ENGINE_ROLE`). NAV data can follow the same pattern. Both variants are built on the base of `CMTATStandardStandalone` (`CMTATBaseERC7551Enforcement`), so the P1 configuration of §10.1, including `RuleWhitelist`, carries over unchanged. Neither variant does arithmetic with the NAV (HK-TOK-006).

1. **Integrated module: new deployment variant `CMTATStandaloneNAV` / `CMTATUpgradeableNAV`.** A `NAVModule` stores the records in the token ([ERC-7201](https://eips.ethereum.org/EIPS/eip-7201) namespaced storage, like the other modules). Publication and correction are gated by a new `NAV_ROLE` through an `_authorizeNAVManagement()` hook, as `DebtModule` does with `DEBT_ROLE`. The token emits the NAV events itself, so the indexer watches one contract.
2. **External engine: new deployment variant `CMTATStandaloneNAVEngine` / `CMTATUpgradeableNAVEngine`.** A `NAVEngineModule` stores the address of a `NAVEngine`, set by a new `NAV_ENGINE_ROLE`, as `DebtEngineModule` does with `DEBT_ENGINE_ROLE`. The token's read functions forward to the engine and return an empty record while no engine is set. The engine holds the records, its own access control and its own events. One engine can serve several share classes, and it can be replaced without redeploying the token.

The read interface below is common to both variants, so a venue or a price-deviation monitor reads the token in the same way whichever variant is deployed. The NAV precision is called `navDecimals()` because `decimals()` is already the [ERC-20](https://eips.ethereum.org/EIPS/eip-20) unit precision of the token. Sketches only, not part of any CMTA release:

```solidity
/// Read side, implemented by the token in both variants
interface ICMTATNAVRead {
    enum NAVKind { Official, Indicative }

    struct NAVRecord {
        uint256 value;         // NAV per unit, scaled by 10**navDecimals()
        uint64 valuationTime;  // valuation point (Unix time, UTC)
        uint64 publishedAt;    // block time of publication
        NAVKind kind;          // dealing NAV or iNAV
        bytes32 sourceRef;     // hash or id of the administrator's NAV report
    }

    function navDecimals() external view returns (uint8);
    function navCurrency() external view returns (string memory); // ISO 4217
    function latestNAV(NAVKind kind) external view returns (uint256 id, NAVRecord memory record);
    function navById(uint256 id) external view returns (NAVRecord memory record);
}

/// Write side of the integrated variant (CMTATStandaloneNAV)
interface ICMTATNAV is ICMTATNAVRead {
    event NAVPublished(uint256 indexed id, NAVRecord record);
    event NAVCorrected(uint256 indexed id, NAVRecord previous, NAVRecord current, bytes32 reasonRef);

    function publishNAV(uint256 value, uint64 valuationTime, NAVKind kind, bytes32 sourceRef)
        external returns (uint256 id);                              // NAV_ROLE
    function correctNAV(uint256 id, uint256 value, bytes32 sourceRef, bytes32 reasonRef)
        external;                                                   // NAV_ROLE
}

/// Engine of the engine variant (CMTATStandaloneNAVEngine); the token forwards its reads here
interface INAVEngine {
    // Write side (publishNAV, correctNAV) mirrors ICMTATNAV with a leading `address token`.
    // On the token, NAVEngineModule emits `event NAVEngine(INAVEngine indexed newEngine)` when the engine changes.
    event NAVPublished(address indexed token, uint256 indexed id, ICMTATNAVRead.NAVRecord record);
    event NAVCorrected(address indexed token, uint256 indexed id, ICMTATNAVRead.NAVRecord previous,
        ICMTATNAVRead.NAVRecord current, bytes32 reasonRef);

    function navDecimals(address token) external view returns (uint8);
    function navCurrency(address token) external view returns (string memory);
    function latestNAV(address token, ICMTATNAVRead.NAVKind kind)
        external view returns (uint256 id, ICMTATNAVRead.NAVRecord memory record);
    function navById(address token, uint256 id) external view returns (ICMTATNAVRead.NAVRecord memory record);
}
```

How the integrated variant would be assembled. It follows the hook pattern of `CMTATBaseDebt` and `CMTATStandaloneDebt`, but on the Standard base (`CMTATBaseDebt` itself sits on `CMTATBaseRuleEngine`):

```solidity
abstract contract CMTATBaseNAV is CMTATBaseERC7551Enforcement, NAVModule {
    function _authorizeNAVManagement() internal virtual override(NAVModule) onlyRole(NAV_ROLE) {}
}

// Same constructor as CMTATStandardStandalone, plus the NAV precision and currency
contract CMTATStandaloneNAV is CMTATBaseNAV, ReentrancyGuardTransient { /* ... */ }
```

The engine variant is assembled the same way from a `CMTATBaseNAVEngine` that adds `NAVEngineModule` and gates `setNAVEngine` with `onlyRole(NAV_ENGINE_ROLE)`. A `latestRoundData` adapter in the style of Chainlink, one per token and kind, can sit on top of either variant for venues that already read that interface.

**Which variant to use.** The choice depends mainly on how often the NAV is published and by whom:

| Criterion | Integrated module (`CMTATStandaloneNAV`) | External engine (`CMTATStandaloneNAVEngine`) |
|---|---|---|
| Contracts to audit and govern | One: the token, plus a new module | Two: the token and the engine, which has its own access control |
| Who publishes | `NAV_ROLE` on the token: the administrator's publishing key | The engine's own publisher role, or an oracle network feeding the engine |
| Daily official NAV, one share class | Good fit | Works, but adds a contract |
| iNAV every 15 seconds ([26EC23](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC23) ¶20) | Poor fit: about 5,760 token transactions a day, each written to the token's storage | Better fit: the daily writes go to the engine, not to the token, and an oracle network can feed it. The engine must be on the same chain as the token, which forwards reads to it |
| Several share classes or tokens | One copy of the data per token | One engine serves every class |
| Changing the publication design later | Needs a new token, so a migration (§13) | Replace the engine with one `setNAVEngine` call, a governed material change (HK-UPG-005) |
| Where the indexer reads events | The token | The engine, plus the token's engine-change event |
| Failure isolation | A NAV bug sits in the token's code | A NAV bug is confined to the engine; reads return empty if it is detached |

**Recommendation.** Use the **integrated variant** for a single-class product that publishes only its official daily NAV on-chain, because it keeps one contract to audit and one place for events. Use the **engine variant** when an iNAV is published for secondary trading, when several share classes share one administrator feed, or when the price source may change. In both, `NAV_ROLE` or the engine's publisher is held by the administrator's publishing key, never by the minter (§8.8), and an on-chain NAV never replaces the administrator's NAV for dealing (HK-LCA-005). Its value is transparency for holders and a common feed for venues.

**The ChinaAMC fork: a reference point, not a template.** The `NAVModule` added to the ChinaAMC CMTAT fork (verified source on Sourcify, implementation [`0x37686928DDf77BE20fc4199f03f0638d90D9907E`](https://etherscan.io/address/0x37686928DDf77BE20fc4199f03f0638d90D9907E)) shows that an issuer needed NAV data next to the token. Its design answers that product's own needs and was not used as a model. Read against the list above, it differs on several points:

- the NAV is set by `MINTER_ROLE`;
- the valuation point is a daily epoch with a fixed 06:00 UTC cut-off, and the precision is fixed at 4 decimals;
- a past value can be overwritten, with no event that marks it as a correction;
- publishing a NAV fills up to 15 earlier days without a value with the new one.

This reading covers the verified source code only. The issuer's off-chain procedures may address these points, and it is not a review of the product.

#### 8.9.2 Other improvements

Each row starts from a gap of Part A or from the v3.3.0 code, and says where the change would go: the standard, the EVM implementation, or a CMTA document.

| Area | Today (standard / CMTAT v3.3.0) | Improvement | Where | Hong Kong driver |
|---|---|---|---|---|
| Pause scope | The standard leaves it to the issuer (#6). In v3.3.0 a pause blocks transfers, non-zero approvals and the holder and cross-chain burn paths, but not issuer `mint`, `burn` or `forcedTransfer`. Issuer mint and burn are blocked only by deactivation or a frozen address (`ValidationModule._canMintByModuleAndRevert` / `_canBurnByModuleAndRevert`). | An optional flag that makes the pause also stop issuance and burning, so a full stop needs one action. | Standard and EVM | HK-EMG-002 |
| Unpause | `pause` and `unpause` are guarded by the same `PAUSER_ROLE`. | A separate unpause role, so the fast emergency key cannot lift its own pause. | EVM | HK-EMG-005 |
| Admin powers | The default admin implicitly holds every role (`AccessControlModule.hasRole`). | An option at deployment to turn the implicit grant off, so the admin only grants roles. | EVM | HK-GOV-002 |
| Admin hand-over | One-step `grantRole` / `revokeRole`; no built-in delay. | A two-step admin transfer with a delay, for example OpenZeppelin `AccessControlDefaultAdminRules`. | EVM | HK-GOV-003 |
| Supply cap | Not in the standard. On EVM it needs `RuleMaxTotalSupply` or `RuleIssuanceCap` behind a RuleEngine (P2). | An optional cap in the standard, and a native cap module so a single-rule P1 token can have one. | Standard and EVM | HK-ISS-004 |
| Venue-only transfers | Rules v0.7.0 cannot express "sender or recipient is a venue": the RuleEngine combines rules with AND, and each address-list rule checks one side. | A rule that accepts a transfer when either side is on a venue list, so P2P bans (HK-TRF-005) need no per-transfer approval. | Rules | HK-TRF-005 |
| Burning a de-listed holder | With `RuleWhitelist`, a burn needs the holder to be listed, so after removal the holder must be listed again for the burn, or `forcedTransfer` used (§8.8). | An option on the rule to accept issuer burns from unlisted holders, or a documented redeem-then-remove order. | Rules | HK-RED-002, HK-CUS-001 |
| Register reference on mint and burn | `mint(account, value, data)` and `burn(account, value, data)` carry a free `bytes data` field, recorded in the `Mint` and `Burn` events. The [ERC-3643](https://eips.ethereum.org/EIPS/eip-3643) overloads and `batchMint` carry none. | A documented convention for its content, such as the register entry or dealing reference, so the indexer can match each event to the register. | Standard (guidance) | HK-OBS-001, HK-OBS-002 |
| Redemption | Not in the standard. | Guidance that a burn records the cancellation, not the payment, plus an optional request-and-confirm pattern for products that need it. | Standard (guidance) | HK-RED-001 |
| Equivalency template | Marks the whitelist rules as not checking mint and burn, and counts access control as mandatory while the standard lists it as optional (§15). | Align the template with the code and with the standard, through an issue on the template repository. | CMTA document | §8.1, §8.8, §15 |

### Main Hong Kong references for §8

The Hong Kong rationale column of the matrices relies mainly on:

- [SFC circular 26EC22 (revised 20 Apr 2026), tokenisation of SFC-authorised investment products](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22): ¶11 operational compatibility, ¶13 permissioned token, ¶21 material changes, fn 3 burn and re-issue.
- [SFC circular 23EC52 (2 Nov 2023), tokenised securities-related activities](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52): ¶13 product provider responsibility, ¶31 whitelisting.
- [23EC52 Appendix (Parts A and B)](https://apps.sfc.hk/edistributionWeb/api/circular/openAppendix?lang=EN&refNo=23EC52&appendix=0): Part A (b)(i) audit, (b)(iv) administrative controls, (f) AML.
- [SFC circular 25EC57 (3 Nov 2025), expansion of VATP products and services](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=25EC57): ¶13 whitelisting.
- [SFC circular 25EC44 (15 Aug 2025), custody of virtual assets by VATPs](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=25EC44): HSM, MPC and multi-sig all named; ¶5 no smart contracts in cold wallets.
- [HKMA custody guidance Annex (27 May 2026)](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20260527-7-EN/20260527-7-EN.pdf): ¶11(a) HSM, ¶11(c) no smart contracts in cold wallets, ¶11(i) key sharding.
- [SFC circular 26EC23 (20 Apr 2026), secondary trading of tokenised SFC-authorised products](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC23): ¶12 and ¶20 iNAV, data source and price-deviation alert; ¶15(d) venue-only trading; ¶22 suspension.
- [HKMA, Risk management considerations related to the use of DLT (16 Apr 2024)](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20240416-1-EN/20240416-1-EN.pdf): item 6, preference for widely accepted standards.

---

## 9. Proposed architecture

This section turns the requirements into a system design. It covers which components exist, what goes on-chain and what stays off-chain, how the two are reconciled, how a fund dealing cycle maps to token operations, and which preset configurations are offered.

### 9.1 Layering

The diagram shows the components and the flows between them. The off-chain side is authoritative: it drives the on-chain token through role-gated calls, and the token reports back through events.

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
    TOKEN["Base token (EVM: CMTAT Standard)<br/>ERC-20 + mint/burn + freeze/partial freeze<br/>+ forced transfer + pause/deactivate<br/>+ documents/terms"]
    RULES["Transfer rule<br/>P1: RuleWhitelist (direct)<br/>P2: RuleEngine + rules"]
    MODS["Optional modules (profile-specific):<br/>SnapshotEngine, debt data"]
  end
  ELIG -- "add / remove address" --> RULES
  OPS -- "role-gated calls" --> TOKEN
  DOCS -- "URI + hash" --> TOKEN
  TOKEN -. "transferred() hook" .-> RULES
  TOKEN -. "operateOnTransfer() (SnapshotEngine)" .-> MODS
  TOKEN -- "events" --> IDX
  RULES -- "events" --> IDX
  OPS -- "rule admin (timelock)" --> RULES
  REG <-- "reconcile daily / cut-off" --> IDX
  CASH -- "settlement confirmation" --> OPS
```

### 9.2 What belongs on-chain and what stays off-chain

For each kind of data or decision, where it lives and why. The rule of thumb is to put on-chain only what the ledger needs to enforce transfers and prove what happened.

| Concern | On-chain | Off-chain | Rationale |
|---|---|---|---|
| Balances and transfers of tokens | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> | Mirrored in the register | Ledger function |
| Legal title / register of record | Only if the documents designate the ledger as register | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> (default golden source) | [26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶10–11; precedent D-06 |
| Eligibility decision | Yes/no entry (classes through separate whitelists, D-CMP-01) | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> Full KYC, investor type | Privacy (HK-PRV-001) |
| Personal data | <strong><span style="color: #b00020;">&#x2718;</span></strong> Never | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> | [23EC52 App. A](https://apps.sfc.hk/edistributionWeb/api/circular/openAppendix?lang=EN&refNo=23EC52&appendix=0) (e) |
| Legal documents | URI + hash | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> Full text | Integrity + privacy |
| NAV / pricing | <strong><span style="color: #b00020;">&#x2718;</span></strong> (base); optional separate oracle | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> iNAV feed | [26EC23](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC23) ¶20 |
| Distributions / coupons | <strong><span style="color: #b00020;">&#x2718;</span></strong> (base); optional module | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> Paying agent | Separation |
| Settlement finality | Per documents | Per documents | HK-STL-001 |
| Enforcement legal basis | Opaque reference in `data` | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> Case file | Due process + privacy |
| Governance approvals | Multisig or quorum-key approvals and timelock transactions | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> Approval records | Evidence |

### 9.3 Reconciliation and observability

How the indexer keeps the on-chain token and the off-chain register in agreement, and what happens when they differ.

- The indexer consumes all events listed in HK-OBS-001 from a finalised block depth (HK-OPS-006). It rebuilds balances, frozen amounts, whitelist state (`AddAddress`, `AddAddresses`, `RemoveAddress`, `RemoveAddresses`), rule configuration and role holders on the token and the rule.
- Daily and at each dealing cut-off it compares: `totalSupply` vs units outstanding in the register; per-address balances vs register positions (or distributor/nominee aggregates); role holders vs the approved role inventory.
- Any break opens an incident ticket. Material breaks can trigger a pause (RB-03).

### 9.4 Fund subscription / redemption state machine (P-FUND reference)

A reference sequence for a fund: the order in which cash, register and token change during subscription and redemption. It shows why minting comes only after cash is confirmed and the register is updated.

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

Profiles are named configurations of the same base token. A product starts from HK-P1 and moves to another profile only when one of its requirements cannot be met otherwise.

The diagram shows the order in which a product's needs move it away from HK-P1. Each question is a requirement the default profile cannot meet; a product that answers no to all of them stays on HK-P1.

```mermaid
flowchart TD
  START["New product or class:<br/>start from HK-P1"] --> Q1{"On-chain debt data needed?<br/>(bonds, notes)"}
  Q1 -->|"yes"| PD["HK-P3-DEBT"]
  Q1 -->|"no"| Q2{"On-chain record dates needed?<br/>(shares)"}
  Q2 -->|"yes"| PE["HK-P3-EQ"]
  Q2 -->|"no"| Q3{"Backed by a physical asset?<br/>(gold)"}
  Q3 -->|"yes"| PP["HK-P3-PHYS<br/>P2 with a supply cap or reserve rule"]
  Q3 -->|"no"| Q4{"More than a yes/no list?<br/>venue-only transfers, caps,<br/>holder limits, windows"}
  Q4 -->|"yes"| P2["HK-P2<br/>RuleEngine holding RuleWhitelist<br/>and further rules"]
  Q4 -->|"no"| P1["HK-P1<br/>RuleWhitelist set directly"]
```

| Profile | Base | Additions | Typical use |
|---|---|---|---|
| **HK-P1** | CMTAT v3.3.0 `CMTATStandardStandalone` + Rules v0.7.0 `RuleWhitelist` set directly as rule engine | None | AUTH fund classes (primary only), TS with yes/no eligibility |
| **HK-P2** | Same token, with RuleEngine v3.0.0-rc7 in place of the single rule, holding `RuleWhitelist` plus further rules | Per-class rules (venue-only transfers, caps, holder limits, windows) | AUTH with secondary trading (HK-TRF-005), WHS, RCV |
| **HK-P3-DEBT** | `CMTATStandaloneDebt` (on-chain debt data + snapshots) | RuleEngine holding `RuleWhitelist` and a supply-cap rule (HK-ISS-004); SnapshotEngine if on-chain record dates are required | Bonds and notes |
| **HK-P3-EQ** | `CMTATStandaloneSnapshot` | RuleEngine holding `RuleWhitelist` and a supply-cap rule (HK-ISS-004); SnapshotEngine | Shares with on-chain record dates |
| **HK-P3-PHYS** | P2 | RuleEngine holding `RuleWhitelist` and `RuleMaxTotalSupply`, or `RuleChainlinkPoR` where an attested reserve feed exists | Gold / physical |

**How the P2 RuleEngine works** (RuleEngine v3.0.0-rc7 and Rules v0.7.0, read at the pinned commits):

- **Every rule must accept.** On each transfer, mint and burn, the engine calls the rules in order, and the first rule that rejects reverts the operation. The read-only checks such as `canTransfer` return the first non-zero restriction code, from `RuleEngineBase.sol`. The engine holds at most 10 rules by default (`DEFAULT_MAX_RULES`). An engine with no rules accepts everything, so removing the whitelist rule from it has the same effect as detaching it from the token (HK-TRF-009).
- **The token must be bound.** The engine accepts calls only from a bound token (`onlyBoundToken`), so binding the token is a deployment step; otherwise every transfer reverts.
- **Engine roles.** `DEFAULT_ADMIN_ROLE` holds every role implicitly and alone changes the rule limit; `RULES_MANAGEMENT_ROLE` adds and removes rules; `COMPLIANCE_MANAGER_ROLE` binds and unbinds tokens. A rule's address cannot receive a role.
- **Supply-cap rules.** `RuleMaxTotalSupply` and `RuleIssuanceCap` change the cap under `MAX_TOTAL_SUPPLY_ROLE`. Both take the token address at construction, so they are deployed after the token. `RuleIssuanceCap` keeps a counter, so it accepts calls only from its bound caller: the RuleEngine, bound under `COMPLIANCE_MANAGER_ROLE`.
- **Conditional-transfer rule.** `RuleConditionalTransferLight` stores approvals that `OPERATOR_ROLE` grants per transfer (sender, recipient, value) and consumes them when the transfer runs.

**Who holds the extra keys in other profiles.** HK-P2 replaces the single rule with a RuleEngine that has its own access control (above), and holds rules that each have their own roles (address-list add and remove roles, supply-cap settings, transfer approvals). Changing the rule set changes who can hold the token, so engine and rule administration go to the governance multisig with the timelock (HK-TRF-007). Day-to-day list entries go to the eligibility service, as for `RuleWhitelist` in §8.8. HK-P3 variants add debt and snapshot roles. These are low-impact data roles, held by product operations with four-eyes review.

### Main Hong Kong references for §9

Hong Kong sources behind the on-chain / off-chain split and the reconciliation design.

- [SFC circular 26EC22 (revised 20 Apr 2026), tokenisation of SFC-authorised investment products](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22): ¶10–11 ownership records kept by the product provider.
- [23EC52 Appendix (Parts A and B)](https://apps.sfc.hk/edistributionWeb/api/circular/openAppendix?lang=EN&refNo=23EC52&appendix=0): Part A (c)(iii) reconciliation, (e) data privacy.
- [SFC circular 26EC23 (20 Apr 2026), secondary trading of tokenised SFC-authorised products](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC23): ¶20 iNAV publication.
- [ChinaAMC Digital OFC prospectus (26 Oct 2026), Schedule 6](https://www.chinaamc.com.hk/jeecg-boot/sys/common/static/temp/E-Prospectus-ChinaAMCDigitalOFC-EN_1792964983455.pdf): precedent: the off-chain register prevails; distributor nominee holdings.

---

## 10. Feature profile table

A one-page view of every feature, sorted into five columns: part of every deployment (*Core*), on by default (*Recommended*), enabled on a documented need (*Optional*), tied to an asset type (*Asset-specific*), or left out of the first release (*Excluded*). The last three columns show where each feature is found in CMTAT v3.3.0 on EVM: in the recommended P1 configuration, in the Allowlist variant (the alternative), and in any other deployment variant.

### 10.1 Recommended CMTAT version and variant (EVM)

| Profile | Recommended version | Deployment contracts | When to use it |
|---|---|---|---|
| **HK-P1 (default)** | CMTAT **v3.3.0** + Rules **v0.7.0**, conditional on an independent audit of the exact commits and configuration (HK-SEC-001). Fallback for the token: **v3.0.0** Standard (Halborn-audited). Rules v0.7.0 is tested against v3.0.0 but not audited; an audited Rules release is planned for February 2027 (Halborn, December 2026), and P1 should move to it. | `CMTATStandardStandalone` + `RuleWhitelist` (`AccessControl` flavour), the rule set directly with `setRuleEngine` | Yes/no eligibility is enough: every holder is either listed or not. Covers most fund classes without secondary trading and most tokenised securities. |
| **HK-P2** | CMTAT **v3.3.0** + RuleEngine **v3.0.0-rc7** + Rules **v0.7.0**, conditional on an audit of all three. The RuleEngine and Rules audit by Halborn (December 2026) leads to an audited release planned for February 2027, which P2 should then use | Same token; a `RuleEngine` holding `RuleWhitelist` and further rules (e.g. `RuleMaxTotalSupply`, `RuleIssuanceCap`, `RuleConditionalTransferLight`, `RuleMaxBalance`) | More than a yes/no list is needed: transfers only to or from venue addresses (HK-TRF-005), a supply cap, holder limits, per-transfer approval. |
| **HK-P3** | CMTAT **v3.3.0** | `CMTATStandaloneDebt` or `CMTATStandaloneDebtEngine` (debt data on an external engine), `CMTATStandaloneSnapshot` (§9.5) | On-chain debt data or on-chain record dates are required. |

**Why CMTAT Standard with `RuleWhitelist`:**

- **Separation of whitelist powers.** Adding and removing entries are two roles (`ADDRESS_LIST_ADD_ROLE`, `ADDRESS_LIST_REMOVE_ROLE`). Only the token's governance admin can detach the rule. The rule's own admin implicitly holds both list roles, so it sits with governance too. The Allowlist variant puts the entries and the on/off switch under one role (`ALLOWLIST_ROLE`).
- **Spender and mint/burn semantics are explicit.** `checkSpender` covers `transferFrom` spenders (HK-TRF-006). Mint requires a listed recipient and burn a listed holder. `allowMint` and `allowBurn` can close issuance or redemption independently.
- **The same token grows into P2 without redeployment.** Replacing the single rule by a RuleEngine holding the whitelist plus a supply cap or a venue rule is one governed `setRuleEngine` call. That is still a material change to consult on (HK-UPG-005), but it avoids a migration.
- **Integrators get the [ERC-1404](https://github.com/ethereum/EIPs/issues/1404) views** (`detectTransferRestriction`, `messageForTransferRestriction`), with a reason code for each rejection (codes 21–25 for the whitelist).
- **It is consistent with market practice.** The ChinaAMC tokens (D-06) also restrict transfers with a whitelist behind a rule engine. That shows the approach is accepted in a live product, not that their implementation should be reused: the recommendation rests on the requirements and on upstream CMTA code.

**How a transfer is checked in P1.** The sequence below follows a `transferFrom` through CMTAT v3.3.0 `CMTATStandardStandalone` and Rules v0.7.0 `RuleWhitelist`, at the pinned commits. The token runs its own checks first, then calls the rule; any failed check reverts the whole call, and only a transfer that passes them all moves balances and emits events.

```mermaid
sequenceDiagram
  participant S as Spender
  participant T as Token (CMTAT v3.3.0)
  participant R as RuleWhitelist (Rules v0.7.0)
  participant I as Indexer
  S->>T: transferFrom(from, to, value)
  Note over T: 1. Unfrozen balance of from covers value<br/>(partial freeze), else revert
  Note over T: 2. Token not paused, else revert
  Note over T: 3. Spender, from and to not frozen, else revert
  T->>R: transferred(spender, from, to, value), under a reentrancy guard
  Note over R: 4. Spender listed (when checkSpender is on)<br/>5. from listed<br/>6. to listed<br/>else revert with a restriction code
  R-->>T: returns (read-only check)
  T->>T: allowance spent, balances moved
  T-->>I: Transfer event
```

The other paths differ in a few points:

- **A plain `transfer`** passes no spender, so the token calls the rule's three-argument `transferred(from, to, value)` and the spender check (step 4) does not apply.
- **Mint and burn** replace steps 2 and 3 with a check that the token is not deactivated and that the recipient (mint) or holder (burn) is not frozen. A pause therefore stops holder transfers but not minting or burning (HK-EMG-002). In the rule, `allowMint` or `allowBurn` must be on, and only the recipient of a mint or the holder of a burn must be listed.
- **The read-only views** that integrators call before a transfer (`canTransfer`, `detectTransferRestriction`) evaluate the same conditions without reverting (HK-TRF-003).

*Code:* `CMTATBaseCommon.transferFrom` and `_checkTransferred`, `CMTATBaseRuleEngine._checkTransferred`, `ValidationModuleRuleEngine._transferred`, `ValidationModule._canTransferStandardByModuleAndRevert` (CMTAT `08b4fd02`); `RuleWhitelistBase._detectTransferRestriction` and `_detectTransferRestrictionFrom` (Rules `492f7a5a`).

**What it costs, and how P1 handles it:**

- **Two contracts to audit and govern instead of one.** Rules v0.7.0 has not been audited (see its README). An AI-tool review (Nethermind AuditAgent) is not an audit. Halborn is auditing the latest versions of the RuleEngine and the Rules in December 2026, and CMTA plans an audited release for February 2027; the report is not yet published.
- **Every transfer calls an external contract.** A bug or revert in the rule blocks transfers (T-08, T-10). v3.3.0 adds a reentrancy guard on this path in the Standard variant.
- **The Standard variant contains functions P1 does not use:** [ERC-7802](https://eips.ethereum.org/EIPS/eip-7802) cross-chain mint/burn, the CCIP admin, holder `burnFrom` / `burn`, and the [ERC-2771](https://eips.ethereum.org/EIPS/eip-2771) forwarder. They stay unusable by configuration, which is checked at deployment and by role reconciliation:
  - `CROSS_CHAIN_ROLE`, `BURNER_FROM_ROLE` and `BURNER_SELF_ROLE` are never granted;
  - no CCIP admin is set;
  - the forwarder is set to `address(0)`.
- **Detaching the rule makes the token permissionless.** The protection is the governance admin and its timelock, plus an alert on the `RuleEngine` event (HK-TRF-009).

**The Allowlist variant (`CMTATStandaloneAllowlist`) remains a valid alternative.** It has a smaller code surface: no external rule and no cross-chain code. It suits an issuer that prefers a single contract and accepts that one role controls both the entries and the on/off switch.

### 10.2 Feature table

Legend for the three CMTAT columns:

- <strong><span style="color: #1e7e34;">&#x2714;</span></strong>: present and used.
- <strong><span style="color: #b00020;">&#x2718;</span></strong>: absent.
- **Present, disabled**: the code is there, but P1 keeps it unusable by configuration (role not granted, address set to zero).
- **External**: provided outside the token contract.

| Feature | Core | Recommended | Optional | Asset-specific | Excluded (initial release) | P1: v3.3.0 `CMTATStandardStandalone` + `RuleWhitelist` (recommended) | Alternative: v3.3.0 `CMTATStandaloneAllowlist` | Other v3.3.0 variant |
|---|---|---|---|---|---|---|---|---|
| [ERC-20](https://eips.ethereum.org/EIPS/eip-20) interface, fixed decimals | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> | | | | | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> | All |
| Role-gated mint / burn | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> | | | | | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> | All |
| Permissioned transfers (whitelist) | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> | | | | | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> `RuleWhitelist` (external rule; separate add/remove roles) | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> built-in allowlist (one role) | Rule or RuleEngine in all variants except Allowlist and Light |
| Pre-transfer check views | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> | | | | | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> `canTransfer`, [ERC-7943](https://eips.ethereum.org/EIPS/eip-7943), [ERC-1404](https://github.com/ethereum/EIPs/issues/1404) views with rule codes | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> `canTransfer`, [ERC-7943](https://eips.ethereum.org/EIPS/eip-7943) | All |
| Address freeze | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> | | | | | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> | All |
| Pause / unpause | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> | | | | | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> | All |
| Deactivation | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> | | | | | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> | All |
| Document / terms reference (URI + hash) | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> | | | | | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> native [ERC-1643](https://github.com/ethereum/EIPs/issues/1643) + `terms` | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> native [ERC-1643](https://github.com/ethereum/EIPs/issues/1643) + `terms` | All except Light |
| Events for all privileged actions | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> | | | | | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> (token and rule) | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> | All |
| Partial freeze | | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> | | | | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> | All except Light |
| Burn-and-re-issue (recovery / migration) | | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> | | | | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> `burnAndMint` | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> `burnAndMint` | All |
| External timelock + multisig governance | | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> | | | | External | External | External |
| Immutable deployment | | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> | | | | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> (Standalone) | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> (Standalone) | Every variant except UUPS has a Standalone form |
| Forced transfer | | | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> (legal basis) | | | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> | All except Light (Light has `forcedBurn`) |
| Supply cap | | | | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> (P-DEBT, P-EQ, P-PHYS) | | <strong><span style="color: #b00020;">&#x2718;</span></strong> in P1; `RuleMaxTotalSupply` / `RuleIssuanceCap` behind a RuleEngine (P2) | <strong><span style="color: #b00020;">&#x2718;</span></strong> | Any variant with a RuleEngine |
| RuleEngine with several rules | | | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> (P2) | | | Same token, rule replaced by a RuleEngine | <strong><span style="color: #b00020;">&#x2718;</span></strong> | All except Allowlist and Light |
| Snapshots | | | | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> (P-DEBT, P-EQ, P-RCV) | | <strong><span style="color: #b00020;">&#x2718;</span></strong> | <strong><span style="color: #b00020;">&#x2718;</span></strong> | Snapshot, Debt, DebtEngine |
| Debt data / credit events | | | | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> (P-DEBT) | | <strong><span style="color: #b00020;">&#x2718;</span></strong> | <strong><span style="color: #b00020;">&#x2718;</span></strong> | Debt, DebtEngine |
| Holder enumeration | | | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> | | | <strong><span style="color: #b00020;">&#x2718;</span></strong> | <strong><span style="color: #b00020;">&#x2718;</span></strong> | HolderList |
| Upgradeable proxy | | | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> (with HK-UPG-003) | | | `CMTATStandardUpgradeable` | `CMTATUpgradeableAllowlist` | Every variant has an Upgradeable form; `CMTATUpgradeableUUPS` is a separate, lighter base (no [ERC-7551](https://github.com/ethereum/ERCs/pull/1211) enforcement, no reentrancy guard) |
| On-chain distributions | | | | | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> | <strong><span style="color: #b00020;">&#x2718;</span></strong> | <strong><span style="color: #b00020;">&#x2718;</span></strong> | None (IncomeVault is separate and unaudited) |
| DvP escrow | | | | | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> (separate project) | <strong><span style="color: #b00020;">&#x2718;</span></strong> | <strong><span style="color: #b00020;">&#x2718;</span></strong> | None |
| On-chain NAV | | | | | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> | <strong><span style="color: #b00020;">&#x2718;</span></strong> | <strong><span style="color: #b00020;">&#x2718;</span></strong> | None in v3.3.0; proposed `CMTATStandaloneNAV` and `CMTATStandaloneNAVEngine` (§8.9.1) |
| Cross-chain ([ERC-7802](https://eips.ethereum.org/EIPS/eip-7802), CCIP) | | | | | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> | Present, disabled (no `CROSS_CHAIN_ROLE`, no CCIP admin) | <strong><span style="color: #b00020;">&#x2718;</span></strong> | All except Allowlist, Light and Debt |
| [ERC-2771](https://eips.ethereum.org/EIPS/eip-2771) meta-tx | | | | | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> | Present, disabled (forwarder `address(0)` on token and rule) | Present, disabled (forwarder `address(0)`) | UUPS, Snapshot, HolderList, [ERC-1363](https://eips.ethereum.org/EIPS/eip-1363), [ERC-7551](https://github.com/ethereum/ERCs/pull/1211) (absent from Light, Debt, DebtEngine, Permit) |
| [ERC-2612](https://eips.ethereum.org/EIPS/eip-2612) permit, [ERC-1363](https://eips.ethereum.org/EIPS/eip-1363) | | | | | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> | <strong><span style="color: #b00020;">&#x2718;</span></strong> | <strong><span style="color: #b00020;">&#x2718;</span></strong> | Permit, [ERC-1363](https://eips.ethereum.org/EIPS/eip-1363) |
| Holder self-burn / `burnFrom` | | | | | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> | Present, disabled (no `BURNER_FROM_ROLE`, `BURNER_SELF_ROLE`) | <strong><span style="color: #b00020;">&#x2718;</span></strong> | All except Allowlist, Light and Debt |
| On-chain identity (ONCHAINID) | | | | | <strong><span style="color: #1e7e34;">&#x2714;</span></strong> | <strong><span style="color: #b00020;">&#x2718;</span></strong> | <strong><span style="color: #b00020;">&#x2718;</span></strong> | None ([ERC-3643](https://eips.ethereum.org/EIPS/eip-3643) interfaces are partial, without identity) |

The variant columns come from the inheritance of the v3.3.0 deployment contracts (`contracts/deployment/`, `contracts/modules/`) and from the Rules v0.7.0 sources. Re-check them against the exact commits that are audited.

### Main Hong Kong references for §10

Hong Kong sources that decide what is core and what is excluded.

- [SFC circular 26EC22 (revised 20 Apr 2026), tokenisation of SFC-authorised investment products](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22): ¶13 permissioned token, fn 3 burn and re-issue.
- [23EC52 Appendix (Parts A and B)](https://apps.sfc.hk/edistributionWeb/api/circular/openAppendix?lang=EN&refNo=23EC52&appendix=0): Part A (b)(iv) mint, burn, transfer restrictions and reversals.
- [HKMA, Sale and distribution of tokenised products (20 Feb 2024)](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20240220-10-EN/20240220-10-EN.pdf): the same administrative controls for bank-distributed products.

---

## 11. Threat model and risk register

Threats to the token and its operating model. Each has a qualitative rating, the controls that address it, the requirements that implement those controls, and the risk that remains.

L = likelihood and I = impact, each rated H/M/L. Ratings are a qualitative engineering judgement.

| ID | Threat | L | I | Primary mitigations | Requirements | Residual / notes |
|---|---|---|---|---|---|---|
| T-01 | Compromise of `DEFAULT_ADMIN_ROLE` on the token or the rule (all powers: in both contracts the admin holds every role) | M | H | High-threshold multisig or quorum key (MPC or HSM), timelock, real-time alerting | HK-GOV-002, -003, -005, HK-OBS-003 | Inherent in the CMTAT design (D-ENG-04) |
| T-02 | Compromise of minter key leading to over-issuance | M | H | Multisig/four-eyes, supply cap, reconciliation, pause (blocks transfers of over-issued units, not minting), revoke `MINTER_ROLE` | HK-ISS-003, -004, HK-OBS-002 | Cap not native in CMTAT |
| T-03 | Malicious or erroneous insider forced transfer | L | H | Admin-only, legal-basis procedure, event audit, disclosure | HK-ENF-003, -004, -005 | Forced transfer bypasses pause and validation |
| T-04 | Upgrade or admin abuse introducing malicious logic | L | H | Immutable default; timelock, separate ProxyAdmin, re-audit | HK-UPG-002, -003, -005 | N/A for P1 |
| T-05 | Transfer-restriction bypass via a secondary path (batchTransfer, [ERC-1363](https://eips.ethereum.org/EIPS/eip-1363), permit, cross-chain, meta-tx) | M | H | Variant minimisation, invariant tests, audit | HK-TRF-008, HK-INT-002..004 | `batchTransfer` (`MINTER_ROLE` only) runs `_checkTransferred`, rule included (`0_CMTATBaseCommon.sol` `_minterTransferOverride`, read at `08b4fd02`); confirm in audit |
| T-06 | Whitelist rule detached or replaced (`setRuleEngine`), rule settings changed (`allowMint`, `allowBurn`, `checkSpender`), or whitelist mis-administered | M | H | Rule detachment only by the timelocked governance admin; alert on `RuleEngine` and rule configuration events; separate add and remove roles; dual control on venue and custodian entries | HK-TRF-007, -009, HK-CUS-004 | Detaching the rule makes the token permissionless |
| T-07 | Compromised eligibility service whitelists ineligible addresses | M | H | Service hardening, rate limits, reconciliation to the KYC system, monitoring | HK-TRF-002, HK-OBS-002 | Off-chain dependency |
| T-08 | Bug in, or malicious, rule or RuleEngine | M | H | Audited rule (and engine in P2), admin-only change, timelock, reentrancy review | HK-TRF-007, HK-SEC-005, HK-SEC-001 | Rules v0.7.0 and RuleEngine v3.0.0-rc7 unaudited; Halborn audit of the latest versions in December 2026, audited release planned for February 2027 |
| T-09 | Reentrancy via external hooks (rule engine, snapshot engine, [ERC-1363](https://eips.ethereum.org/EIPS/eip-1363) receiver) | L | M | Avoid hooks in P1; guards; review | HK-SEC-005 | v3.3.0 guard only in some variants |
| T-10 | DoS: unbounded loops (`holders()`, large batches); a rule or engine that reverts and blocks all transfers | M | M | Bounded batches, `holdersInRange`, rule-failure runbook RB-10 (pause, then replace the rule through governance) | HK-ISS-006, HK-LCA-004, HK-OPS-001 | |
| T-11 | Holder key loss or theft | H | M | Freeze + recovery (forced transfer / burn-and-re-issue) | HK-CUS-001, -002 | Recovery needs legal basis |
| T-12 | Social engineering of the recovery process | M | H | Identity re-verification, multi-party approval, cooling-off | HK-CUS-002 | |
| T-13 | Personal data leaked on-chain via `data` / `information` fields | M | H | Opaque references only; operator-tool validation | HK-PRV-001..003 | Irreversible once published |
| T-14 | Register and ledger divergence | M | H | Golden-source rule, daily reconciliation, incident process | HK-ISS-007, HK-OBS-002 | |
| T-15 | Chain fork, reorganisation or outage; finality ambiguity | L | H | Confirmation depth, canonical-chain policy, migration plan | HK-OPS-002, -006, HK-STL-001 | |
| T-16 | Front-running / MEV on whitelist changes or pause (e.g. moving tokens before a freeze lands) | L | M | Private transaction submission for enforcement; atomic freeze-then-act; pause first | HK-ENF-004 | Limited relevance when all holders are permissioned |
| T-17 | Approve/allowance race ([EIP-20](https://eips.ethereum.org/EIPS/eip-20) known issue) | L | L | UI sets allowance to 0 first; P1 discourages allowances | HK-TOK-001 | |
| T-18 | Precision / rounding errors in unit conversion (NAV, coupons) | M | M | Off-chain calculation with documented rounding; fixed decimals | HK-TOK-003, -006 | |
| T-19 | Accidental transfer to a wrong but eligible address | M | L | Pre-transfer checks; recovery via forced transfer with legal basis | HK-TRF-003, HK-ENF-003 | |
| T-20 | Signature replay (permit, meta-tx) | L | M | Excluded in P1; if enabled, [EIP-712](https://eips.ethereum.org/EIPS/eip-712) domain separation and nonces | HK-INT-003, -004 | |
| T-21 | Compiler or EVM incompatibility on the target chain (`osaka`) | M | M | Chain capability check, deployment dry-run | HK-SEC-006 | |
| T-22 | Using unaudited code under an "audited" claim | M | H | Audit of exact commit; disclosure | HK-SEC-001, -002 | v3.3.0 currently unaudited |
| T-23 | Cash-token failure (stablecoin depeg, pause, blacklist) in settlement | L | H | Licensed cash tokens; per-token adapter; fallback rails | HK-STL-003 | Out of P1 scope |

### Main Hong Kong references for §11

Hong Kong sources that name the threats addressed here.

- [23EC52 Appendix (Parts A and B)](https://apps.sfc.hk/edistributionWeb/api/circular/openAppendix?lang=EN&refNo=23EC52&appendix=0): Part A (b)(ii) network risks such as 51% attacks and finality, (b)(iv) note on administrative key loss, (d) migration, (e) privacy.
- [SFC circular 26EC22 (revised 20 Apr 2026), tokenisation of SFC-authorised investment products](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22): ¶12 cybersecurity and BCP, fn 3 theft remediation.
- [HKMA custody guidance Annex (27 May 2026)](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20260527-7-EN/20260527-7-EN.pdf): ¶9–11 recovery, whitelist and key controls.
- [HKMA, Risk management considerations related to the use of DLT (16 Apr 2024)](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20240416-1-EN/20240416-1-EN.pdf): smart-contract and key-management risks.

---

## 12. Test and assurance plan

How each requirement is proven: automated tests, rehearsals and tabletop exercises in §12.1, and independent assurance work in §12.2.

### 12.1 Test suites and requirement traceability

Each test ID is referenced from the *Acceptance / test* column in §7. The paragraph after the table names the requirements that are checked by document or process review instead of by a test.

| Test ID | Description | Type | Requirements |
|---|---|---|---|
| T-TOK-01 | [EIP-20](https://eips.ethereum.org/EIPS/eip-20) conformance (interfaces, events, zero-value transfers) | Unit | HK-TOK-001, -004 |
| T-TOK-02 | Revert semantics and error selectors | Unit | HK-TOK-002 |
| T-TOK-03 | Decimals immutable and equal to configuration | Unit | HK-TOK-003 |
| T-TOK-04 | Zero-value transfer emits `Transfer`; mint and burn emit `Transfer` from / to `0x0` | Unit | HK-TOK-004 |
| T-TOK-05 | Name / symbol / tokenId management, admin-only, evented | Unit | HK-TOK-005 |
| T-ISS-01 | Mint by non-minter reverts; admin implicit role documented | Unit | HK-ISS-001, HK-GOV-002 |
| T-ISS-02 | Mint to a non-whitelisted, frozen or zero address reverts; mint while `allowMint` is false reverts; mint after deactivation reverts | Unit | HK-ISS-002 |
| T-ISS-03 | Maker-checker workflow evidence | Process | HK-ISS-003 |
| T-ISS-04 | Mint exceeding the cap reverts (if a cap is implemented) | Unit | HK-ISS-004 |
| T-ISS-05 | Batch length mismatch, empty batch, max-size batch | Unit / gas | HK-ISS-006 |
| T-RED-01 | Holder burn paths unavailable or revert | Unit | HK-RED-002 |
| T-RED-02 | `burnAndMint` requires both roles; atomicity | Unit | HK-RED-003 |
| T-RED-03 | Maturity sequence: burn all → flag redeemed → pause → deactivate | Integration | HK-RED-005, HK-EMG-003 |
| T-TRF-01 | Transfer / transferFrom to and from non-whitelisted addresses revert; detaching the rule is admin-only | Unit | HK-TRF-001 |
| T-TRF-02 | Differential fuzz: `canTransferFrom` result == actual transfer outcome | Fuzz | HK-TRF-003 |
| T-TRF-03 | Class separation (separate deployments / rules) | Integration | HK-TRF-004 |
| T-TRF-04 | Venue / omnibus transfers allowed; P2P blocked (P2) | Integration | HK-TRF-005, HK-CUS-003 |
| T-TRF-05 | Frozen or non-whitelisted spender cannot `transferFrom` (`checkSpender` = true) | Unit | HK-TRF-006 |
| T-TRF-06 | `setRuleEngine`, `setAllowMint`, `setAllowBurn` and `setCheckSpender` revert for non-admins and emit `RuleEngine`, `AllowMintUpdated`, `AllowBurnUpdated` and `CheckSpenderUpdated` | Unit | HK-TRF-007, HK-TRF-009 |
| T-ENF-01 | Freeze / unfreeze, events, blocked transfers | Unit | HK-ENF-001 |
| T-ENF-02 | Invariant: no account moves more than `max(0, balance − frozen)` under random operations, including `setFrozenTokens` above the balance | Invariant | HK-ENF-002 |
| T-ENF-03 | Forced transfer: role, events, destination policy, works while paused (documented) | Unit | HK-ENF-003 |
| T-EMG-01 | Pause blocks transfers and non-zero approvals (v3.3.0; `approve(…, 0)` stays available); unpause | Unit | HK-EMG-001 |
| T-EMG-02 | Mint / burn / forcedTransfer behaviour during pause matches the documented scope | Unit | HK-EMG-002 |
| T-EMG-03 | Deactivation requires pause; irreversible; post-deactivation behaviour documented | Unit | HK-EMG-003 |
| T-GOV-01 | Role matrix: each function callable only by its role (and admin) | Unit | HK-GOV-001 |
| T-GOV-02 | At deployment, the admin is held by the governance multisig or quorum key: signers and threshold checked on-chain, or the provider's policy checked (deployment verification) | Deployment | HK-GOV-002 |
| T-GOV-03 | Timelock enforces delay on sensitive actions; pause is not behind the timelock | Integration | HK-GOV-003 |
| T-GOV-04 | Two-step admin rotation and role revocation rehearsal | Integration | HK-GOV-004 |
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
| T-INT-01 | [ERC-165](https://eips.ethereum.org/EIPS/eip-165) `supportsInterface` for advertised IDs | Unit | HK-INT-001 |
| T-INT-02 | Cross-chain and self-burn functions revert: `CROSS_CHAIN_ROLE`, `BURNER_FROM_ROLE`, `BURNER_SELF_ROLE` held by no one; no CCIP admin | Unit | HK-INT-002, HK-RED-002 |
| T-INT-03 | Forwarder configuration; meta-tx disabled | Unit | HK-INT-003 |
| T-OBS-01 | Every privileged function emits its event | Unit | HK-OBS-001, HK-ISS-005 |
| T-OBS-02 | Indexer reconstructs the enforcement log | Integration | HK-ENF-005 |
| T-OBS-03 | Alerts on rule-engine change, rule configuration change, role grants, privileged transactions | Integration | HK-OBS-003, HK-TRF-009, HK-CUS-004 |
| T-OBS-04 | Role-inventory reconciliation report | Integration | HK-GOV-006 |
| T-SEC-01..05 | Invariants of HK-SEC-003: 01 supply conservation; 02 freeze (frozen ≤ balance, no transfer from, to or by a frozen account); 03 eligibility (no non-eligible address gains a balance except through enforcement); 04 pause; 05 supply-change paths | Invariant / fuzz | HK-SEC-003, HK-TRF-008 |
| T-SEC-06 | Reentrancy tests with malicious engine / receiver mocks | Unit | HK-SEC-005 |
| T-SEC-07 | Deployment dry-run on the target chain fork (EVM version) | Deployment | HK-SEC-006 |
| T-OPS-01 | Runbook tabletop for each RB-xx | Tabletop | HK-OPS-001 |
| T-OPS-02 | Reconciliation break drill | Rehearsal | HK-OBS-002, HK-ISS-007, HK-STL-004 |
| T-OPS-03 | 24/7 pause drill out of hours | Rehearsal | HK-EMG-004 |
| T-OPS-04 | Enforcement due-process tabletop | Tabletop | HK-ENF-004 |
| T-OPS-05 | Reorg handling in the indexer | Integration | HK-OPS-006 |

Requirements verified by document or process review rather than tests: HK-TOK-006, HK-RED-001, -004, HK-UPG-001, -005, HK-DOC-003, HK-LCA-002, -005, HK-STL-001, -002, HK-PRV-003, -004, HK-SEC-001, -002, HK-OPS-003..005.

### 12.2 Assurance activities

Assurance activities are carried out or attested by people outside the development team. They produce the evidence that regulators, auditors and the SFC may ask for.

| ID | Activity | Evidence | Requirements |
|---|---|---|---|
| A-01 | Independent smart-contract audit of the exact commit and configuration (token + any engine / rules) | Final report, remediation verification | HK-SEC-001 |
| A-02 | Static analysis (Slither, Aderyn) and fuzzing in CI | CI artefacts, triage log | HK-SEC-004 |
| A-03 | Key ceremony and key-management review | Ceremony minutes, attestation | HK-GOV-005 |
| A-04 | Security review of off-chain components (eligibility service, operator tools, indexer) | Pen-test report | HK-TRF-002, HK-PRV-001, -002 (threats T-07, T-13) |
| A-05 | Legal opinion on ownership representation, finality and enforcement powers (on request for AUTH) | Opinion | HK-RED-001, HK-ENF-003, [26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶16 |
| A-06 | BCP / DR test, including chain migration | Test report | HK-OPS-001, -002 |
| A-07 | Third-party verification of the tokenisation arrangement (on SFC request) | Report | [26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶15 |

### Main Hong Kong references for §12

Hong Kong sources that set the assurance expectations.

- [23EC52 Appendix (Parts A and B)](https://apps.sfc.hk/edistributionWeb/api/circular/openAppendix?lang=EN&refNo=23EC52&appendix=0): Part A (b)(i) audit "with a high level of confidence".
- [SFC circular 26EC22 (revised 20 Apr 2026), tokenisation of SFC-authorised investment products](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22): ¶14–16 smart-contract integrity, third-party audit and legal opinion on request.
- [HKMA, Sale and distribution of tokenised products (20 Feb 2024)](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20240220-10-EN/20240220-10-EN.pdf): smart-contract audits before distribution.
- [HKMA, Risk management considerations related to the use of DLT (16 Apr 2024)](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20240416-1-EN/20240416-1-EN.pdf): audit before deployment, upgrade compatibility.

---

## 13. Deployment and operations checklist

A step-by-step list for going live, followed by the runbooks for operating the token afterwards. Each step names the requirement it satisfies.

**Before deployment**

- [ ] Legal classification and regulatory route confirmed by counsel (§3); prior consultation with the SFC/HKMA completed (HK-OPS-005).
- [ ] Profile selected (P1/P2/P3) and decision log complete (§14).
- [ ] Exact commit pinned; independent audit complete; findings closed (HK-SEC-001).
- [ ] Target chain supports the compiler / EVM version; dry-run on a fork (HK-SEC-006).
- [ ] Decimals, name, symbol, tokenId, terms URI + hash reviewed four-eyes (HK-OPS-003).
- [ ] Forwarder = `address(0)` on the token and the rule; `CROSS_CHAIN_ROLE`, `BURNER_FROM_ROLE`, `BURNER_SELF_ROLE` not granted; no CCIP admin (HK-INT-002, -003, HK-RED-002).
- [ ] Key ceremony complete; multisigs or quorum-key policies (MPC or HSM) set up, and the timelock deployed, all tested (HK-GOV-005).

**At deployment**

- [ ] Deploy `RuleWhitelist` with the set-up key as admin, `forwarderIrrevocable` = `address(0)`, `checkSpender_` = true and `allowMintBurn` = true. Grant `ADDRESS_LIST_ADD_ROLE` and `ADDRESS_LIST_REMOVE_ROLE` to their designated holders (§8.8). Verify the source on the public verifier (HK-TRF-006).
- [ ] Deploy `CMTATStandardStandalone` with `forwarderIrrevocable` = `address(0)` and `engines_.ruleEngine` = the `RuleWhitelist` address, so the rule is in place from construction (event `RuleEngine`). Verify the source (HK-TRF-001, -009).
- [ ] Grant the token's operational roles (§8.8). Then, on both the token and the rule, move `DEFAULT_ADMIN_ROLE` to the governance multisig/timelock and revoke it from the set-up key, as a two-step handover (HK-GOV-004).
- [ ] P2 only: deploy the RuleEngine and pass it to the token's constructor instead of the rule; bind the token (`COMPLIANCE_MANAGER_ROLE`); deploy the cap rule with the token address and, for `RuleIssuanceCap`, bind the RuleEngine to it; add the rules (`RULES_MANAGEMENT_ROLE`); check `canTransfer` before the first mint.
- [ ] The eligibility service lists the first holders.
- [ ] Register documents (HK-DOC-001).
- [ ] Indexer and monitoring live before the first mint (HK-OBS-001..003).

**Why the deployment steps come in this order.** CMTAT and `RuleWhitelist` both take the admin address as a constructor parameter. If that address is a set-up key rather than the governance multisig:

- the set-up key grants the operational roles on the token and the rule while it still holds both admin roles;
- it then hands both admin roles to the governance multisig and timelock;
- finally it renounces both roles, after the handover has been verified (HK-GOV-004).

This spares the governance signers from routine set-up, and leaves the set-up key with no power once deployment ends. If governance is set as admin from the start, the same role grants are made through the timelock before go-live. The whitelist rule is passed to the token's constructor, and the indexer is live, before the first mint. That way no token ever exists while transfers are unrestricted or unmonitored.

The diagram shows the same order as a flow, with the P2 branch. The steps that must come before the first mint are the rule set on the token, the admin handover and the indexer.

```mermaid
flowchart TD
  A1["Deploy RuleWhitelist<br/>admin = set-up key<br/>checkSpender on, mint and burn allowed"] --> A2["Grant ADDRESS_LIST_ADD_ROLE<br/>and ADDRESS_LIST_REMOVE_ROLE"]
  A2 --> PQ{"Profile?"}
  PQ -->|"P1"| B1["Deploy CMTATStandardStandalone<br/>ruleEngine = RuleWhitelist<br/>forwarder = address(0)"]
  PQ -->|"P2"| C1["Deploy RuleEngine"]
  C1 --> C2["Deploy the token<br/>ruleEngine = RuleEngine"]
  C2 --> C3["Bind the token to the engine<br/>(COMPLIANCE_MANAGER_ROLE)"]
  C3 --> C4["Deploy the cap rule with the token address<br/>RuleIssuanceCap: bind the engine to it"]
  C4 --> C5["Add RuleWhitelist and the cap rule<br/>(RULES_MANAGEMENT_ROLE)"]
  B1 --> D1["Grant the token's operational roles (§8.8)"]
  C5 --> D1
  D1 --> D2["Grant DEFAULT_ADMIN_ROLE on every contract<br/>to the governance multisig and timelock"]
  D2 --> D3["Verify the handover"]
  D3 --> D4["Set-up key renounces its admin roles"]
  D4 --> E1["Eligibility service lists the first holders<br/>Documents registered<br/>Indexer and monitoring live"]
  E1 --> E2["P2: check canTransfer"]
  E2 --> F1["First mint"]
```

**Operations (runbooks)**

| Runbook | Trigger | Key steps |
|---|---|---|
| RB-01 Deployment | New product / class | Checklist above |
| RB-02 Role rotation | Staff change, key rotation, suspected compromise | Grant new → verify → revoke old → reconcile |
| RB-03 Pause / suspension | Incident, dealing suspension, reconciliation break | Emergency pause → notify SFC and investors as required ([26EC23](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC23) ¶22) → resolve → governance unpause |
| RB-04 Freeze / partial freeze / forced transfer | AML alert, court order, pledge, enforcement | Legal basis (HK-ENF-003) → approval → on-chain action with an opaque reference in `data` → record (HK-ENF-005) |
| RB-05 Recovery | Lost or compromised key | Freeze → re-KYC → approval → forced transfer or burn-and-re-issue → record |
| RB-06 Migration | Chain issue, version change | Consultation (HK-UPG-005) → pause → record date → redeploy → re-issue → deactivate old |
| RB-07 Deactivation | Maturity, termination | Burn outstanding → record the redemption on-chain (`setInformation` or a document update; `setCreditEvents` in the Debt variant) → pause → `deactivateContract` (admin; requires pause) → archive |
| RB-08 Chain fork / outage | Network event | Canonical-chain decision → suspend register updates from chain events → reconcile |
| RB-09 Key compromise | Alert | Pause (stops transfers, not mint or burn: D-PRD-04) → freeze or de-list affected addresses → revoke the compromised role through governance → rotate → burn over-issued units and assess forced actions → reconcile → disclose |
| RB-10 Rule failure | The rule reverts or wrongly rejects transfers | Pause → diagnose → deploy and test a replacement rule → governance `setRuleEngine` through the timelock → check the `RuleEngine` event and `canTransfer` → unpause |
| RB-11 Offboarding | Investor exit, failed periodic KYC | Redeem → burn while the holder is still listed (§8.8) → `removeAddress` → record |

### Main Hong Kong references for §13

Hong Kong sources behind the deployment gates and runbooks.

- [SFC circular 26EC22 (revised 20 Apr 2026), tokenisation of SFC-authorised investment products](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22): ¶19 competent staff, ¶20–21 prior consultation and material changes.
- [SFC circular 26EC23 (20 Apr 2026), secondary trading of tokenised SFC-authorised products](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC23): ¶22 suspension notification, ¶26 material changes.
- [23EC52 Appendix (Parts A and B)](https://apps.sfc.hk/edistributionWeb/api/circular/openAppendix?lang=EN&refNo=23EC52&appendix=0): Part A (d) business continuity and chain migration.
- [HKMA custody guidance Annex (27 May 2026)](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20260527-7-EN/20260527-7-EN.pdf): ¶10 whitelist change control, ¶11(a) key generation.

---

## 14. Decisions and open questions

Decisions that legal, compliance, product, custody and engineering owners must take before or during implementation. Each has a default proposal so work can proceed, and a flag showing whether it blocks implementation.

| ID | Owner | Question | Default proposal | Blocking? |
|---|---|---|---|---|
| D-LEG-01 | Legal | What is the legal classification of each product (security, CIS, VA, non-SFO product)? Which offer route applies? | Per product | Yes |
| D-LEG-02 | Legal | Is the on-chain ledger the register of title, or a secondary record? Which event extinguishes rights on redemption? | Off-chain register is the golden source | Yes |
| D-LEG-03 | Legal | What legal basis supports forced transfer and recovery (terms, court order, statute), and what due process applies? | Enabled only with an explicit terms clause | Yes, for HK-ENF-003 |
| D-LEG-04 | Legal | Is an on-chain address, or a hash, personal data under the PDPO in this design? | Treat as possibly personal data; use opaque references | No |
| D-LEG-05 | Legal | What notice period applies to upgrades and material changes, toward the SFC and investors? | Sets the timelock delay | If upgradeable |
| D-CMP-01 | Compliance | Which eligibility criteria map to whitelist classes? Are per-class contracts required? | One token and one whitelist per class | No |
| D-CMP-02 | Compliance | Is P2P transfer between investors permitted for each class? | Not permitted unless terms allow | Yes, for P2 |
| D-CMP-03 | Compliance | What is the reconciliation frequency, and the tolerance for breaks? | Daily + cut-off; zero tolerance | No |
| D-PRD-01 | Product | Which asset profile (§3.2) and scenario (§3.1) applies? | — | Yes |
| D-PRD-02 | Product | Decimals and minimum unit? | Per terms | Yes |
| D-PRD-03 | Product | Are snapshots or distributions needed on-chain? | No (off-chain) | No |
| D-PRD-04 | Product / Eng | Must pause also stop issuer mint and burn? CMTAT does not. | Accept the CMTAT behaviour; document it | No |
| D-CUS-01 | Custody | Holding model: direct, custodian, nominee or omnibus? | Distributor nominee (precedent D-06) | Yes |
| D-CUS-02 | Custody | Who holds the admin, emergency and operational keys, and with what thresholds? | §8.8 | Yes |
| D-ENG-01 | Engineering | Immutable or upgradeable? | Immutable (HK-UPG-002) | Yes |
| D-ENG-02 | Engineering | A single `RuleWhitelist` set directly (P1), or a RuleEngine with several rules (P2)? | P1 unless P2P blocking (HK-TRF-005), a supply cap or other rules are needed | Yes |
| D-ENG-03 | Engineering | Which network: public-permissionless, public-permissioned or private? | Public EVM + permissioned token (precedent D-06), subject to HK-PRV-004 | Yes |
| D-ENG-04 | Engineering | Fork CMTAT to remove "admin has all roles", using the v3.3.0 `_authorize*` hooks? | No fork; mitigate with governance (a fork increases audit scope) | No |
| D-ENG-05 | Engineering | Implement a supply cap? | Yes for fixed-size profiles, with `RuleMaxTotalSupply` or `RuleIssuanceCap` behind a RuleEngine (P2), after audit | Per profile |
| D-ENG-06 | Engineering | Is DvP in scope, and against which cash token? | Out of scope for P1 | No |
| D-ENG-07 | Engineering | v3.3.0 (unaudited, more fixes) or v3.0.0 (audited)? | v3.3.0 + new audit; fallback v3.0.0 | Yes |
| D-ENG-08 | Engineering | Does `batchTransfer` apply the full validation, including the rule? Does `forwarder = address(0)` fully disable [ERC-2771](https://eips.ethereum.org/EIPS/eip-2771) on the token and on the rule? | Settled from the code: yes to both (§8.6 row 7; HK-INT-003). The audit confirms it | No |

### Main Hong Kong references for §14

Hong Kong sources that raise the open questions.

- [SFC circular 26EC22 (revised 20 Apr 2026), tokenisation of SFC-authorised investment products](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22): ¶10–11 register, ¶16 legal opinion, ¶21 material changes.
- [SFC circular 23EC52 (2 Nov 2023), tokenised securities-related activities](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52): ¶6 classification of digital securities, ¶20 disclosure of administrative controls.
- [SFC & HKMA joint circular 23EC67 (22 Dec 2023), virtual asset-related activities](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC67): classification as a virtual asset.
- [HKMA custody guidance Annex (27 May 2026)](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20260527-7-EN/20260527-7-EN.pdf): custody and key holding.

---

## 15. Research gaps and confidence

How much confidence each part of the research deserves, what it rests on, and what is still missing. Use it to decide which facts to re-verify before relying on them.

| Area | Confidence | Basis | Gaps |
|---|---|---|---|
| SFC circular status and paragraphs ([23EC52](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52), [26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22), [26EC23](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC23), [26EC31](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC31), [25EC57](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=25EC57), [26EC26](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC26)) | **High** | Each PDF read via the SFC e-Distribution API | The human-facing URLs render client-side; paragraph quotes should be re-checked against the published PDF before formal citation |
| HKMA guidance ([custody 2026](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20260527-6-EN/20260527-6-EN.pdf), [DLT 2024](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20240416-1-EN/20240416-1-EN.pdf), [tokenised products 2024](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20240220-10-EN/20240220-10-EN.pdf)) | High / Medium | PDFs from BRDR | Current status of 20240220-10 confirmed only indirectly |
| Statutes (SFO, AMLO, Cap. 656, PDPO) | **Low** | Cross-references in circulars only | Verbatim statutory text not retrieved |
| Government bond precedents | High | HKMA / info.gov.hk releases | e-HKD / e-CNY settlement mechanics (D-03); banks providing tokenised deposits (D-04) |
| HSBC Gold Token | Medium–High | HSBC release, product page | KFS / T&C fetch failed; some facts from search snippets |
| ChinaAMC / CMTAT-lineage finding | **High (on-chain), Medium (attribution)** | Sourcify exact match and RPC calls, re-verified for this document; prospectus describes Libeara on Ethereum | Issuer does not name the addresses or CMTAT; class-to-address mapping inferred from `name()` |
| Other tokenised MMFs (BlackRock, Bosera, Harvest, others) | Low–Medium | Mixed primary and secondary | No SFC tokenised-product register found; Harvest conflicting |
| CMTAT v3.0.0 / v3.3.0 code facts | **High** | Source read at pinned tags | OpenZeppelin read only for [ERC-2771](https://eips.ethereum.org/EIPS/eip-2771); IncomeVault checked only against its own mapping to spec #27–32 (P1 excludes it) |
| RuleEngine v3.0.0-rc7 and the P2 rules (`RuleMaxTotalSupply`, `RuleIssuanceCap`, `RuleConditionalTransferLight`) | High (code), Low (assurance) | `RuleEngineBase`, `RulesManagementModule`, `TokenBindingModule` and the three rules read at the pinned commits (§10.1) | Unaudited at the pinned commits (Halborn audit in December 2026, audited release planned for February 2027, report not yet published); not tested end to end for this document |
| CMTAT framework spec and equivalency template | High | June 2026 PDF and equivalency template v0.4.0 (PDF v0.3.0), read in `submodule/cmtat-analysis/EVM/CMTAT-equivalency-assessment` | Swiss share and debt tokenisation standards not reviewed; the template counts access control as mandatory while the specification lists it as optional |
| Rules v0.7.0 `RuleWhitelist` semantics | High (code), Low (assurance) | Rule sources (`RuleWhitelist`, `RuleWhitelistWrapper`) and `RULE_SEMANTICS.md` read in `submodule/cmtat-analysis/EVM/Rules` at commit `492f7a5a` | Not audited at `492f7a5a` (audited release planned for February 2027, after the Halborn audit of December 2026); the equivalency template describes the whitelist as "not checked" on mint and burn, whereas the code checks the recipient on mint and the holder on burn (only the minter/burner as spender is exempt) |
| Status of the ERCs and EIPs cited | **High** | Local clones of `ethereum/ERCs` (2026-11-15) and `ethereum/EIPs` (2026-11-16); GitHub API for unmerged proposals, 2026-12-08 (§8.5) | [ERC-7551](https://github.com/ethereum/ERCs/pull/1211) and [ERC-8343](https://github.com/ethereum/ERCs/pull/1900) are open pull requests and may still change |
| Confidential-token alternatives (CMTAT-Confidential, private-CMTAT-aztec, CMTAT-Canton, available locally) | Not assessed | — | Out of scope; relevant to HK-PRV-004 |
| Swiss law comparison (§1.6) | **Medium** | Consolidated Swiss acts read on Fedlex (CO, FinMIA, DEBA, PILA) and the CMTA equity and debt standards, 2026-12-08 | English Fedlex texts are unofficial translations; FinSA (prospectus) and CISA (funds) not read; whether CMTA accepts conditional transfers for shares with board-approval restrictions is not stated |

### Main Hong Kong references for §15

Where to re-check the Hong Kong facts graded in the table.

- [SFC circular 23EC52 (2 Nov 2023), tokenised securities-related activities](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52): and the other SFC circulars, through the same e-Distribution gateway.
- [HKMA, Sale and distribution of tokenised products (20 Feb 2024)](https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20240220-10-EN/20240220-10-EN.pdf): status confirmed only indirectly.
- [ChinaAMC Digital OFC prospectus (26 Oct 2026), Schedule 6](https://www.chinaamc.com.hk/jeecg-boot/sys/common/static/temp/E-Prospectus-ChinaAMCDigitalOFC-EN_1792964983455.pdf): basis of the ChinaAMC attribution.
- [LegCo LCQ1, policy on the development of digital assets (4 Nov 2026)](https://www.info.gov.hk/gia/general/202611/04/P2026110400341.htm): quotes obtained through a summariser.

---

## 16. Sources and bibliography

Every source cited in the document, grouped by type.

All sources were accessed on **2026-11-18** unless stated. For SFC circulars, the gateway URL is the canonical page and the `openFile` URL returns the PDF.

This analysis was prepared with the help of [Claude Code](https://www.anthropic.com/claude-code) by Anthropic, used to search and read the sources and the CMTAT code and to draft the text. The sources and code facts are cited so that each statement can be checked against them.

### Hong Kong regulatory

Circulars, guidance, policy statements and Legislative Council answers from the SFC, the HKMA and the HKSAR Government (used mainly in §4).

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
11. SFC, *Circular on SFC-authorised funds with exposure to private market assets*, 26EC55, 3 Sep 2026: https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC55
12. SFC, *Guidelines for Virtual Asset Trading Platform Operators* (index of SFC guidelines): https://www.sfc.hk/en/Rules-and-standards/Codes-and-guidelines/Guidelines
13. SFC, *Circular to licensed virtual asset trading platform operators on custody of virtual assets*, 25EC44, 15 Aug 2025: https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=25EC44
14. SFC, *ASPIRe roadmap*, 19 Feb 2025: https://www.sfc.hk/-/media/EN/files/ER/ASPIRe/ASPIRe-roadmap-for-Hong-Kongs-virtual-asset-market-Eng.pdf · Press release 25PR20: https://apps.sfc.hk/edistributionWeb/gateway/EN/news-and-announcements/news/doc?refNo=25PR20
15. SFC Annual Report 2025-26 (technology chapter): https://www.sfc.hk/-/media/EN/files/COM/Annual-Report/2025-26/10_Leading-financial-market-transformation-through-technology-and-ESG_ENG.pdf
16. SFC Annual Report 2023-24 highlights (brief reference): https://www.sfc.hk/-/media/EN/files/COM/Annual-Report/2023-24/06_Highlights.pdf
17. SFC press release 24PR140 (Ensemble Sandbox), 28 Aug 2024: https://apps.sfc.hk/edistributionWeb/gateway/EN/news-and-announcements/news/doc?refNo=24PR140
18. HKMA, *Sale and distribution of tokenised products*, 20 Feb 2024: https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20240220-10-EN/20240220-10-EN.pdf
19. HKMA, *Updated Guidance on Provision of Custodial Services for Digital Assets*, 27 May 2026: https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20260527-6-EN/20260527-6-EN.pdf · Annex: https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20260527-7-EN/20260527-7-EN.pdf
20. HKMA, *Risk management considerations related to the use of DLT*, 16 Apr 2024 (BRDR 20240416-1-EN / -2-EN): https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20240416-1-EN/20240416-1-EN.pdf · Annex: https://brdr.hkma.gov.hk/eng/doc-ldg/docId/getPdf/20240416-2-EN/20240416-2-EN.pdf
21. HKSAR Government, *Second Policy Statement on Development of Digital Assets* (LEAP), 26 Jun 2025: https://www.info.gov.hk/gia/general/202506/26/P2025062600269.htm
22. LegCo LCQ10, 30 Jul 2025: https://www.info.gov.hk/gia/general/202507/30/P2025073000312.htm
23. LegCo LCQ1, 4 Nov 2026: https://www.info.gov.hk/gia/general/202611/04/P2026110400341.htm
24. HKMA, *Project Ensemble* (7 Mar 2024): https://www.hkma.gov.hk/eng/news-and-media/press-releases/2024/03/20240307-5/ · Sandbox (28 Aug 2024): https://www.hkma.gov.hk/eng/news-and-media/press-releases/2024/08/20240828-3/ · EnsembleTX (13 Nov 2025): https://www.hkma.gov.hk/eng/news-and-media/press-releases/2025/11/20251113-3/ · 24/7 CeBM (2 Nov 2026): https://www.hkma.gov.hk/eng/news-and-media/press-releases/2026/11/20261102-5/
25. HKMA Quarterly Bulletin, Mar 2025, *The Hong Kong Bond Market in 2024* (Box 2): https://www.hkma.gov.hk/media/eng/publication-and-research/quarterly-bulletin/qb202503/fa1.pdf
26. HKMA EvergreenHub (Digital Bond Knowledge Repository): https://www.hkma.gov.hk/eng/key-functions/international-financial-centre/bond-market-development/digital-bond-knowledge-repository/

### Hong Kong precedents

Press releases, product pages, prospectuses and on-chain verification for the products in §5.

27. HKMA, tokenised green bond, 16 Feb 2023: https://www.hkma.gov.hk/eng/news-and-media/press-releases/2023/02/20230216-3/
28. HKMA, multi-currency digital green bonds, 7 Feb 2024: https://www.hkma.gov.hk/eng/news-and-media/press-releases/2024/02/20240207-6
29. HKMA, digital green bonds, 11 Nov 2025: https://www.hkma.gov.hk/eng/news-and-media/press-releases/2025/11/20251111-6/
30. HKMA, digital green bonds, 29 Sep 2026: https://www.hkma.gov.hk/eng/news-and-media/press-releases/2026/09/20260929-6/
31. HSBC, *Introducing HSBC Gold Token*, 27 Mar 2024: https://www.about.hsbc.com.hk/-/media/hong-kong/en/news-and-media/240412-introducing-hsbc-gold-token-en.pdf · Product page: https://www.hsbc.com.hk/investments/products/gold-token/
32. OSL, ChinaAMC HKD Digital MMF distribution, 28 Feb 2025: https://www.osl.com/hk-en/press-release/osl-distribute-apac-first-retail-tokenised-money-market-hong-kong
33. Standard Chartered, ChinaAMC tokenised MMF, 13 Feb 2025: https://av.sc.com/hk/content/docs/hk-stanchart-supports-chinaamc-to-launch-first-tokenised-money-market-fund-en.pdf
34. ChinaAMC Digital OFC prospectus (26 Oct 2026), Schedule 6: https://www.chinaamc.com.hk/jeecg-boot/sys/common/static/temp/E-Prospectus-ChinaAMCDigitalOFC-EN_1792964983455.pdf
35. HashKey / Bosera tokenised MMF ETF, 28 Mar 2025: https://group.hashkey.com/en/hashkey-group-and-bosera-launch-worlds-first-tokenised-money-market-etf/
36. BlackRock HKD Digital Liquidity Fund: https://www.blackrock.com/hk/en/investment-ideas/hkd-digital-liquidity-fund
37. UBS tokenised warrant, 7 Feb 2024: https://www.ubs.com/global/en/media/display-page-ndp/en-20240207-tokenized-warrant.html
38. Sourcify verification of [`0x37686928DDf77BE20fc4199f03f0638d90D9907E`](https://etherscan.io/address/0x37686928DDf77BE20fc4199f03f0638d90D9907E) (chain 1), `CMTAT_PROXY`, exact match: https://sourcify.dev/server/v2/contract/1/0x37686928ddf77be20fc4199f03f0638d90d9907e

### Standards and code

Technical standards, the CMTAT specification, the code repositories and the audit report used in §8.

39. [EIP-20](https://eips.ethereum.org/EIPS/eip-20) Token Standard (Final): https://eips.ethereum.org/EIPS/eip-20 · The other ERCs and EIPs cited, with their status and links: table in §8.5.
40. RFC 2119: https://www.rfc-editor.org/rfc/rfc2119.html · RFC 8174: https://www.rfc-editor.org/rfc/rfc8174.html
41. CMTA, *CMTAT Framework: Blockchain agnostic functional specifications*, June 2026: https://cmta.ch/content/8cad806da33b5cd9a43849f6d0bafe5f/cmtat-framework-functional-specifications-june-2026.pdf · Sep 2025 edition: https://cmta.ch/content/cc34d91eddc448b66ab4c1cfe93b1138/cmtat-framework-functional-specifications-september-2025.pdf · Standard page: https://cmta.ch/standards/cmta-token-cmtat
42. CMTAT repository: https://github.com/CMTA/CMTAT · Releases: https://github.com/CMTA/CMTAT/releases · v3.0.0: https://github.com/CMTA/CMTAT/tree/v3.0.0 · v3.3.0: https://github.com/CMTA/CMTAT/tree/v3.3.0 · CHANGELOG at v3.3.0: https://github.com/CMTA/CMTAT/blob/v3.3.0/CHANGELOG.md · Documentation: https://github.com/CMTA/CMTAT/blob/v3.3.0/doc/README.md
43. Halborn, *CMTAT Smart Contract Security Assessment* (v3.0.0): `doc/audits/Halborn-CMTATv3.0.0-2025/Taurus_CMTAT_Smart_Contract_Security_Assessment_Report_Halborn.pdf` at tag v3.0.0: https://github.com/CMTA/CMTAT/blob/v3.0.0/doc/audits/Halborn-CMTATv3.0.0-2025/Taurus_CMTAT_Smart_Contract_Security_Assessment_Report_Halborn.pdf
44. CMTA RuleEngine (v3.0.0-rc7), Rules (v0.7.0), DocumentEngine (v0.4.0), SnapshotEngine (v0.5.0), DebtEngine (v0.3.0), IncomeVault (v2.0.0-rc0), CMTAT-Factory (v0.5.0): https://github.com/CMTA (checkouts under `submodule/cmtat-analysis/EVM/` in this repository)
45. CMTA, *CMTAT Equivalency Assessment Criteria*, template v0.4.0 (`README.md`) and specification PDF v0.3.0: https://github.com/CMTA/CMTAT-equivalency-assessment (in this repository at `submodule/cmtat-analysis/EVM/CMTAT-equivalency-assessment`, commit `bac6380`). The June 2026 functional specification PDF is also stored there under `doc/`.
46. CMTA Rules v0.7.0, `README.md` and `doc/technical/guides/RULE_SEMANTICS.md`; `RuleWhitelist` sources under `src/rules/validation/`: https://github.com/CMTA/Rules/tree/v0.7.0
47. CMTA `cmtat-analysis` repository, used for every code fact in this document: https://github.com/CMTA/cmtat-analysis at commit `77cb73c`, path `submodule/cmtat-analysis`.

### Swiss law (comparison in §1.6)

Swiss statutes and CMTA standards used only for the comparison in §1.6, accessed on 2026-12-08. The English Fedlex texts are unofficial translations; the German text is authoritative.

48. Swiss Code of Obligations (SR 220), Art. 686, 973d–973i, status 2026-10-01: https://www.fedlex.admin.ch/eli/cc/27/317_321_377/en
49. Financial Market Infrastructure Act (FinMIA, SR 958.1), Art. 73a–73f, status 2024-02-01: https://www.fedlex.admin.ch/eli/cc/2015/853/en
50. Debt Enforcement and Bankruptcy Act (DEBA, SR 281.1), Art. 242a, status 2026-01-01: https://www.fedlex.admin.ch/eli/cc/11/529_488_529/en
51. Private International Law Act (PILA, SR 291), Art. 145a, status 2026-01-01: https://www.fedlex.admin.ch/eli/cc/1988/1776_1776_1776/en
52. FINMA, *FINMA licenses first DLT trading facility*, 18 Mar 2025: https://www.finma.ch/en/news/2025/03/20250318-mm-dlt-handelssystem/
53. CMTA, *Standard for the tokenization of shares of Swiss corporations using the distributed ledger technology*, version of 12 Sep 2024: https://cmta.ch/content/bad08d0c80bfa0cf1d5c84cae7fa8d59/cmta-standard-for-the-tokenization-of-equity-securities-en.pdf
54. CMTA, *Standard for the tokenization of debt instruments using distributed ledger technology*, May 2025: https://cmta.ch/content/bc1df51db0a9b72e2b9428c0930ee2a3/cmta-standard-for-the-tokenization-of-debt-instruments-using-distributed-ledger-technology-may-2025.pdf

---

## 17. Summary of key architectural decisions

The decisions that shape the design, in one list, followed by the open questions that still block implementation.

1. **The base token is generic and small; behaviour varies by profile.** A permissioned token ([ERC-20](https://eips.ethereum.org/EIPS/eip-20) on EVM) with role-gated mint and burn, freeze and partial freeze, pause, deactivation, a whitelist and document references. Snapshots, debt data, rule engines, DvP and distributions are profile-specific modules, never defaults.
2. **CMTAT is a suitable foundation.** It maps directly onto the controls the SFC and HKMA name, and a CMTAT-lineage contract is already used by SFC-authorised tokenised funds on Ethereum. Every mandatory function of the chain-agnostic CMTAT standard serves a Hong Kong requirement (§8.3). On EVM, the recommended starting point is **CMTAT v3.3.0 Standard, standalone (immutable), with `RuleWhitelist` as its rule**, **subject to an independent audit** of both. v3.0.0 is the audited fallback for the token.
3. **The off-chain register is the golden source**, with mandatory reconciliation. Eligibility and all personal data stay off-chain; only yes/no whitelist entries and opaque references go on-chain.
4. **Immutability over upgradeability by default.** Change happens through consultation, migration and re-issue, consistent with [26EC22](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22) ¶21 and fn 3.
5. **CMTAT's "admin holds all roles" design is mitigated, not forked.** The admin key is a high-threshold multisig or quorum key (MPC or HSM) behind a timelock. Operational and emergency keys are separate.
6. **Excluded from the initial release:** cross-chain, meta-transactions, permit, [ERC-1363](https://eips.ethereum.org/EIPS/eip-1363), on-chain NAV, on-chain distributions, DvP, and holder self-burn.

**Main questions that block implementation** (§14 lists all of them, including the product profile, decimals and immutability: D-PRD-01/02, D-ENG-01): legal classification and register-of-title designation (D-LEG-01/02); legal basis for forced transfer and recovery (D-LEG-03); holding model and key custody (D-CUS-01/02); network choice (D-ENG-03); single whitelist rule vs RuleEngine (D-ENG-02); and v3.3.0-plus-audit vs v3.0.0 (D-ENG-07). The unused Standard functions (cross-chain, self-burn, CCIP admin, [ERC-2771](https://eips.ethereum.org/EIPS/eip-2771) forwarder) stay disabled by configuration.

### Main Hong Kong references for §17

The Hong Kong sources the key decisions rest on.

- [SFC circular 26EC22 (revised 20 Apr 2026), tokenisation of SFC-authorised investment products](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=26EC22): ¶13 permissioned token, ¶21 material changes, fn 3 burn and re-issue.
- [SFC circular 23EC52 (2 Nov 2023), tokenised securities-related activities](https://apps.sfc.hk/edistributionWeb/gateway/EN/circular/doc?refNo=23EC52): ¶31 whitelisting.
- [23EC52 Appendix (Parts A and B)](https://apps.sfc.hk/edistributionWeb/api/circular/openAppendix?lang=EN&refNo=23EC52&appendix=0): Part A (b)(i) audit, (c)(iii) reconciliation.
- [ChinaAMC Digital OFC prospectus (26 Oct 2026), Schedule 6](https://www.chinaamc.com.hk/jeecg-boot/sys/common/static/temp/E-Prospectus-ChinaAMCDigitalOFC-EN_1792964983455.pdf): the market precedent.
