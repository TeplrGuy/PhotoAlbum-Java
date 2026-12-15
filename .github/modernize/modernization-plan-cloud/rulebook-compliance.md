## Rulebook Compliance

The supplied charter, targets, and policies explicitly apply to .NET projects.
This project is Java, so .NET-specific requirements are reported as NOT
COVERED, not as clean or violated. No .NET target framework, hosting, or NuGet
recommendation has been applied to this Java plan.

| Rulebook | Rule | Status | Task |
|----------|------|--------|------|
| charter.md | Evidence-first, application-specific modernization decisions | ❌ NOT COVERED | - — rulebook scope is .NET |
| charter.md | Preserve behavior; treat recommendations as proposals | ❌ NOT COVERED | - — rulebook scope is .NET |
| charter.md | Scope and strategy requirements for .NET applications | ❌ NOT COVERED | - — Java application |
| charter.md | Report evidence status, failures, unavailable checks, and tool scope | ❌ NOT COVERED | - — .NET assessment scope |
| charter.md | Ordered plans with risks, rollback, acceptance criteria, and no execution without approval | ❌ NOT COVERED | - — rulebook scope is .NET |
| targets.md | NET-02: Evaluate .NET 10 LTS and verify TFM/hosting compatibility | ❌ NOT COVERED | - — Java application |
| targets.md | NET-02: Assess .NET Framework replatforming constraints | ❌ NOT COVERED | - — Java application |
| targets.md | NET-02: Preserve runtime and identify replatform compatibility changes | ❌ NOT COVERED | - — .NET-only target rule |
| targets.md | NET-02: Base .NET refactoring on compatibility or maintainability evidence | ❌ NOT COVERED | - — .NET-only target rule |
| policies.md | NET-01: Enumerate the .NET solution and provide a per-project TFM table | ❌ NOT COVERED | - — Java application |
| policies.md | NET-01: Provide .NET runtime, SDK, API, dependency, and hosting evidence | ❌ NOT COVERED | - — Java application |
| policies.md | NET-01: Report .NET findings by domain, severity, and scanner coverage | ❌ NOT COVERED | - — .NET assessment scope |
| policies.md | NET-03: Audit direct and transitive NuGet dependencies | ❌ NOT COVERED | - — Java/Maven dependencies |
| policies.md | NET-04: Validate behavior, build, tests, performance, health, and telemetry | ❌ NOT COVERED | - — .NET operational policy |
| policies.md | NET-05: Scope and stop .NET plans at the approved phase | ❌ NOT COVERED | - — rulebook scope is .NET |

**COVERED: 0/15  ·  VIOLATED: 0/15  ·  NOT COVERED: 15/15**
