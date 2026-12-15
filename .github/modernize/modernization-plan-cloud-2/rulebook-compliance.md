## Rulebook Compliance

The attachments expressly limit .NET targets and policies to .NET projects.
Repository inspection found one Java Maven application and no .NET project.
The .NET-specific rows below are therefore **NOT COVERED (not applicable)**,
not violations or evidence of .NET compliance. Coverage means that a task
addresses the rule, not that the task has been executed.

| Rulebook | Rule | Status | Task |
|---|---|---|---|
| charter.md | Evidence-first, application-specific decisions | ✅ COVERED | 001-security-dependency-audit |
| charter.md | Preserve behavior; recommendations do not authorize execution | ✅ COVERED | 001-security-dependency-audit |
| charter.md | Apply .NET rules to .NET projects; do not prescribe non-.NET runtime | ❌ NOT COVERED | Not applicable; no .NET project or runtime target |
| charter.md | Respect the owner's replatform, upgrade or refactor strategy | ❌ NOT COVERED | Strategy not selected |
| charter.md | Assess behavior, target compatibility and project dependencies | ✅ COVERED | 001-security-dependency-audit assesses dependencies and compatibility within its security scope |
| charter.md | Distinguish missing or unsupported checks from clean results | ✅ COVERED | 001-security-dependency-audit |
| charter.md | Identify every project and dependency before reporting coverage | ✅ COVERED | 001-security-dependency-audit resolves direct and transitive Maven dependencies for the single application |
| charter.md | Record tool, target, scope and validation evidence | ❌ NOT COVERED | Task records advisory evidence and coverage but does not require every tool, target and project-scope detail |
| charter.md | Ordered work, risks, rollback and measurable acceptance criteria | ❌ NOT COVERED | Task has build and test criteria; risks and rollback are in the plan rather than a task |
| charter.md | Plan review and approval before execution | ✅ COVERED | 001-security-dependency-audit |
| targets.md | NET-02: Evaluate .NET 10 and compatibility when upgrading | ❌ NOT COVERED | Not applicable; no .NET project or upgrade task |
| targets.md | NET-02: Compare .NET Framework replatform and migration paths | ❌ NOT COVERED | Not applicable; no .NET Framework project |
| targets.md | NET-02: Replatform without unapproved scope expansion | ❌ NOT COVERED | No replatform task |
| targets.md | NET-02: Refactor based on evidence, preserving contracts and data | ❌ NOT COVERED | No refactor task |
| targets.md | NET-02: Record proposed TFM and hosting as candidates | ❌ NOT COVERED | Not applicable; no .NET project |
| policies.md | NET-01: Enumerate solution and .NET compatibility evidence per project | ❌ NOT COVERED | Not applicable; no .NET project |
| policies.md | NET-01: Include .NET runtime, SDK, API, package, configuration, database and hosting evidence | ❌ NOT COVERED | Not applicable; no .NET target |
| policies.md | NET-01: Report domain/severity, scanner coverage and scan status without unsupported inferences | ❌ NOT COVERED | Task records advisory severity and coverage but is not a .NET assessment |
| policies.md | NET-03: Audit direct and transitive NuGet packages with format-compatible tooling | ❌ NOT COVERED | Not applicable; task audits Maven rather than NuGet |
| policies.md | NET-03: Preserve package/advisory evidence and keep findings open until fixed and re-audited | ✅ COVERED | 001-security-dependency-audit applies this principle to Maven |
| policies.md | NET-03: No suppression; owner-approved exceptions require rationale, scope and review date | ✅ COVERED | 001-security-dependency-audit |
| policies.md | NET-03: Do not claim unsupported .NET security scan coverage; use independent NuGet audit as appropriate | ❌ NOT COVERED | Not applicable; no .NET project |
| policies.md | NET-04: Meaningful pre/post behavior tests and exact commands/counts | ❌ NOT COVERED | Task requires post-change verification and counts, not a pre-change behavior baseline |
| policies.md | NET-04: Provider-specific claims require actual nonproduction database | ✅ COVERED | 001-security-dependency-audit |
| policies.md | NET-04: Build and test after each approved change | ❌ NOT COVERED | Task requires build and test but does not specify after each change |
| policies.md | NET-04: Performance testing needs authorized target, workloads and guardrails | ❌ NOT COVERED | No performance test task |
| policies.md | NET-04: Verify health, startup, errors and telemetry for reliability claims; no sensitive logs | ❌ NOT COVERED | No reliability validation task |
| policies.md | NET-05: Requested plan, explicit strategy, separate runtime/hosting/refactor work | ❌ NOT COVERED | Strategy not selected; no runtime, hosting or refactor task |
| policies.md | NET-05: Ordered tasks, dependencies, risks, rollback and success criteria; review references | ❌ NOT COVERED | Dependencies and criteria are in task; risks, rollback and review are in plan |
| policies.md | NET-05: Stop at requested phase; require execution approval | ✅ COVERED | 001-security-dependency-audit |
| policies.md | NET-05: No cloud changes, deployment, report publication or code push without authorization | ❌ NOT COVERED | Task prohibits cloud changes and deployment but does not address publication or code push |

**COVERED: 10/31  ·  VIOLATED: 0/31  ·  NOT COVERED: 21/31**
