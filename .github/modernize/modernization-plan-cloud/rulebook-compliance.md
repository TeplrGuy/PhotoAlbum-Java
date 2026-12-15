# Rulebook Compliance

## Assessment limitation

The requested `charter.md`, `targets.md`, and `policies.md` were not present in this checkout at their specified `.github/modernize/ccacontext/attachments/` paths. The requested `create-modernization-plan` skill is also unavailable in this runtime. The summaries below are carried forward from the pre-existing compliance artifact, but could not be checked against the source rulebook. Therefore no rule is claimed as COVERED; each is marked NOT COVERED / UNVERIFIABLE pending access to the actual policy files.

The plan and tasks use the repository's checked-in assessment evidence and include explicit approval gates, validation, rollback, and evidence limitations. Those safeguards do not establish compliance with unavailable rulebook text.

| Rulebook | Rule summary recorded in the prior artifact | Status | Reason |
|---|---|---|---|
| charter.md | Evidence-first, application-specific modernization decisions | NOT COVERED | Source rulebook unavailable; cannot verify required evidence or exact rule. |
| charter.md | Preserve behavior; treat recommendations as proposals | NOT COVERED | Source rulebook unavailable; plan includes behavior and approval gates but cannot verify exact rule. |
| charter.md | .NET application scope and strategy requirements | NOT COVERED | Source rulebook unavailable; prior artifact records this as .NET-specific and this repository is Java. |
| charter.md | Report evidence status, failures, unavailable checks, and tool scope | NOT COVERED | Source rulebook unavailable; cannot verify required reporting format or scope. |
| charter.md | Ordered plans, risks, rollback, acceptance criteria, and approval boundary | NOT COVERED | Source rulebook unavailable; plan contains these controls but exact requirements cannot be checked. |
| targets.md | NET-02: Evaluate .NET 10 LTS and verify TFM/hosting compatibility | NOT COVERED | Source rulebook unavailable; prior artifact records this as .NET-specific. |
| targets.md | NET-02: Assess .NET Framework replatforming constraints | NOT COVERED | Source rulebook unavailable; prior artifact records this as .NET-specific. |
| targets.md | NET-02: Preserve runtime and identify replatform compatibility changes | NOT COVERED | Source rulebook unavailable; prior artifact records this as .NET-specific. |
| targets.md | NET-02: Base .NET refactoring on compatibility or maintainability evidence | NOT COVERED | Source rulebook unavailable; prior artifact records this as .NET-specific. |
| policies.md | NET-01: Enumerate .NET solution and provide per-project TFM table | NOT COVERED | Source rulebook unavailable; prior artifact records this as .NET-specific. |
| policies.md | NET-01: Provide .NET runtime, SDK, API, dependency, and hosting evidence | NOT COVERED | Source rulebook unavailable; prior artifact records this as .NET-specific. |
| policies.md | NET-01: Report .NET findings by domain, severity, and scanner coverage | NOT COVERED | Source rulebook unavailable; prior artifact records this as .NET-specific. |
| policies.md | NET-03: Audit direct and transitive NuGet dependencies | NOT COVERED | Source rulebook unavailable; prior artifact records this as .NET-specific. |
| policies.md | NET-04: Validate behavior, build, tests, performance, health, and telemetry | NOT COVERED | Source rulebook unavailable; cannot verify scope or required evidence. |
| policies.md | NET-05: Scope and stop .NET plans at the approved phase | NOT COVERED | Source rulebook unavailable; prior artifact records this as .NET-specific. |

**COVERED: 0 · NOT COVERED / UNVERIFIABLE: 15**

To complete a definitive compliance review, restore the three source attachments and rerun the comparison against their actual text.
