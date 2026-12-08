# Changelog

All notable changes to the Hong Kong asset tokenisation specification (`README.md`) are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), adapted to a specification document: there is no code, so entries describe changes to requirements, recommendations, sources and analysis.

## Versioning

The specification uses a `MAJOR.MINOR` version, shown in the status line at the top of `README.md`.

- **Before 1.0 (draft).** Any part of the document may change, and every release bumps MINOR (0.1, 0.2, …). A change that would be MAJOR after 1.0 is still a MINOR bump, but its entry starts with **Breaking:** so that a reader who built on the earlier version sees it.
- **1.0 (first stable version).** Released when every criterion below is met.
- **After 1.0.** MAJOR for a change that invalidates earlier conclusions. Examples: a different recommended profile or pinned CMTAT version, a requirement level changed in a way that breaks a design built on it (`SHOULD` to `MUST`, or a requirement withdrawn), a provenance downgraded from A. MINOR for everything else that changes content. Examples: new requirements, sections, sources, precedents, threats or tests; a corrected fact; a re-checked regulatory status; a new research date.

Typo fixes, link repairs and layout changes need no version bump; list them under the next release.

### Criteria for 1.0

- **Audited pinned code.** HK-P1 and HK-P2 rest on audited releases of CMTAT, Rules and RuleEngine. Today only CMTAT v3.0.0 is audited: CMTAT v3.3.0, Rules v0.7.0 and RuleEngine v3.0.0-rc7 are not. The audited release CMTA plans for February 2027 can meet this criterion once it is pinned and §8 Part B is re-checked against it.
- **Legal review.** Hong Kong counsel has reviewed the regulatory register (§4), every requirement with provenance A (§7) and every conclusion marked *subject to counsel*. A point counsel does not confirm is downgraded or kept as an open question.
- **Open questions settled.** Every requirement with provenance D (§7) and every open question in §14 is either answered or kept open on purpose, with a stated default and the consequence if the default is wrong.
- **Current regulatory status.** The research date is at most 30 days before the release, and every source in §4 and §16 has been re-checked on that date.
- **CMTA approval.** CMTA has reviewed the document and approved its publication as a stable version.
- **Release checklist.** Every item in the release checklist below is met.

## Change types

- **Summary**: one or two sentences on what the release means for a reader.
- **Added**: new sections, requirements, sources, precedents, diagrams or analysis.
- **Changed**: changes to existing content, recommendations or wording.
- **Corrected**: facts that were wrong, with the section and the right value.
- **Removed**: content taken out, with the reason.
- **Sources**: sources added, re-checked or replaced, and changes to the research date.
- **Pinned versions**: changes to the pinned versions of CMTAT, Rules, RuleEngine or the CMTA documents.

A requirement, register, precedent, threat, test, runbook or decision ID is never renumbered. When an entry concerns one, name the ID.

## Release checklist

- [ ] The status line at the top of `README.md` shows the new version, and the research date is current.
- [ ] The Summary, *Main documents used*, §2 and §17 agree with any changed recommendation or main source.
- [ ] Every new or moved section is in the table of contents, and every `§` cross-reference resolves.
- [ ] Every numbered section ends with its *Main Hong Kong references* block, and new sources are in §16.
- [ ] Every edited table has as many cells per row as its header.
- [ ] Every regulatory statement cites its source and paragraph, with a link.
- [ ] Pinned commits and versions match `submodule/cmtat-analysis`, and every code fact names its file, function and commit.
- [ ] Every Mermaid block renders on GitHub.
- [ ] `CLAUDE.md` and `AGENTS.md` are identical.
- [ ] Prose is not hard-wrapped.

## [Unreleased]

## [0.1] - 2026-12-08

### Summary

First draft of the specification for a token framework to tokenise assets in Hong Kong. It separates what the SFC, the HKMA and the HKSAR Government require from engineering interpretation, compares the requirements with the CMTAT standard and its EVM implementation, and recommends a first configuration: CMTAT v3.3.0 `CMTATStandardStandalone` with Rules v0.7.0 `RuleWhitelist` (profile HK-P1). Research date of the regulatory status: 2026-11-18. Not legal advice and not engineering advice.

### Added

- Scope, non-goals, assumptions and terminology (§1), with the provenance scale A to D that separates regulatory requirements from inferred controls, engineering practice and open questions.
- A comparison with tokenisation under Swiss law (§1.6), as context only.
  - In Switzerland the token can be the security, by statute (Code of Obligations Art. 973d–973i); in Hong Kong it mirrors a register kept off-chain (SFC circular 26EC22 ¶10–11).
  - The table covers the legal basis, the register of title, ledger requirements, issuer powers, transfer restrictions, insolvency, trading venues, applicable law and standards.
- Executive summary and the recommended profile HK-P1, with the alternatives HK-P2 (RuleEngine with several rules) and HK-P3 (debt and snapshot variants) (§2, §10).
- Asset and regulatory scenario profiles (§3) and a regulatory register of SFC, HKMA and Government sources with their status (§4).
- A register of Hong Kong precedents (§5).
  - The ChinaAMC tokenised money market funds run on a modified CMTAT v2.x fork, shown by the verified source code of the token addresses that third-party trackers (DefiLlama, Trading Strategy) give; the issuers do not publish the addresses.
  - The fork is cited as market practice, never as a design to copy.
- A requirements catalogue with RFC 2119 levels and provenance for every requirement (§6, §7).
- A comparison with the CMTAT standard, chain-agnostic (§8 Part A), and an analysis of the CMTAT EVM implementation at pinned commits (§8 Part B), including the role map (§8.8) and proposed CMTAT improvements, led by NAV data as an integrated variant or an external engine (§8.9).
- An architecture with the off-chain register as golden source, reconciliation and migration (§9), a threat model (§11), a test plan (§12), a deployment and operations checklist with runbooks (§13), decisions and open questions (§14), research gaps and confidence (§15), a bibliography (§16) and a summary of key decisions (§17).
- Four diagrams: the role map (§8.8), the profile choice (§9.5), the transfer checks in HK-P1 (§10.1) and the deployment order (§13).
- A table of the status of every ERC and EIP cited, with links (§8.5).
- An agent guide (`CLAUDE.md`, identical to `AGENTS.md`) with the editing rules of the project.

### Sources

- SFC circulars 23EC52 (with its appendix), 26EC22, 26EC23 and 25EC44, SFC press releases, and HKMA guidance on tokenised products, DLT and custody.
- The CMTAT functional specifications (June 2026), the CMTAT equivalency template v0.4.0, and the CMTA standards for the tokenisation of shares (September 2024) and of debt instruments (May 2025).
- The consolidated Swiss acts used in §1.6, read on Fedlex on 2026-12-08: Code of Obligations, FinMIA, DEBA and PILA.
- An acknowledgement in §16 of the AI assistance used to prepare the analysis.

### Pinned versions

- CMTAT v3.0.0 `69eecc97` (Halborn-audited) and v3.3.0 `08b4fd02`; Rules v0.7.0 `492f7a5a`; RuleEngine v3.0.0-rc7; `cmtat-analysis` `77cb73c`.
- A Halborn audit of the latest RuleEngine and Rules is under way in December 2026, and CMTA plans an audited release for February 2027; HK-P1 and HK-P2 should then move to it.
