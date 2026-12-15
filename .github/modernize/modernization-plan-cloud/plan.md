# Modernization Plan: App Service and PostgreSQL

**Project**: Photo Album
**Plan name**: `modernization-plan-cloud`
**Language/build**: Java / Maven
**Phase**: Planning only. No application migration, infrastructure provisioning, database changes, data movement, or deployment is being performed now.

## Confirmed Scope and Evidence

- The application currently targets Java 8 and Spring Boot 2.7.18 (Spring Framework 5.x); the checked-in AppCAT assessment identifies these as unsupported.
- The application is a Dockerized Spring MVC photo gallery using Thymeleaf, Spring Data JPA, Spring Security, and Oracle Database. Photo data, including image bytes, is stored in Oracle BLOBs.
- The modernization target is **Azure App Service** and a **migration from Oracle to Azure Database for PostgreSQL**. PostgreSQL conversion is in scope for the future implementation; it is not being executed during this planning update.
- Workload planning assumptions supplied by the owner: up to **200 registered users**, **5,000 requests per day maximum**, and **at most 5 concurrent users**. These figures are not a substitute for payload, burst, latency, availability, or storage-growth measurements.
- The checked-in Oracle-to-PostgreSQL readiness assessment is static-only. It reports 10 Oracle hotspots and three unresolved/absent/ambiguous object references. No Oracle DDL or PostgreSQL DDL snapshot was supplied; no build, tests, Docker validation, or live database check was performed by that assessment.
- The upgrade assessment reports Commons IO 2.11.0 with CVE-2024-47554 and flags upload validation, upload-count handling, logging, and an obsolete Spring Security API for source-level verification.
- Existing Docker Compose instructions establish local operation, not production readiness.

## Proposed Target Architecture

1. **Java and Spring**: Target **Java 25 LTS** and a compatible, supported Spring Boot/Spring Framework release. As of this plan’s date, Java 27 is the newest feature release but is non-LTS; Java 25 is the latest LTS and is listed as a native App Service Java runtime. Java 25 is therefore the production-oriented default. Recheck App Service and framework support when implementation is approved; do not silently substitute Java 27 or an unsupported runtime.
2. **Application hosting**: Use **Azure App Service for Linux**, running the Spring Boot executable JAR using the Java SE runtime. Plan around an App Service Standard tier as an initial production-capable sizing hypothesis, with one instance initially and a maximum of two for scale-out after load testing. Confirm SKU/instance count from performance and availability requirements before provisioning; a single instance is not high availability.
3. **Database**: Migrate the persistence layer and data to **Azure Database for PostgreSQL Flexible Server**. Use private network connectivity from App Service, TLS, least-privilege access, and Microsoft Entra authentication with managed identity where supported by the selected driver/configuration. Retain Oracle as the source of truth until migration reconciliation and cutover are separately approved.
4. **Low-volume sizing hypothesis**: Begin database testing with a small Burstable compute tier and right-size from representative query, upload, storage, and peak-load measurements. Do not select a final vCore, storage capacity, or HA mode until photo count/size, growth, I/O, RPO/RTO, and availability requirements are established. The request/concurrency figures alone cannot determine these.
5. **Operations and security**: Externalize configuration; use managed identity and Key Vault references for any secrets that remain; enable health checks, Application Insights/Log Analytics, alerts, automated backups and point-in-time recovery. Set backup retention, regional placement, and availability topology from approved recovery, compliance, and cost requirements. Use deployment slots/controlled releases where supported by the selected App Service tier.

These are planning recommendations, not deployed resources or verified capacity guarantees. No Azure region, cost estimate, service-level objective, or production topology is claimed.

## Future Work Sequence

1. Capture the current build/test baseline and end-to-end scenarios for upload/validation, gallery, detail/navigation, deletion, and persistence. Inventory Oracle schema, SQL, data volume, photo sizes, and runtime configuration.
2. Complete migration design: obtain reviewed Oracle DDL and a PostgreSQL target schema; resolve the three assessment references; map Oracle-specific queries, types, sequences/identifiers, transaction semantics, and BLOB handling; document data validation, cutover, and rollback.
3. Upgrade Java and Spring to the approved Java 25 LTS and compatible supported framework versions. Resolve Jakarta namespace changes, update the Oracle JDBC driver for the transition phase if needed, and preserve application behavior.
4. Verify and remediate confirmed security findings, including the Commons IO CVE. Review upload type/size/count limits, security-sensitive logging, and obsolete security APIs against actual code and tests.
5. Implement the Oracle-to-PostgreSQL schema, repository/query, connection/authentication, and data migration changes. Preserve metadata and image bytes; test representative data and reconcile counts, checksums, and application-visible behavior.
6. Prepare the App Service and PostgreSQL configuration: private connectivity, TLS, identity, secrets, health checks, telemetry, backups, alerts, and deployment/rollback procedures.
7. Rehearse the full migration and deployment in a non-production environment using representative workload and data. Validate functionality, performance, security, restore, and rollback before any production change.

## Workload and Capacity Validation

- Treat 200 users, 5,000 requests/day, and no more than 5 concurrent users as upper-bound planning inputs, not an SLA or capacity guarantee.
- Measure realistic bursts, photo upload/download sizes, database read/write mix, and storage growth. Exercise at least the stated concurrency and a reasonable burst above the daily average.
- Start the App Service and PostgreSQL at the proposed small baseline only in a test environment; measure response-time percentiles, CPU, memory, database connections, storage, and throttling before final sizing.
- Define alert thresholds and scale rules from measurements. Scale App Service out only when sustained resource or latency signals warrant it; keep database compute/storage independently adjustable.
- Confirm availability, data-loss tolerance, recovery time, backup retention, and budget with the owner before setting production HA and retention values.

## Risks, Controls, and Rollback

| Risk | Control / decision gate |
|---|---|
| Java 27 is newer but non-LTS, and App Service native runtime support may not include every release | Use Java 25 LTS as the default native App Service runtime; verify exact runtime/framework support again before implementation. |
| Spring major-version changes affect APIs or behavior | Upgrade in a controlled branch and run baseline scenarios after each stage. |
| Oracle SQL/schema semantics differ from PostgreSQL | Require reviewed target DDL, resolve all reported references, test converted queries/types, and reconcile photo metadata and bytes before cutover. |
| Low daily request volume hides bursts, expensive image transfers, or database bottlenecks | Test representative payloads and peak concurrency; size from measured resource/latency data rather than request count alone. |
| Single App Service instance or non-HA database does not meet availability objectives | Treat the initial topology as a sizing hypothesis; select multi-instance/HA deployment only after RTO/RPO and budget are agreed. |
| AI-generated security findings may be inaccurate | Confirm each finding against source and resolved dependencies; remediate confirmed issues and document rejected findings with evidence. |
| Data migration or deployment causes service/data loss | Keep Oracle and the previous deployable artifact available until reconciliation passes and an explicit production cutover is approved; rehearse restore and rollback. |

## Acceptance Criteria for Future Implementation

- Java 25 LTS and compatible supported Spring versions are verified for the selected App Service runtime at implementation time.
- Build and existing tests pass on the target JDK; upload, gallery, detail/navigation, deletion, and persistence scenarios pass integration/system checks.
- PostgreSQL schema/query behavior is validated against reviewed DDL; representative photo metadata and BLOBs are migrated and reconciled; migration and rollback are rehearsed.
- Confirmed dependency vulnerabilities are fixed or have an approved, evidence-backed disposition; dependency scanning is rerun.
- A non-production App Service/PostgreSQL deployment passes security, workload, health, backup/restore, and rollback validation against the confirmed workload envelope.
- No production resource provisioning, data movement, or cutover occurs without separate owner approval.

## Remaining Planning Inputs

- Azure region and applicable data residency/compliance constraints.
- Photo count, current database size, average/maximum upload size, growth rate, and retention/deletion policy.
- Availability target, RPO/RTO, backup retention, and whether production requires zone-redundant database HA or multiple App Service instances.
- Latency expectations, burst profile, budget, and maintenance window.
