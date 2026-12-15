# Modernization Plan: Java 25 Alignment and Dependency Security

**Project**: Photo Album

## Technical Framework

- **Language**: Java 25
- **Framework**: Spring Boot 4.0.10
- **Build Tool**: Maven
- **Database**: Oracle Database
- **Key Dependencies**: Spring Data JPA, Spring Security, Thymeleaf, Oracle JDBC

The current Java target is declared in
`/home/runner/work/PhotoAlbum-Java/PhotoAlbum-Java/pom.xml` and both Docker
stages in `/home/runner/work/PhotoAlbum-Java/PhotoAlbum-Java/Dockerfile`.
The README and saved AppCAT report still describe Java 8 and Spring Boot 2.7;
they conflict with the current build configuration and are not treated as
current assessment evidence.

## Overview

This plan brings the Photo Album project's runtime documentation and dependency
security evidence in line with its requested Java 25 target. The current Maven
and Docker configuration already targets Java 25, so the plan verifies and
preserves that target instead of introducing a duplicate runtime upgrade.
Spring Boot, database, application behavior, and Azure infrastructure remain
outside the requested scope. The plan is for review only; it does not authorize
execution or changes to application code or cloud resources.

## Migration Impact Summary

| App | Current | Target | Auth | Comments |
|---|---|---|---|---|
| Photo Album | Java 25 | Java 25 | N/A | Verify and retain the target |

## Scope and Evidence

- The current source of truth for the Java version is the Maven configuration
  and Docker build/runtime stages.
- The previous assessment and README contain outdated runtime/framework
  information. Reassess dependency findings against the current Maven graph
  before treating them as confirmed.
- Preserve existing application behavior and database configuration.
- No infrastructure provisioning, integration-test environment, container
  generation, or deployment is included.

## Risks, Rollback, and Acceptance

- **Risk**: Stale documentation or assessment results could cause the Java
  target or dependency state to be misreported.
- **Rollback**: If the Java 25 build or tests fail, stop and report the
  incompatibility for owner review; do not lower the requested Java target or
  broaden the framework upgrade scope.
- **Acceptance criteria**: Maven and Docker build/runtime configuration
  consistently target Java 25; user-facing runtime documentation is aligned
  with current project configuration; the project builds and its unit tests
  pass on Java 25; a current dependency security scan is completed and any
  findings are remediated and rechecked.

## Security Compliance

Scan the current project dependency graph for known CVEs and remediate
confirmed findings before considering the plan complete. Upgrade vulnerable
dependencies to patched versions; document any required major-version change
and its breaking-change risk. Verify the build and unit tests after remediation.
