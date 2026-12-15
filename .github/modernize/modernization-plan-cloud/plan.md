# Modernization Plan: Cloud Readiness and Java Upgrade

**Project**: photo-album

---

## Technical Framework

- **Language**: Java 8
- **Framework**: Spring Boot 2.7.18; Spring Framework 5.x (managed)
- **Build Tool**: Maven
- **Database**: Oracle Database (Oracle XE documented)
- **Key Dependencies**: Spring Web, Spring Data JPA, Spring Security,
  Thymeleaf, Commons IO

---

## Overview

The application uses Java 8 and Spring Boot 2.7.18, which the completed
AppCAT cloud-readiness assessment identifies as unsupported. The modernization
will align the application with supported Java and Spring versions while
preserving its photo-gallery behavior, Oracle data platform, and existing
deployment choices.

The proposed target is Java 25 with Spring Boot 4.x and Spring Framework 7.x,
the latest stable versions listed in the project's Java upgrade guidance. The
work will first establish the existing behavior baseline, then address
compatibility and verified security findings, and finally validate the
upgraded application. Azure hosting, infrastructure provisioning, and
deployment are not selected by this plan.

---

## Migration Impact Summary

| App | Current | Proposed | Auth | Notes |
|---|---|---|---|---|
| Photo Album | Java 8/Boot 2.7 | Java 25/Boot 4 | Same | Cloud |

---

## Risks, Rollback, and Acceptance

- **Risks**: The move from Spring Boot 2.7 to 4.x is a major framework
  transition. Compatibility changes, including Java EE to Jakarta EE API
  changes and dependency updates, may affect application behavior.
- **Rollback**: Keep the pre-upgrade revision available and revert the
  framework/runtime change as a unit if acceptance checks fail. No production
  database or Azure resource changes are included.
- **Acceptance criteria**: Build on the proposed Java runtime; pass existing
  unit tests and the planned mocked integration checks; preserve documented
  upload, gallery, detail, and delete behavior; and rerun dependency security
  checks with verified findings resolved or explicitly documented.

---

## Open Questions & Questionnaire

- [x] Q: Should infrastructure be provisioned? → A: No; no Azure infrastructure
  provisioning was requested or identified in the repository.
- [x] Q: Should integration testing be included? → A: Yes; use mocked external
  dependencies because no provisioned test environment was specified.
- [x] Q: Should security/CVE remediation be included? → A: Yes; use the
  questionnaire default and verify reported findings before remediation.
- [x] Q: Which Azure deployment target should be used? → A: No deployment;
  hosting is not selected in this plan.
- [x] Q: Should containerization be added? → A: No new containerization task;
  no deployment target was requested and the repository already documents
  Docker-based local operation.
