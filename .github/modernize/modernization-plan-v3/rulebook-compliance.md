## Rulebook Compliance

The supplied charter, targets, and policies are explicitly limited to .NET
and .NET Framework applications. This repository's application is Java
(Spring Boot), so those rules do not apply as binding modernization
requirements. They are listed as NOT COVERED rather than treated as passed;
no Java runtime, target framework, database, or Azure hosting recommendation
is inferred from them.

| Rulebook | Rule | Status | Task |
|----------|------|--------|------|
| charter.md | Assess application evidence and make application-specific decisions | ❌ NOT COVERED | - |
| charter.md | Preserve externally visible behavior unless approved | ❌ NOT COVERED | - |
| charter.md | Recommendations do not authorize source or Azure changes | ❌ NOT COVERED | - |
| charter.md | Apply charter only to .NET applications; do not prescribe non-.NET targets | ❌ NOT COVERED | - |
| charter.md | Respect the application's replatform, upgrade, or refactor strategy | ❌ NOT COVERED | - |
| charter.md | Treat unsupported or unassessed checks as gaps | ❌ NOT COVERED | - |
| charter.md | Identify projects and dependencies before reporting coverage | ❌ NOT COVERED | - |
| charter.md | Distinguish completed, failed, unavailable, and unrequested checks | ❌ NOT COVERED | - |
| charter.md | Do not treat missing evidence as a clean result | ❌ NOT COVERED | - |
| charter.md | Plans identify ordered work, risks, rollback, and measurable criteria | ❌ NOT COVERED | - |
| charter.md | Review and approve a plan before execution | ❌ NOT COVERED | - |
| targets.md | Evaluate .NET 10 LTS when runtime upgrade is in scope | ❌ NOT COVERED | - |
| targets.md | Verify SDK, OS/CPU, workloads, API/package, and host compatibility | ❌ NOT COVERED | - |
| targets.md | Assess .NET Framework Windows replatform and modern .NET feasibility | ❌ NOT COVERED | - |
| targets.md | Identify .NET Framework blockers rather than assuming retargeting suffices | ❌ NOT COVERED | - |
| targets.md | For replatforming, preserve supported runtime, architecture, and data platform | ❌ NOT COVERED | - |
| targets.md | Obtain approval before expanding replatform scope | ❌ NOT COVERED | - |
| targets.md | Base refactoring on compatibility or maintainability evidence | ❌ NOT COVERED | - |
| targets.md | Track refactoring separately from runtime and hosting work | ❌ NOT COVERED | - |
| targets.md | Record proposed TFM and hosting as candidates, not approval | ❌ NOT COVERED | - |
| policies.md | Enumerate the complete .NET solution/repository scope | ❌ NOT COVERED | - |
| policies.md | Provide .NET compatibility evidence for each solution project | ❌ NOT COVERED | - |
| policies.md | Include relevant runtime, SDK, API, dependency, config, database, and host evidence | ❌ NOT COVERED | - |
| policies.md | Report findings by domain/severity and identify scanner coverage | ❌ NOT COVERED | - |
| policies.md | Distinguish clean, findings, incomplete/failed, and unsupported checks | ❌ NOT COVERED | - |
| policies.md | Do not infer .NET compatibility from cloud-readiness or selected TFM | ❌ NOT COVERED | - |
| policies.md | Audit direct/transitive NuGet dependencies with package-format support | ❌ NOT COVERED | - |
| policies.md | Keep findings open until packages are updated and audit reruns cleanly | ❌ NOT COVERED | - |
| policies.md | Do not suppress advisories without owner-approved exception details | ❌ NOT COVERED | - |
| policies.md | Test behavior before and after planned code changes | ❌ NOT COVERED | - |
| policies.md | Use the actual database provider for provider-specific claims | ❌ NOT COVERED | - |
| policies.md | Build and run relevant tests after each approved code change | ❌ NOT COVERED | - |
| policies.md | Validate performance only on an authorized nonproduction target | ❌ NOT COVERED | - |
| policies.md | Validate operational behavior and never log sensitive data | ❌ NOT COVERED | - |
| policies.md | Scope a requested .NET plan and track upgrade/hosting/refactor separately | ❌ NOT COVERED | - |
| policies.md | Include ordered tasks, dependencies, risks, rollback, criteria, and review | ❌ NOT COVERED | - |
| policies.md | Stop at the requested phase and require approval for execution | ❌ NOT COVERED | - |
| policies.md | Do not change cloud resources, deploy, publish, or push without authorization | ❌ NOT COVERED | - |

**COVERED: 0/38  ·  VIOLATED: 0/38  ·  NOT COVERED: 38/38**
