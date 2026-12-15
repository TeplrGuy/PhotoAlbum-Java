# Modernization Plan: Photo Album cloud readiness

**Project**: Photo Album  
**Plan**: modernization-plan-cloud-2  
**Status**: Proposal; execution requires separate owner approval.

## Technical Framework

- **Language and build**: Java 8, Maven (`pom.xml`).
- **Framework**: Spring Boot 2.7.18, Spring MVC, Spring Data JPA and Security.
- **Database**: Oracle via JDBC and Hibernate; H2 is used only in tests.
- **Packaging**: Executable JAR and existing Java 8 Dockerfile.
- **Scope**: One Maven application, its dependencies, configuration and tests.

## Overview

Use the assessment to inform a future Azure modernization without presuming
the owner's runtime, database, hosting, or migration strategy. The only
execution task currently scoped is dependency security assessment and
remediation; no upgrade, application migration, infrastructure provisioning,
containerization, or deployment has been requested or authorized. Review this
plan and task references before any execution.

## Assessment and Evidence

Source: `.github/modernize/assessment/reports/report-20261215101422/report.md`,
its `facts/` documents and `assessment-config.yaml`. The report lists 133
issues, 67 mandatory blockers and 18 potential issues; these are assessment
counts, not independently verified current vulnerabilities. The assessment
considered Java 25 and Azure App Service, Container Apps and AKS as candidates,
not approved targets. It contains Java upgrade and security findings; verify
each finding and tool coverage before treating it as applicable.

| Finding | Current evidence and planning consequence |
|---|---|
| Spring Boot and Java support findings | `pom.xml` declares Boot 2.7.18 and Java 8; support and target compatibility must be rechecked. An upgrade is not in scope without approval. |
| Dependency CVEs, including CVE-2022-1471 | The report identifies advisories; `pom.xml` declares Spring starters and Commons IO, while the dependency map lists transitive packages. Re-resolve and audit affected versions and applicability before remediation. |
| CWE-434 upload finding | `PhotoServiceImpl` checks declared content type and processes images; assess exploitability rather than assume the report proves a vulnerability. Remediation beyond dependency CVEs needs owner-approved scope. |
| Oracle and data safety | Default configuration uses Oracle and `ddl-auto=create`; plan data preservation and a safe schema strategy before any hosting or database change. Photo bytes are stored in the database, not assumed to be local upload files. |
| Validation gap | `src/test` contains a context-load test using H2, not evidence of Oracle query, transaction or end-to-end behavior. Actual provider validation remains unperformed. |

No new vulnerability scan, build, application test, or Azure validation is
claimed by this planning exercise. Assessment results are historical; missing
or unsupported coverage is not a clean result.

The supplied task schema rejects its own required security-task fields because
both `allOf` branches disallow the other branch's properties. The task follows
the intended field structure, but strict schema validation remains blocked
until that schema is corrected.

## Migration Impact Summary

| Application | Original service | Azure service | Authentication | Comments |
|---|---|---|---|---|
| Photo Album | Java application | Undecided | Undecided | Owner decision |
| Photo Album | Oracle database | Undecided | Undecided | Preserve data |

## Ordered Work and Acceptance

1. Owner reviews the findings and chooses whether to authorize the security
   task, along with any future runtime, database or hosting work.
2. If approved, execute the security task in `.metadata/tasks.json`: audit
   direct and transitive dependencies, validate each advisory, and remediate
   applicable findings within approved scope. A major-version change requires
   separate approval and a documented compatibility assessment.
3. Before accepting changes, rerun the same audit and record package/advisory
   evidence and remaining debt; run `mvn clean verify` and record results and
   test counts. Exercise affected behavior in an authorized nonproduction
   environment. Oracle-specific claims require an isolated Oracle instance;
   otherwise record that validation as incomplete.

**Success criteria**: Applicable advisories have patched versions or an
owner-approved exception with rationale and review date; the repeated audit,
build and existing tests pass; affected behavior is verified and any untested
provider or end-to-end paths are explicitly recorded. No production data or
Azure resources are changed by this plan.

## Risks and Rollback

- Managed Spring dependencies may require coordinated upgrades and introduce
  breaking changes. Record the dependency tree and verify compatibility first.
- The default schema creation setting can destroy data. Do not start the
  application against an existing database until an approved safe configuration
  and tested backup/restore strategy are in place.
- Restore the prior source and dependency versions if approved changes fail;
  for any later data change, restore a verified backup under an approved
  recovery procedure. Do not assume code rollback restores database state.

## Open Decisions

- Owner to choose the modernization strategy, Azure hosting target and runtime.
- Owner to decide whether Oracle is retained and how data will be protected.
- Owner to authorize any execution and provide a nonproduction test target.

## Security Compliance

The security task follows the `validate-cves-and-fix` built-in guidance:
review direct and transitive Maven advisories, select minimum compatible patched
versions, document major-upgrade risks, and verify build and tests. The
rulebook's .NET-specific targets and NuGet requirements do not prescribe Java
versions or tools.
