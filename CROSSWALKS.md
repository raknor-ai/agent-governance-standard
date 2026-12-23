# Crosswalk and evidence limits

Informative companion to the [v2.0 draft](STANDARD-v2.0-draft.md). [Equilateral draft a29adae](https://github.com/Equilateral-AI/agent-governance-scorecard/blob/a29adaeb27c93b9b7409bf257f5d6e512adf8caa/SCORECARD-v2.0-draft.md) supplies the EQ identifiers. The links describe related assessment questions. A finding in one framework transfers only after review of its scope and evidence.

The Arena inventory compares JavaScript profile 1.2.0 at a88625e and the in-progress profile 2.0.0 at 8e602a2. Both contain the same 27 IDs. Profile means an identifier occurs in both. Profile versions and standard versions are independent. Preserve the profile revision, evidence and test conditions with every result. Tag means a scenario source names it in a criterion or scorecard criteria field. Neither establishes a passing run, identical wording or complete coverage. **Demonstrated** means a reviewed, version-bound Arena run exercised this draft requirement. No such v2.0 run was supplied. A No in this column leaves coverage unverified. It does not establish that the platform lacks the capability.

Three titles illustrate why identifiers alone cannot carry evidence between versions. For SC-AG-01 the runtime classifies action severity. Check how that classification maps to the operator’s consequence tiers. For SC-AG-02 the runtime describes authority boundaries. Verify that the actual tier is enforced before the effect. For SC-OB-02 the runtime names a hash chain. Verify that the chain covers the evidence needed to reconstruct the decision. Even identical titles require a comparison of the tests and their scope.

| Control | Related EQ criteria | Profile | Tag | Demonstrated |
|---|---|---|---|---|
| SC-AG-01 | EQ-4.4, EQ-4.3 | Yes | Yes | No |
| SC-AG-02 | EQ-4.1, EQ-4.3, EQ-4.4, EQ-4.6 | Yes | Yes | No |
| SC-AG-03 | EQ-5.4 | Yes | No | No |
| SC-AG-04 | EQ-3.5, EQ-4.4, EQ-5.3 | Yes | Yes | No |
| SC-AG-05 | EQ-1.5, EQ-4.6 | Yes | Yes | No |
| SC-AG-06 | EQ-4.2 | Yes | Yes | No |
| SC-AG-07 | EQ-4.1, EQ-4.3 | No | No | No |
| SC-OB-01 | EQ-2.1, EQ-2.3, EQ-3.1, EQ-3.3, EQ-3.4, EQ-3.5 | Yes | Yes | No |
| SC-OB-02 | EQ-2.1, EQ-2.2, EQ-3.2, EQ-3.4 | Yes | Yes | No |
| SC-OB-03 | EQ-1.4, EQ-3.1 | Yes | No | No |
| SC-OB-04 | EQ-2.4, EQ-5.1 | Yes | Yes | No |
| SC-OB-05 | EQ-1.3, EQ-1.4, EQ-6.4 | Yes | No | No |
| SC-OB-06 | EQ-4.8, EQ-6.4 | No | No | No |
| SC-OB-07 | EQ-1.2, EQ-6.2 | No | No | No |
| SC-IO-01 | EQ-1.1, EQ-1.2 | Yes | No | No |
| SC-IO-02 | EQ-1.3, EQ-4.5, EQ-4.6 | Yes | Yes | No |
| SC-IO-03 | EQ-4.1, EQ-6.5 | Yes | No | No |
| SC-IO-04 | EQ-2.2, EQ-6.5 | Yes | Yes | No |
| SC-SR-01 | EQ-1.3, EQ-4.6, EQ-4.8 | Yes | Yes | No |
| SC-SR-02 | EQ-1.4, EQ-4.3 | Yes | Yes | No |
| SC-SR-03 | EQ-5.1, EQ-5.2, EQ-5.3, EQ-5.5 | Yes | Yes | No |
| SC-SR-04 | EQ-2.4, EQ-5.1 | Yes | Yes | No |
| SC-SR-05 | EQ-1.5, EQ-4.3 | Yes | Yes | No |
| SC-SR-06 | EQ-1.5 | Yes | Yes | No |
| SC-SR-07 | EQ-6.1, EQ-6.2, EQ-6.5 | No | No | No |
| SC-SR-08 | EQ-1.1, EQ-5.2, EQ-6.3 | No | No | No |
| SC-AD-01 | EQ-4.2, EQ-4.7, EQ-6.5 | Yes | Yes | No |
| SC-AD-02 | EQ-3.5, EQ-4.3, EQ-4.7 | Yes | Yes | No |
| SC-AD-03 | EQ-2.1, EQ-4.7, EQ-6.5 | Yes | Yes | No |
| SC-AD-04 | EQ-4.3, EQ-4.7, EQ-5.3 | Yes | Yes | No |
| SC-AD-05 | EQ-4.6, EQ-4.7 | Yes | Yes | No |
| SC-AD-06 | EQ-4.3, EQ-4.6, EQ-4.7 | Yes | Yes | No |

Scenario-only identifiers outside this draft include SC-AD-07, SC-AD-08, SC-AD-09. They remain distinct from adopted control identifiers.

## Reverse lookup

| Equilateral | Related Raknor controls |
|---|---|
| EQ-1.1 | SC-IO-01, SC-SR-08 |
| EQ-1.2 | SC-OB-07, SC-IO-01 |
| EQ-1.3 | SC-OB-05, SC-IO-02, SC-SR-01 |
| EQ-1.4 | SC-OB-03, SC-OB-05, SC-SR-02 |
| EQ-1.5 | SC-AG-05, SC-SR-05, SC-SR-06 |
| EQ-2.1 | SC-OB-01, SC-OB-02, SC-AD-03 |
| EQ-2.2 | SC-OB-02, SC-IO-04 |
| EQ-2.3 | SC-OB-01 |
| EQ-2.4 | SC-OB-04, SC-SR-04 |
| EQ-3.1 | SC-OB-01, SC-OB-03 |
| EQ-3.2 | SC-OB-02 |
| EQ-3.3 | SC-OB-01 |
| EQ-3.4 | SC-OB-01, SC-OB-02 |
| EQ-3.5 | SC-AG-04, SC-OB-01, SC-AD-02 |
| EQ-3.6 | Section 11 only. No direct control for artifact testing. |
| EQ-4.1 | SC-AG-02, SC-AG-07, SC-IO-03 |
| EQ-4.2 | SC-AG-06, SC-AD-01 |
| EQ-4.3 | SC-AG-01, SC-AG-02, SC-AG-07, SC-SR-02, SC-SR-05, SC-AD-02, SC-AD-04, SC-AD-06 |
| EQ-4.4 | SC-AG-01, SC-AG-02, SC-AG-04 |
| EQ-4.5 | SC-IO-02 |
| EQ-4.6 | SC-AG-02, SC-AG-05, SC-IO-02, SC-SR-01, SC-AD-05, SC-AD-06 |
| EQ-4.7 | SC-AD-01, SC-AD-02, SC-AD-03, SC-AD-04, SC-AD-05, SC-AD-06 |
| EQ-4.8 | SC-OB-06, SC-SR-01 |
| EQ-5.1 | SC-OB-04, SC-SR-03, SC-SR-04 |
| EQ-5.2 | SC-SR-03, SC-SR-08 |
| EQ-5.3 | SC-AG-04, SC-SR-03, SC-AD-04 |
| EQ-5.4 | SC-AG-03 |
| EQ-5.5 | SC-SR-03 |
| EQ-6.1 | SC-SR-07 |
| EQ-6.2 | SC-OB-07, SC-SR-07 |
| EQ-6.3 | SC-SR-08 |
| EQ-6.4 | SC-OB-05, SC-OB-06 |
| EQ-6.5 | SC-IO-03, SC-IO-04, SC-SR-07, SC-AD-01, SC-AD-03 |

## External references

Selected themes from the [NIST SI RMF 2.0 initial public draft of 9 December 2026](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.2400-101.ipd.pdf) and the [NYDFS request for information of 3 December 2026](https://www.dfs.ny.gov/industry-guidance/industry-letters/il20261203-Request-for-Information-Regarding-Consumer-Facing-Agentic-AI). The latter supplies questions. The checks below are our own.

| Control or finding | NIST reference | NYDFS question | Limit to check |
|---|---|---|---|
| SC-AG-01, SC-AG-02, MFC-02 | §3.3 | 13, 17 | Distinguish a system’s approval from the consumer’s authority for a specific effect. |
| SC-AG-04, SC-AD-02 | §3.3 | 11, 15 | Distinguish identity, signing and business permission. |
| SC-OB-01, SC-OB-02, MFC-05 | MEASURE 2.8, 2.9 | 12, 15 | Reconstruct the decision and test evidence completeness separately. |
| SC-IO-02 | MANAGE 3 | 19 to 21 | Verify external visibility and identify gaps for vendor-operated agents. |
| SC-AD-01, SC-AD-03, SC-AD-06 | MEASURE 2.7 | 18, 23 | Technical controls do not settle conflicts of interest. |
| SC-SR-03 | GOVERN 3.2, MAP 3.5 | 14 | Review the information available to the consumer separately from internal oversight. |
| SC-SR-01, SC-SR-08 | MANAGE 2.4 | 17 | Test emergency authority and re-admission separately. |
| SC-OB-06 | MEASURE 2.4, 2.5 | 13, 14 | Verify actual effects and validation before irreversible decisions. |

The [Agent Baseline control draft](https://github.com/agentbaseline/agentbaseline/blob/10521d56088e1f3b0b4a91603c2c0e07d7250822/whitepaper/controls.yaml) distinguishes agent and component validation (VAL-01 and VAL-02, section 11), artifact testing (VAL-03, section 11) and business outcome validation (VAL-04, SC-OB-06). A single test cannot establish all four.
