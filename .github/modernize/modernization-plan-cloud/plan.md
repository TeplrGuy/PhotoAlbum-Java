# Modernization Plan: Cloud Readiness and Java Upgrade

**Project**: Photo Album
**Plan name**: `modernization-plan-cloud`
**Language/build**: Java / Maven
**Status**: Proposal for owner review; no migration, provisioning, or deployment is authorized by this plan.

## Evidence and Current State

- The application targets Java 8 and Spring Boot 2.7.18 (Spring Framework 5.x), both identified as unsupported by the checked-in AppCAT assessment.
- The application is a Dockerized Spring MVC photo gallery using Thymeleaf, Spring Data JPA, Spring Security, and Oracle Database. Photos are stored as database BLOBs.
- The AppCAT assessment considers Azure App Service, Azure Container Apps, and Azure Kubernetes Service. It does not select a hosting target.
- The separate Oracle-to-PostgreSQL readiness assessment is static-only. It reports 10 Oracle hotspots and three unresolved/absent/ambiguous object references; no Oracle DDL or PostgreSQL DDL snapshot was supplied. It did not run a build, tests, Docker validation, or a live database check.
- The upgrade assessment reports Commons IO 2.11.0 with CVE-2024-47554 and flags upload validation, upload-count handling, logging, and an obsolete Spring Security API for source-level verification.
- Existing project documentation describes local Docker Compose operation. It is not evidence that the container is production-ready for Azure.

## Proposed Target and Scope

1. **Runtime/framework**: Upgrade to a currently supported Java LTS and compatible Spring Boot/Spring Framework versions. Java 25 with Spring Boot 4.x / Spring Framework 7.x is the proposed target from the existing upgrade plan; verify exact compatibility and support status before execution. Preserve the existing photo-gallery behavior and API contracts.
2. **Hosting**: Evaluate Azure Container Apps as the preferred candidate for the existing containerized monolith. Compare against App Service using operational requirements and the project’s actual runtime needs before selecting a target. AKS is not the default recommendation absent a demonstrated orchestration requirement.
3. **Database**: Evaluate Azure Database for PostgreSQL as the cloud database candidate from the Oracle-to-PostgreSQL assessment. Treat conversion as conditional until a reviewed target schema/DDL is supplied and the three unresolved references are resolved. Preserve Oracle as the current system of record until data reconciliation and cutover are explicitly approved.
4. **Security and operations**: Verify and remediate confirmed dependency/code findings; externalize secrets; define health, telemetry, backup, recovery, and deployment requirements for the selected hosting/database targets.

This plan does not include Azure resource provisioning, production data changes, DNS/cutover, or a claim that Oracle-to-PostgreSQL conversion is already validated.

## Work Sequence

1. Establish a reproducible baseline: build, existing tests, documented upload/gallery/detail/delete workflows, database schema and configuration inventory, and deployment assumptions.
2. Resolve target decisions: confirm Java/Spring versions and support, choose hosting/database targets, obtain and review database DDL, resolve Oracle-specific SQL and target-object references, and approve migration boundaries.
3. Upgrade the Java runtime and Spring stack, including Jakarta namespace and dependency compatibility work; adapt the Oracle JDBC driver and other dependencies as needed.
4. Remediate verified security findings, including the Commons IO CVE, and review upload validation/limits, security logging, and obsolete security APIs without applying unverified assessment claims.
5. If PostgreSQL is approved, convert the persistence/schema/query layer and prepare a repeatable, reversible data-migration and reconciliation approach. Otherwise retain Oracle and document the selected cloud connectivity and operational model.
6. Prepare the selected cloud deployment configuration: container build/runtime settings, external configuration and secret handling, health probes, telemetry, least-privilege identity/access, and database connectivity.
7. Rehearse migration and deployment in an isolated non-production environment, then validate behavior, security, performance, backup/restore, and rollback before any production change.

## Risks, Controls, and Rollback

| Risk | Control / decision gate |
|---|---|
| Major Java/Spring transition changes APIs or behavior | Upgrade in a controlled branch; verify supported version compatibility and run baseline scenarios after each migration stage. |
| Oracle SQL or schema semantics do not map directly to PostgreSQL | Require reviewed DDL, resolve all reported references, test converted queries and data types, and reconcile row counts and representative BLOBs before approval. |
| Cloud hosting assumptions are not validated by local Docker use | Verify production container startup, configuration, health checks, resource sizing, identity, network access, and observability in a non-production environment. |
| AI-generated security findings may be inaccurate | Confirm each finding against source and dependency metadata; fix confirmed issues and document rejected findings with evidence. |
| Data migration or deployment causes service/data loss | Preserve Oracle and the previous deployable artifact until explicit cutover approval; rehearse restore and rollback using verified backups. |

## Acceptance Criteria

- The selected Java/Spring versions and hosting/database targets are explicitly approved and supported at implementation time.
- Maven build and existing unit tests pass on the target JDK; upload, gallery, detail/navigation, deletion, and persistence workflows pass integration/system checks.
- Every confirmed dependency vulnerability is fixed or has a documented, approved disposition; the dependency scan is rerun.
- If PostgreSQL migration is selected, target schema/query validation, migration rehearsal, data reconciliation (including photo BLOBs), and rollback are demonstrated. No claim of live-target readiness is based solely on static analysis or mocks.
- Cloud deployment validation covers configuration/secrets, health, telemetry, access control, performance, backup/restore, and rollback in an isolated environment.
- Production provisioning, data movement, or cutover proceeds only after separate owner approval.

## Open Decisions

- Confirm Java/Spring target compatibility and support status at execution time.
- Select Azure Container Apps or App Service based on operational requirements.
- Confirm whether PostgreSQL migration is in scope; provide reviewed Oracle and PostgreSQL schema snapshots and resolve the three assessment references first.
- Confirm production availability, data volume, performance, compliance, recovery objectives, and cutover constraints.
