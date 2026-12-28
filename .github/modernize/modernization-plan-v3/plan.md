# Modernization Plan: Photo Album Java Azure Readiness

**Project**: Photo Album Java

---

## Technical Framework

- **Language**: Java 8
- **Framework**: Spring Boot 2.7.18
- **Build Tool**: Maven
- **Database**: Oracle Database 21c XE
- **Key Dependencies**: Spring MVC, Thymeleaf, Spring Data JPA/Hibernate,
  Oracle JDBC, Spring Security, Commons IO

## Overview

This plan establishes a reviewable starting point for future modernization of
the Photo Album application. The repository currently contains a Spring Boot
application, an Oracle database configuration, and a Dockerfile. No Azure
target service, data-platform migration, runtime upgrade, infrastructure
provisioning, or deployment was specified, so this plan does not select or
authorize any of those changes.

The proposed preparation and verification work will:

- Record existing application behavior and its external-dependency test
  strategy before any later approved changes.
- Exercise the existing application workflows with the H2 test profile for
  database verification and mocks for other external dependencies; do not
  claim Azure-service compatibility.
- Scan and remediate dependency vulnerabilities, then verify the build and
  unit tests.

Any later migration or deployment plan should preserve the existing photo
upload, gallery, detail, navigation, and deletion behavior unless the owner
approves a change.

## Migration Impact Summary

| App | Original service | Azure target | Auth | Comments |
|-----|------------------|--------------|------|----------|
| PhotoAlbum | Spring Boot/Oracle | TBD | TBD | Scope TBD |

## Open Questions & Questionnaire

No clarification tool was available, so these decisions use best-effort scope
defaults and do not represent owner approval:

- [x] Q: Should the plan provision infrastructure? → A: No; provisioning was
  not requested.
- [x] Q: Should integration testing be included? → A: Yes, mock mode, using
  the questionnaire default because no test infrastructure was provided.
- [x] Q: Should the plan include security and CVE remediation? → A: Yes, the
  questionnaire default.
- [x] Q: Which Azure deployment target should be used? → A: No deployment task;
  deployment was not explicitly requested and no target was selected.
- [x] Q: Should containerization be included? → A: No separate task; the
  repository already has a Dockerfile and no container deployment was requested.

## Security Compliance

**Description**: Scan project dependencies for known vulnerabilities and
remediate findings before any future deployment.

**Requirements**:

- Audit the Java project's direct and transitive dependencies with a
  Java/Maven-compatible vulnerability scanner.
- Upgrade vulnerable dependencies to patched versions. If a fix requires a
  major-version change, document the dependency, current and target versions,
  and breaking-change risk.
- Verify the Maven build and unit tests after remediation, and report scan
  scope, findings, and remaining gaps.

**Environment Configuration**: Use the project's existing Maven build and
Java toolchain; do not include credentials or connection strings.

**App Scope**: `/home/runner/work/PhotoAlbum-Java/PhotoAlbum-Java`

**Skills**:

- Skill Name: `validate-cves-and-fix`
  - Skill Location: `builtin`

## Risks and Rollback

- The Azure hosting target, database destination, authentication model, and
  data-migration requirements remain undecided; do not infer them from the
  local Oracle Docker Compose setup.
- No Azure compatibility or deployment result is established by the proposed
  mock-mode tests.
- Revert any dependency-only remediation that fails the build or tests, then
  reassess the affected vulnerability and document the remaining risk.
- No infrastructure rollback is needed because this plan does not authorize
  resource provisioning or deployment.

## Acceptance Criteria

- The baseline records the current source scope and the H2/mock decision for
  each dependency used by its tests.
- Mock-mode integration verification exercises the existing photo workflows
  and reports exact test results; it makes no claim about a live Azure target.
- Dependency scan scope and findings are documented, and the project builds
  and its unit tests pass after any approved remediation.
- No runtime, database, hosting, or infrastructure change is made without
  separate owner approval.
