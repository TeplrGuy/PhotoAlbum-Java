# Security Assessment Report

**Generated:** 2026-12-28T15:29:27.693293Z

## Summary

| Metric | Count |
|--------|-------|
| Total Findings | 70 |
| CVE Vulnerabilities | 66 |
| CWE Vulnerabilities | 4 |
| Total Rules Assessed | 59 |
| Rules Passed | 55 |

### By Severity

| Severity | Count |
|----------|-------|
| mandatory | 67 |
| optional | 1 |
| potential | 2 |

## CVE Findings (Dependency Vulnerabilities)

### CVE-2016-1000027: Pivotal Spring Framework contains unsafe Java deserialization methods
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2016-1000027](https://github.com/advisories/GHSA-4wrc-f8pq-fpqp) — Pivotal Spring Framework contains unsafe Java deserialization methods

Severity: CRITICAL

Affected dependencies:
  - org.springframework:spring-web:5.3.31 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

Recommended fix:
  - Upgrade org.springframework:spring-web to 6.0.0 or later

### CVE-2022-1471: SnakeYaml Constructor Deserialization Remote Code Execution
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2022-1471](https://github.com/advisories/GHSA-mjmj-j48q-9wg2) — SnakeYaml Constructor Deserialization Remote Code Execution

Severity: HIGH

Affected dependencies:
  - org.yaml:snakeyaml:1.30 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

Recommended fix:
  - Upgrade org.yaml:snakeyaml to 2.0 or later

### CVE-2022-25857: Uncontrolled Resource Consumption in snakeyaml
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2022-25857](https://github.com/advisories/GHSA-3mc7-4q67-w48m) — Uncontrolled Resource Consumption in snakeyaml

Severity: HIGH

Affected dependencies:
  - org.yaml:snakeyaml:1.30 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

Recommended fix:
  - Upgrade org.yaml:snakeyaml to 1.31 or later

### CVE-2022-45868: Password exposure in H2 Database 
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:89

[CVE-2022-45868](https://github.com/advisories/GHSA-22wj-vf5f-wrvj) — Password exposure in H2 Database 

Severity: HIGH

Affected dependencies:
  - com.h2database:h2:2.1.214 (direct, dependency tree rooted at pom.xml:89)

Recommended fix:
  - Upgrade com.h2database:h2 to 2.2.220 or later

### CVE-2023-6378: logback serialization vulnerability
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2023-6378](https://github.com/advisories/GHSA-vmq6-5m68-f53m) — logback serialization vulnerability

Severity: HIGH

Affected dependencies:
  - ch.qos.logback:logback-classic:1.2.12 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)
  - ch.qos.logback:logback-core:1.2.12 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

Recommended fix:
  - Upgrade ch.qos.logback:logback-classic to 1.2.13 or later
  - Upgrade ch.qos.logback:logback-core to 1.2.13 or later

### CVE-2023-6481: Logback is vulnerable to an attacker mounting a Denial-Of-Service attack by sending poisoned data
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2023-6481](https://github.com/advisories/GHSA-gm62-rw4g-vrc4) — Logback is vulnerable to an attacker mounting a Denial-Of-Service attack by sending poisoned data

Severity: HIGH

Affected dependencies:
  - ch.qos.logback:logback-core:1.2.12 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

Recommended fix:
  - Upgrade ch.qos.logback:logback-core to 1.2.13 or later

### CVE-2024-22243: Spring Web vulnerable to Open Redirect or Server Side Request Forgery
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2024-22243](https://github.com/advisories/GHSA-ccgv-vj62-xf9h) — Spring Web vulnerable to Open Redirect or Server Side Request Forgery

Severity: HIGH

Affected dependencies:
  - org.springframework:spring-web:5.3.31 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

### CVE-2024-22257: Erroneous authentication pass in Spring Security
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:63

[CVE-2024-22257](https://github.com/advisories/GHSA-f3jh-qvm4-mg39) — Erroneous authentication pass in Spring Security

Severity: HIGH

Affected dependencies:
  - org.springframework.security:spring-security-core:5.7.11 (transitive via org.springframework.boot:spring-boot-starter-security, dependency tree rooted at pom.xml:63)

Recommended fix:
  - Upgrade org.springframework.security:spring-security-core to 6.2.3 or later

### CVE-2024-22259: Spring Framework URL Parsing with Host Validation Vulnerability
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2024-22259](https://github.com/advisories/GHSA-hgjh-9rj2-g67j) — Spring Framework URL Parsing with Host Validation Vulnerability

Severity: HIGH

Affected dependencies:
  - org.springframework:spring-web:5.3.31 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

Recommended fix:
  - Upgrade org.springframework:spring-web to 5.3.33 or later

### CVE-2024-22262: Spring Framework URL Parsing with Host Validation
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2024-22262](https://github.com/advisories/GHSA-2wrp-6fg6-hmc5) — Spring Framework URL Parsing with Host Validation

Severity: HIGH

Affected dependencies:
  - org.springframework:spring-web:5.3.31 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

Recommended fix:
  - Upgrade org.springframework:spring-web to 6.1.6 or later

### CVE-2024-34750: Apache Tomcat - Denial of Service
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2024-34750](https://github.com/advisories/GHSA-wm9w-rjj3-j356) — Apache Tomcat - Denial of Service

Severity: HIGH

Affected dependencies:
  - org.apache.tomcat.embed:tomcat-embed-core:9.0.83 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

### CVE-2024-38286: Apache Tomcat Allocation of Resources Without Limits or Throttling vulnerability
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2024-38286](https://github.com/advisories/GHSA-7jqf-v358-p8g7) — Apache Tomcat Allocation of Resources Without Limits or Throttling vulnerability

Severity: HIGH

Affected dependencies:
  - org.apache.tomcat.embed:tomcat-embed-core:9.0.83 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

### CVE-2024-38816: Path traversal vulnerability in functional web frameworks
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2024-38816](https://github.com/advisories/GHSA-cx7f-g6mp-7hqm) — Path traversal vulnerability in functional web frameworks

Severity: HIGH

Affected dependencies:
  - org.springframework:spring-webmvc:5.3.31 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

### CVE-2024-38819: Spring Framework Path Traversal vulnerability
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2024-38819](https://github.com/advisories/GHSA-g5vr-rgqm-vf78) — Spring Framework Path Traversal vulnerability

Severity: HIGH

Affected dependencies:
  - org.springframework:spring-webmvc:5.3.31 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

### CVE-2024-38821: Spring Security vulnerable to Authorization Bypass of Static Resources in WebFlux Applications
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:63

[CVE-2024-38821](https://github.com/advisories/GHSA-c4q5-6c82-3qpw) — Spring Security vulnerable to Authorization Bypass of Static Resources in WebFlux Applications

Severity: CRITICAL

Affected dependencies:
  - org.springframework.security:spring-security-web:5.7.11 (transitive via org.springframework.boot:spring-boot-starter-security, dependency tree rooted at pom.xml:63)

Recommended fix:
  - Upgrade org.springframework.security:spring-security-web to 5.7.13 or later

### CVE-2024-47554: Apache Commons IO: Possible denial of service attack on untrusted input to XmlStreamReader
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:69

[CVE-2024-47554](https://github.com/advisories/GHSA-78wr-2p64-hpwj) — Apache Commons IO: Possible denial of service attack on untrusted input to XmlStreamReader

Severity: HIGH

Affected dependencies:
  - commons-io:commons-io:2.11.0 (direct, dependency tree rooted at pom.xml:69)

Recommended fix:
  - Upgrade commons-io:commons-io to 2.14.0 or later

### CVE-2024-50379: Apache Tomcat Time-of-check Time-of-use (TOCTOU) Race Condition vulnerability
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2024-50379](https://github.com/advisories/GHSA-5j33-cvvr-w245) — Apache Tomcat Time-of-check Time-of-use (TOCTOU) Race Condition vulnerability

Severity: HIGH

Affected dependencies:
  - org.apache.tomcat.embed:tomcat-embed-core:9.0.83 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

### CVE-2024-56337: Apache Tomcat Time-of-check Time-of-use (TOCTOU) Race Condition vulnerability
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2024-56337](https://github.com/advisories/GHSA-27hp-xhwr-wr2m) — Apache Tomcat Time-of-check Time-of-use (TOCTOU) Race Condition vulnerability

Severity: HIGH

Affected dependencies:
  - org.apache.tomcat.embed:tomcat-embed-core:9.0.83 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

Recommended fix:
  - Upgrade org.apache.tomcat.embed:tomcat-embed-core to 9.0.98 or later

### CVE-2025-22228: Spring Security Does Not Enforce Password Length
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:63

[CVE-2025-22228](https://github.com/advisories/GHSA-mg83-c7gq-rv5c) — Spring Security Does Not Enforce Password Length

Severity: HIGH

Affected dependencies:
  - org.springframework.security:spring-security-crypto:5.7.11 (transitive via org.springframework.boot:spring-boot-starter-security, dependency tree rooted at pom.xml:63)

Recommended fix:
  - Upgrade org.springframework.security:spring-security-crypto to 5.7.16 or later

### CVE-2025-22235: Spring Boot EndpointRequest.to() creates wrong matcher if actuator endpoint is not exposed
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:96

[CVE-2025-22235](https://github.com/advisories/GHSA-rc42-6c7j-7h5r) — Spring Boot EndpointRequest.to() creates wrong matcher if actuator endpoint is not exposed

Severity: HIGH

Affected dependencies:
  - org.springframework.boot:spring-boot:2.7.18 (transitive via org.springframework.boot:spring-boot-devtools, dependency tree rooted at pom.xml:96)

Recommended fix:
  - Upgrade org.springframework.boot:spring-boot to 3.4.5 or later

### CVE-2025-24813: Apache Tomcat: Potential RCE and/or information disclosure and/or information corruption with partial PUT
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2025-24813](https://github.com/advisories/GHSA-83qj-6fr2-vhqg) — Apache Tomcat: Potential RCE and/or information disclosure and/or information corruption with partial PUT

Severity: CRITICAL

Affected dependencies:
  - org.apache.tomcat.embed:tomcat-embed-core:9.0.83 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

### CVE-2025-41249: Spring Framework annotation detection mechanism may result in improper authorization
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:82

[CVE-2025-41249](https://github.com/advisories/GHSA-jmp9-x22r-554x) — Spring Framework annotation detection mechanism may result in improper authorization

Severity: HIGH

Affected dependencies:
  - org.springframework:spring-core:5.3.31 (transitive via org.springframework.boot:spring-boot-starter-test, dependency tree rooted at pom.xml:82)

Recommended fix:
  - Upgrade org.springframework:spring-core to 6.2.11 or later

### CVE-2025-48988: Apache Tomcat - DoS in multipart upload
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2025-48988](https://github.com/advisories/GHSA-h3gc-qfqq-6h8f) — Apache Tomcat - DoS in multipart upload

Severity: HIGH

Affected dependencies:
  - org.apache.tomcat.embed:tomcat-embed-core:9.0.83 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

### CVE-2025-48989: Apache Tomcat Improper Resource Shutdown or Release vulnerability
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2025-48989](https://github.com/advisories/GHSA-gqp3-2cvr-x8m3) — Apache Tomcat Improper Resource Shutdown or Release vulnerability

Severity: HIGH

Affected dependencies:
  - org.apache.tomcat.embed:tomcat-embed-core:9.0.83 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

Recommended fix:
  - Upgrade org.apache.tomcat.embed:tomcat-embed-core to 9.0.108 or later

### CVE-2025-52520: Apache Tomcat Catalina is vulnerable to DoS attack through bypassing of size limits
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2025-52520](https://github.com/advisories/GHSA-wr62-c79q-cv37) — Apache Tomcat Catalina is vulnerable to DoS attack through bypassing of size limits

Severity: HIGH

Affected dependencies:
  - org.apache.tomcat.embed:tomcat-embed-core:9.0.83 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

### CVE-2025-52999: jackson-core can throw a StackoverflowError when processing deeply nested data
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:76

[CVE-2025-52999](https://github.com/advisories/GHSA-h46c-h94j-95f3) — jackson-core can throw a StackoverflowError when processing deeply nested data

Severity: HIGH

Affected dependencies:
  - com.fasterxml.jackson.core:jackson-core:2.13.5 (transitive via org.springframework.boot:spring-boot-starter-json, dependency tree rooted at pom.xml:76)

Recommended fix:
  - Upgrade com.fasterxml.jackson.core:jackson-core to 2.15.0 or later

### CVE-2025-53506: Apache Tomcat Coyote vulnerable to Denial of Service via excessive HTTP/2 streams
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2025-53506](https://github.com/advisories/GHSA-25xr-qj8w-c4vf) — Apache Tomcat Coyote vulnerable to Denial of Service via excessive HTTP/2 streams

Severity: HIGH

Affected dependencies:
  - org.apache.tomcat.embed:tomcat-embed-core:9.0.83 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

Recommended fix:
  - Upgrade org.apache.tomcat.embed:tomcat-embed-core to 11.0.9 or later

### CVE-2025-55752: Apache Tomcat Vulnerable to Relative Path Traversal
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2025-55752](https://github.com/advisories/GHSA-wmwf-9ccg-fff5) — Apache Tomcat Vulnerable to Relative Path Traversal

Severity: HIGH

Affected dependencies:
  - org.apache.tomcat.embed:tomcat-embed-core:9.0.83 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

### CVE-2026-22732: Spring Security HTTP Headers Are not Written Under Some Conditions
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:63

[CVE-2026-22732](https://github.com/advisories/GHSA-mf92-479x-3373) — Spring Security HTTP Headers Are not Written Under Some Conditions

Severity: CRITICAL

Affected dependencies:
  - org.springframework.security:spring-security-web:5.7.11 (transitive via org.springframework.boot:spring-boot-starter-security, dependency tree rooted at pom.xml:63)

Recommended fix:
  - Upgrade org.springframework.security:spring-security-web to 7.0.4 or later

### CVE-2026-24400: AssertJ has XML External Entity (XXE) vulnerability when parsing untrusted XML via isXmlEqualTo assertion
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:82

[CVE-2026-24400](https://github.com/advisories/GHSA-rqfh-9r24-8c9r) — AssertJ has XML External Entity (XXE) vulnerability when parsing untrusted XML via isXmlEqualTo assertion

Severity: HIGH

Affected dependencies:
  - org.assertj:assertj-core:3.22.0 (transitive via org.springframework.boot:spring-boot-starter-test, dependency tree rooted at pom.xml:82)

Recommended fix:
  - Upgrade org.assertj:assertj-core to 3.27.7 or later

### CVE-2026-24734: Apache Tomcat has an Improper Input Validation vulnerability
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2026-24734](https://github.com/advisories/GHSA-mgp5-rv84-w37q) — Apache Tomcat has an Improper Input Validation vulnerability

Severity: HIGH

Affected dependencies:
  - org.apache.tomcat.embed:tomcat-embed-core:9.0.83 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

Recommended fix:
  - Upgrade org.apache.tomcat.embed:tomcat-embed-core to 9.0.115 or later

### CVE-2026-24880: Apache Tomcat has an HTTP Request/Response Smuggling vulnerability
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2026-24880](https://github.com/advisories/GHSA-563x-q5rq-57qp) — Apache Tomcat has an HTTP Request/Response Smuggling vulnerability

Severity: HIGH

Affected dependencies:
  - org.apache.tomcat.embed:tomcat-embed-core:9.0.83 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

Recommended fix:
  - Upgrade org.apache.tomcat.embed:tomcat-embed-core to 11.0.20 or later

### CVE-2026-34483: Apache Tomcat has an Improper Encoding or Escaping of Output vulnerability in the JsonAccessLogValve
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2026-34483](https://github.com/advisories/GHSA-rv64-5gf8-9qq8) — Apache Tomcat has an Improper Encoding or Escaping of Output vulnerability in the JsonAccessLogValve

Severity: HIGH

Affected dependencies:
  - org.apache.tomcat.embed:tomcat-embed-core:9.0.83 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

Recommended fix:
  - Upgrade org.apache.tomcat.embed:tomcat-embed-core to 11.0.21 or later

### CVE-2026-34487: Apache Tomcat vulnerable to Insertion of Sensitive Information into Log File
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2026-34487](https://github.com/advisories/GHSA-x4m4-345f-5h5g) — Apache Tomcat vulnerable to Insertion of Sensitive Information into Log File

Severity: HIGH

Affected dependencies:
  - org.apache.tomcat.embed:tomcat-embed-core:9.0.83 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

Recommended fix:
  - Upgrade org.apache.tomcat.embed:tomcat-embed-core to 11.0.21 or later

### CVE-2026-40477: Improper restriction of the scope of accessible objects in Thymeleaf expressions
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:38

[CVE-2026-40477](https://github.com/advisories/GHSA-r4v4-5mwr-2fwr) — Improper restriction of the scope of accessible objects in Thymeleaf expressions

Severity: CRITICAL

Affected dependencies:
  - org.thymeleaf:thymeleaf:3.0.15.RELEASE (transitive via org.springframework.boot:spring-boot-starter-thymeleaf, dependency tree rooted at pom.xml:38)
  - org.thymeleaf:thymeleaf-spring5:3.0.15.RELEASE (transitive via org.springframework.boot:spring-boot-starter-thymeleaf, dependency tree rooted at pom.xml:38)

Recommended fix:
  - Upgrade org.thymeleaf:thymeleaf to 3.1.4.RELEASE or later
  - Upgrade org.thymeleaf:thymeleaf-spring5 to 3.1.4.RELEASE or later

### CVE-2026-40478: Improper neutralization of specific syntax patterns for unauthorized expressions in Thymeleaf
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:38

[CVE-2026-40478](https://github.com/advisories/GHSA-xjw8-8c5c-9r79) — Improper neutralization of specific syntax patterns for unauthorized expressions in Thymeleaf

Severity: CRITICAL

Affected dependencies:
  - org.thymeleaf:thymeleaf:3.0.15.RELEASE (transitive via org.springframework.boot:spring-boot-starter-thymeleaf, dependency tree rooted at pom.xml:38)
  - org.thymeleaf:thymeleaf-spring5:3.0.15.RELEASE (transitive via org.springframework.boot:spring-boot-starter-thymeleaf, dependency tree rooted at pom.xml:38)

Recommended fix:
  - Upgrade org.thymeleaf:thymeleaf to 3.1.4.RELEASE or later
  - Upgrade org.thymeleaf:thymeleaf-spring5 to 3.1.4.RELEASE or later

### CVE-2026-40972: Spring Boot DevTools remote secret comparison is vulnerable to timing attacks
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:96

[CVE-2026-40972](https://github.com/advisories/GHSA-56v8-86gj-66jp) — Spring Boot DevTools remote secret comparison is vulnerable to timing attacks

Severity: HIGH

Affected dependencies:
  - org.springframework.boot:spring-boot-devtools:2.7.18 (direct, dependency tree rooted at pom.xml:96)

### CVE-2026-40973: Spring Boot accepts predictable temp directory without ownership verification
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:96

[CVE-2026-40973](https://github.com/advisories/GHSA-wwpq-f5c3-7hvx) — Spring Boot accepts predictable temp directory without ownership verification

Severity: HIGH

Affected dependencies:
  - org.springframework.boot:spring-boot:2.7.18 (transitive via org.springframework.boot:spring-boot-devtools, dependency tree rooted at pom.xml:96)

### CVE-2026-41284: Apache Tomcat: Unbounded read in WebDAV LOCK and  PROPFIND handling
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2026-41284](https://github.com/advisories/GHSA-gx5v-xp9w-j4cg) — Apache Tomcat: Unbounded read in WebDAV LOCK and  PROPFIND handling

Severity: HIGH

Affected dependencies:
  - org.apache.tomcat.embed:tomcat-embed-core:9.0.83 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

Recommended fix:
  - Upgrade org.apache.tomcat.embed:tomcat-embed-core to 11.0.22 or later

### CVE-2026-41293: Apache Tomcat - HTTP/2 request headers not validated
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2026-41293](https://github.com/advisories/GHSA-r29c-68gh-xp6x) — Apache Tomcat - HTTP/2 request headers not validated

Severity: CRITICAL

Affected dependencies:
  - org.apache.tomcat.embed:tomcat-embed-core:9.0.83 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

Recommended fix:
  - Upgrade org.apache.tomcat.embed:tomcat-embed-core to 9.0.118 or later

### CVE-2026-41716: Spring Data Commons: Heap exhaustion from unbounded property-lookup cache retaining crafted string keys
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:44

[CVE-2026-41716](https://github.com/advisories/GHSA-9fw2-h3hf-293r) — Spring Data Commons: Heap exhaustion from unbounded property-lookup cache retaining crafted string keys

Severity: HIGH

Affected dependencies:
  - org.springframework.data:spring-data-commons:2.7.18 (transitive via org.springframework.boot:spring-boot-starter-data-jpa, dependency tree rooted at pom.xml:44)

### CVE-2026-41842: Spring Framework Denial of Service via Versioned Resources in Spring MVC and WebFlux
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2026-41842](https://github.com/advisories/GHSA-x23c-287f-qqv5) — Spring Framework Denial of Service via Versioned Resources in Spring MVC and WebFlux

Severity: HIGH

Affected dependencies:
  - org.springframework:spring-webmvc:5.3.31 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

### CVE-2026-41845: Spring Framework Cross-site Scripting via JavaScriptUtils
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2026-41845](https://github.com/advisories/GHSA-3chg-m5w7-qfv5) — Spring Framework Cross-site Scripting via JavaScriptUtils

Severity: HIGH

Affected dependencies:
  - org.springframework:spring-webmvc:5.3.31 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

### CVE-2026-41849: Spring Framework Denial of Service via Integer Overflow in SpEL Expressions
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2026-41849](https://github.com/advisories/GHSA-775g-4xr8-78h8) — Spring Framework Denial of Service via Integer Overflow in SpEL Expressions

Severity: HIGH

Affected dependencies:
  - org.springframework:spring-expression:5.3.31 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

### CVE-2026-41850: Spring Framework Algorithmic Denial of Service via SpEL Expressions
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2026-41850](https://github.com/advisories/GHSA-r5w3-xv2f-j59q) — Spring Framework Algorithmic Denial of Service via SpEL Expressions

Severity: HIGH

Affected dependencies:
  - org.springframework:spring-expression:5.3.31 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

### CVE-2026-41901: Sandboxed Thymeleaf expressions vulnerable to improper recognition of unauthorized syntax patterns
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:38

[CVE-2026-41901](https://github.com/advisories/GHSA-c9ph-gxww-7744) — Sandboxed Thymeleaf expressions vulnerable to improper recognition of unauthorized syntax patterns

Severity: CRITICAL

Affected dependencies:
  - org.thymeleaf:thymeleaf:3.0.15.RELEASE (transitive via org.springframework.boot:spring-boot-starter-thymeleaf, dependency tree rooted at pom.xml:38)
  - org.thymeleaf:thymeleaf-spring5:3.0.15.RELEASE (transitive via org.springframework.boot:spring-boot-starter-thymeleaf, dependency tree rooted at pom.xml:38)

Recommended fix:
  - Upgrade org.thymeleaf:thymeleaf to 3.1.5.RELEASE or later
  - Upgrade org.thymeleaf:thymeleaf-spring5 to 3.1.5.RELEASE or later

### CVE-2026-42498: Apache Tomcat - WebSocket authentication header exposure
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2026-42498](https://github.com/advisories/GHSA-fv25-8xcx-gqjc) — Apache Tomcat - WebSocket authentication header exposure

Severity: HIGH

Affected dependencies:
  - org.apache.tomcat.embed:tomcat-embed-core:9.0.83 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

Recommended fix:
  - Upgrade org.apache.tomcat.embed:tomcat-embed-core to 11.0.22 or later

### CVE-2026-43512: Apache Tomcat - Digest authenticator will authenticate any unknown user
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2026-43512](https://github.com/advisories/GHSA-h6fc-48rj-7qqh) — Apache Tomcat - Digest authenticator will authenticate any unknown user

Severity: CRITICAL

Affected dependencies:
  - org.apache.tomcat.embed:tomcat-embed-core:9.0.83 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

Recommended fix:
  - Upgrade org.apache.tomcat.embed:tomcat-embed-core to 11.0.22 or later

### CVE-2026-43513: Apache Tomcat: LockOutRealm treats user names as case-sensitive
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2026-43513](https://github.com/advisories/GHSA-5mp6-jrq3-r938) — Apache Tomcat: LockOutRealm treats user names as case-sensitive

Severity: HIGH

Affected dependencies:
  - org.apache.tomcat.embed:tomcat-embed-core:9.0.83 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

Recommended fix:
  - Upgrade org.apache.tomcat.embed:tomcat-embed-core to 11.0.22 or later

### CVE-2026-43515: Apache Tomcat - Security constraints not correctly applied
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2026-43515](https://github.com/advisories/GHSA-5m62-pw8w-7w9f) — Apache Tomcat - Security constraints not correctly applied

Severity: CRITICAL

Affected dependencies:
  - org.apache.tomcat.embed:tomcat-embed-core:9.0.83 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

Recommended fix:
  - Upgrade org.apache.tomcat.embed:tomcat-embed-core to 11.0.22 or later

### CVE-2026-47884: Spring Framework Improper Path Limitation in XsltView
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2026-47884](https://github.com/advisories/GHSA-pc63-qcmh-9cmg) — Spring Framework Improper Path Limitation in XsltView

Severity: CRITICAL

Affected dependencies:
  - org.springframework:spring-webmvc:5.3.31 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

Recommended fix:
  - Upgrade org.springframework:spring-webmvc to 7.0.9 or later

### CVE-2026-53404: Apache Tomcat's rewrite valve has an Always-Incorrect Control Flow Implementation vulnerability
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2026-53404](https://github.com/advisories/GHSA-h792-v28v-ppgr) — Apache Tomcat's rewrite valve has an Always-Incorrect Control Flow Implementation vulnerability

Severity: HIGH

Affected dependencies:
  - org.apache.tomcat.embed:tomcat-embed-core:9.0.83 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

### CVE-2026-54512: jackson-databind has a PolymorphicTypeValidator bypass via generic type parameters that allows arbitrary class instantiation
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:76

[CVE-2026-54512](https://github.com/advisories/GHSA-j3rv-43j4-c7qm) — jackson-databind has a PolymorphicTypeValidator bypass via generic type parameters that allows arbitrary class instantiation

Severity: HIGH

Affected dependencies:
  - com.fasterxml.jackson.core:jackson-databind:2.13.5 (transitive via org.springframework.boot:spring-boot-starter-json, dependency tree rooted at pom.xml:76)

Recommended fix:
  - Upgrade com.fasterxml.jackson.core:jackson-databind to 2.21.4 or later

### CVE-2026-54513: jackson-databind has an array subtype allowlist bypass in BasicPolymorphicTypeValidator (allowIfSubTypeIsArray)
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:76

[CVE-2026-54513](https://github.com/advisories/GHSA-rmj7-2vxq-3g9f) — jackson-databind has an array subtype allowlist bypass in BasicPolymorphicTypeValidator (allowIfSubTypeIsArray)

Severity: HIGH

Affected dependencies:
  - com.fasterxml.jackson.core:jackson-databind:2.13.5 (transitive via org.springframework.boot:spring-boot-starter-json, dependency tree rooted at pom.xml:76)

Recommended fix:
  - Upgrade com.fasterxml.jackson.core:jackson-databind to 3.1.4 or later

### CVE-2026-55276: Apache Tomcat has an Always-Incorrect Control Flow Implementation vulnerability
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2026-55276](https://github.com/advisories/GHSA-mqg3-r7h5-24x4) — Apache Tomcat has an Always-Incorrect Control Flow Implementation vulnerability

Severity: CRITICAL

Affected dependencies:
  - org.apache.tomcat.embed:tomcat-embed-core:9.0.83 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

### CVE-2026-55957: Apache Tomcat has a Missing Critical Step in Authentication vulnerability
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2026-55957](https://github.com/advisories/GHSA-7895-gffq-w6jq) — Apache Tomcat has a Missing Critical Step in Authentication vulnerability

Severity: HIGH

Affected dependencies:
  - org.apache.tomcat.embed:tomcat-embed-core:9.0.83 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

### CVE-2026-59282: Spring Framework denial of service via unbounded list growth in data binding
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2026-59282](https://github.com/advisories/GHSA-96vf-qc2m-7q49) — Spring Framework denial of service via unbounded list growth in data binding

Severity: HIGH

Affected dependencies:
  - org.springframework:spring-beans:5.3.31 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

### CVE-2026-59313: Spring MVC functional Server-Sent Events stream corruption
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2026-59313](https://github.com/advisories/GHSA-cqhh-73qg-8434) — Spring MVC functional Server-Sent Events stream corruption

Severity: CRITICAL

Affected dependencies:
  - org.springframework:spring-webmvc:5.3.31 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

### CVE-2026-59414: Spring Boot request matchers may allow authorization bypass through trailing-slash path normalization
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:96

[CVE-2026-59414](https://github.com/advisories/GHSA-qrf8-rpgm-gx6r) — Spring Boot request matchers may allow authorization bypass through trailing-slash path normalization

Severity: CRITICAL

Affected dependencies:
  - org.springframework.boot:spring-boot-autoconfigure:2.7.18 (transitive via org.springframework.boot:spring-boot-devtools, dependency tree rooted at pom.xml:96)

### CVE-2026-65182: Apache Tomcat has an Improper Access Control, Incorrect Authorization vulnerability
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2026-65182](https://github.com/advisories/GHSA-gcx9-497g-6cp6) — Apache Tomcat has an Improper Access Control, Incorrect Authorization vulnerability

Severity: CRITICAL

Affected dependencies:
  - org.apache.tomcat.embed:tomcat-embed-core:9.0.83 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

### CVE-2026-65905: Apache Tomcat's DIGEST authenticator has an Authentication Bypass by Capture-replay vulnerability
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2026-65905](https://github.com/advisories/GHSA-9xv2-5v5q-p794) — Apache Tomcat's DIGEST authenticator has an Authentication Bypass by Capture-replay vulnerability

Severity: CRITICAL

Affected dependencies:
  - org.apache.tomcat.embed:tomcat-embed-core:9.0.83 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

### CVE-2026-68494: jackson-core: Async parser maxNumberLength bypass via chunked digit accumulation (incomplete fix for GHSA-72hv-8253-57qq)
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:76

[CVE-2026-68494](https://github.com/advisories/GHSA-r7wm-3cxj-wff9) — jackson-core: Async parser maxNumberLength bypass via chunked digit accumulation (incomplete fix for GHSA-72hv-8253-57qq)

Severity: HIGH

Affected dependencies:
  - com.fasterxml.jackson.core:jackson-core:2.13.5 (transitive via org.springframework.boot:spring-boot-starter-json, dependency tree rooted at pom.xml:76)

Recommended fix:
  - Upgrade com.fasterxml.jackson.core:jackson-core to 2.21.4 or later

### CVE-2026-68525: Apache Tomcat's FORM authentication process has an Incorrect Authorization vulnerability
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:32

[CVE-2026-68525](https://github.com/advisories/GHSA-h3x4-894j-xpx5) — Apache Tomcat's FORM authentication process has an Incorrect Authorization vulnerability

Severity: CRITICAL

Affected dependencies:
  - org.apache.tomcat.embed:tomcat-embed-core:9.0.83 (transitive via org.springframework.boot:spring-boot-starter-web, dependency tree rooted at pom.xml:32)

### CVE-2026-89425: jackson-core: UTF8DataInputJsonParser._reportInvalidToken() missing maxErrorTokenLength limit -> unbounded StringBuilder growth (DoS)
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:76

[CVE-2026-89425](https://github.com/advisories/GHSA-7hhh-6rmp-j9qf) — jackson-core: UTF8DataInputJsonParser._reportInvalidToken() missing maxErrorTokenLength limit -> unbounded StringBuilder growth (DoS)

Severity: HIGH

Affected dependencies:
  - com.fasterxml.jackson.core:jackson-core:2.13.5 (transitive via org.springframework.boot:spring-boot-starter-json, dependency tree rooted at pom.xml:76)

Recommended fix:
  - Upgrade com.fasterxml.jackson.core:jackson-core to 2.18.11 or later

### CVE-2026-91776: jackson-databind retains every unknown raw type ID 
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:76

[CVE-2026-91776](https://github.com/advisories/GHSA-wv8q-qhhj-9h54) — jackson-databind retains every unknown raw type ID 

Severity: HIGH

Affected dependencies:
  - com.fasterxml.jackson.core:jackson-databind:2.13.5 (transitive via org.springframework.boot:spring-boot-starter-json, dependency tree rooted at pom.xml:76)

Recommended fix:
  - Upgrade com.fasterxml.jackson.core:jackson-databind to 2.22.3 or later

### CVE-2026-91777: jackson-databind quadratic forward-reference completion 
- **Severity:** mandatory
- **Story Points:** 1
- **Files:** pom.xml:76

[CVE-2026-91777](https://github.com/advisories/GHSA-cxp5-3px4-pw24) — jackson-databind quadratic forward-reference completion 

Severity: HIGH

Affected dependencies:
  - com.fasterxml.jackson.core:jackson-databind:2.13.5 (transitive via org.springframework.boot:spring-boot-starter-json, dependency tree rooted at pom.xml:76)

Recommended fix:
  - Upgrade com.fasterxml.jackson.core:jackson-databind to 2.22.3 or later

## CWE Findings (Code-Level Vulnerabilities)

### CWE-477: Use of Obsolete Function
- **Category:** Code Quality
- **Severity:** optional
- **Story Points:** 1
- **Files:** src/main/java/com/photoalbum/config/SecurityConfig.java

SecurityConfig.securityFilterChain uses Spring Security's deprecated authorizeRequests() and antMatchers() APIs at lines 54-56 (Spring Security 5.7.11). These obsolete configuration methods are scheduled for removal in the next major version.

### CWE-606: Unchecked Input for Loop Condition
- **Category:** Code Quality
- **Severity:** potential
- **Story Points:** 3
- **Files:** src/main/java/com/photoalbum/controller/HomeController.java, src/main/resources/application.properties, src/main/resources/application-docker.properties

HomeController.uploadPhotos iterates over every MultipartFile supplied in the request at line 68 and performs upload plus a database lookup for each. The app.file-upload.max-files-per-upload setting is configured as 10 in application.properties:30 and application-docker.properties:22, but no code enforces it; the number of loop iterations is therefore controlled by the request part count.

### CWE-778: Insufficient Logging
- **Category:** Credentials & Secrets
- **Severity:** potential
- **Story Points:** 3
- **Files:** src/main/java/com/photoalbum/config/SecurityConfig.java

SecurityConfig.securityFilterChain enables HTTP Basic authentication at line 60 but does not configure authentication success/failure event logging or a security audit listener. The application logs photo upload and deletion outcomes, but security-sensitive authentication attempts are not explicitly recorded, leaving failed or suspicious login activity without an application audit trail.

### CWE-434: Unrestricted Upload of File with Dangerous Type
- **Category:** File & Path Security
- **Severity:** mandatory
- **Story Points:** 8
- **Files:** src/main/java/com/photoalbum/service/impl/PhotoServiceImpl.java

PhotoServiceImpl.uploadPhoto trusts the client-controlled MultipartFile.getContentType() at lines 87-91 to decide whether an upload is an allowed image. It does not verify the file signature or require successful image parsing: ImageIO reader absence or image parsing failures are tolerated (lines 135-159), after which the unvalidated bytes are persisted as a photo (lines 162-169). Arbitrary content can therefore be accepted while labeled as an allowed image type.
