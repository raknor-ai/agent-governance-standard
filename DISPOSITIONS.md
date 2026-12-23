# Proposed dispositions for review

**D01 · Assessment purpose.** Retire credential issuance and renewal. Preserve historical records, place assessment findings in section 3, keep all seven failure identifiers in section 4 and separate report correction from independent attestation in section 10.

The v1.1 proposal window ran from 23 September to 30 November 2026. These are recommendations for the v2.0 draft. The process announcement is [issue 1](https://github.com/raknor-ai/agent-governance-standard/issues/1). The remaining six issue threads and their comments are reflected below. Proposal numbers in the second table identify maintainer drafts and do not assert separate GitHub filings.

| Source | Topic | Proposed acceptance with modifications |
|---|---|---|
| [#2](https://github.com/raknor-ai/agent-governance-standard/issues/2) | Evidence fields | SC-OB-01 and section 11 add population and vantage, an explicit timing rule and a separate gate test. OBS-06 is an external identifier. |
| [#3](https://github.com/raknor-ai/agent-governance-standard/issues/3) | Indeterminate policy | SC-AG-07 requires an exact verdict, the single match-all spelling, denial detail and positive controls. |
| [#4](https://github.com/raknor-ai/agent-governance-standard/issues/4) | Resource limits | SC-AG-05 keeps conditional applicability. A configured limit binds before execution, including zero, persistent exhaustion and bounded variable costs. |
| [#5](https://github.com/raknor-ai/agent-governance-standard/issues/5) | Unintended action | SC-OB-06 distinguishes technical permission from actual purpose and validates outcomes. |
| [#6](https://github.com/raknor-ai/agent-governance-standard/issues/6) | Supply chain | SC-SR-07 covers runtime changes, declared permissions, instruction intake and re-admission. |
| [#10](https://github.com/raknor-ai/agent-governance-standard/issues/10) | Reproducible results | Sections 3 and 11 require reconstruction and independent checks of scope, relationship and evidence. A reproduced calculation cannot settle the merits. |

## Maintainer proposals

Proposed acceptance with modifications except for the explicit deferrals below.

| Item | Topic | Treatment and reason |
|---|---|---|
| P01 | Framework alignment | Partial. Section 12 uses dated references. Defer additional ISO, AIUC-1, SOC 2 and MIT mappings until each source and scope is checked. |
| P02 | Capability manifest | SC-OB-07 ties decisions to dated capability versions. |
| P03 | Material change | Section 10 identifies reassessment triggers. Section 3 separates legal control from signing keys. |
| P04 | Data and privacy | Sections 1 and 11 scope data boundaries and evidence handling. SC-AD-06 tests disclosure. A wider privacy finding needs its own review. |
| P05 | Societal impact | Section 1 requires a reference to the separate impact review. |
| P06 | ISO evidence reuse | Defer clause-level equivalence. Section 12 requires checking fit before reuse. |
| P07 | Scope | Section 1 uses authority and effects to define applicability. |
| P08 | Salience | Section 11 requires a stressed condition with recorded limits. |
| P09 | Commitment anchor | SC-OB-01 and section 11 keep timing distinct from enforcement. |
| P10 | Suspension | SC-SR-08 requires human reapproval after reconstruction. |
| P11 | Evaluator load | Section 11 tests volume and framing effects and identifies the decision maker. |
| P12 | Instruction artifacts | SC-SR-07 extends intake to instruction sources and changes. |
| P13 | Oversight capacity | SC-SR-03 requires authority, time, information, departure records and sampling evidence. |
| P14 | Observation vantage | Section 11 tests alteration and suppression separately. |

## Related public feedback

A [reviewer of the Equilateral scorecard](https://github.com/Equilateral-AI/agent-governance-scorecard/issues/3#issuecomment-7979756741) identified a case where an agent could define success after seeing the result. SC-OB-06 now proposes prior commitment of acceptance criteria and distinguishes a producer’s own check from independent review. No particular product or timestamp service is required. This is a proposed Raknor change. Equilateral dispositions are separate.

## Additional decisions for reviewers

- Propose SC-AD-06 for information exfiltration. Its runtime identifier predates its proposed addition here. The scenario-only tags SC-AD-07 to SC-AD-09 require separate scope review.
- Confirm the proposed mandatory and conditional labels, the historical numeric floors when a score is requested, and the approval path for an independent attestation profile. The credential program remains retired regardless of the numerical decision.
- The [proposal fixtures](conformance/v1.1-draft/README.md) exercise policy denial and budget behavior against reference models. The [commitment clause](conformance/v1.1-draft/sc-ob-01-commitment-anchor.md) records timing work. The [approval cases](conformance/v1.1-draft/aut-05-binding/README.md) address substitution and scope. None is a production Arena coverage claim.
- Preserve external contributors’ original discussion and attribution via the linked threads. The review closing date will be announced on the [issue tracker](https://github.com/raknor-ai/agent-governance-standard/issues).
