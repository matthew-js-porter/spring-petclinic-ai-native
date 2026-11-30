# Intent: Patch vulnerable Spring Boot dependencies
Author: claude[bot]

## Problem
The latest Snyk Open Source scan of `main` reports seven high and critical vulnerabilities in the dependencies pulled in by Spring Boot 4.1.2 (`pom.xml`). The application serves Thymeleaf pages and a form-driven web UI, so the web, templating and JSON libraries are on the request path. Snyk run: https://github.com/matthew-js-porter/spring-petclinic-ai-native/actions/runs/46423209948

Findings (all Snyk Open Source, file `pom.xml`):

| Rule ID | Severity | Package | Title |
| --- | --- | --- | --- |
| SNYK-JAVA-ORGTHYMELEAF-22958500 | Critical | `org.thymeleaf:thymeleaf-spring6@3.1.5.RELEASE` | Expression Language Injection |
| SNYK-JAVA-ORGTHYMELEAF-22958502 | Critical | `org.thymeleaf:thymeleaf@3.1.5.RELEASE` | Expression Language Injection |
| SNYK-JAVA-TOOLSJACKSONCORE-21761838 | Critical | `tools.jackson.core:jackson-databind@3.1.7` | Deserialization of Untrusted Data |
| SNYK-JAVA-ORGSPRINGFRAMEWORK-22727152 | High | `org.springframework:spring-core@7.0.10` | Improper Cleanup on Thrown Exception |
| SNYK-JAVA-ORGSPRINGFRAMEWORK-22727191 | High | `org.springframework:spring-beans@7.0.10` | Incorrect Behavior Order: Validate Before Canonicalize |
| SNYK-JAVA-ORGSPRINGFRAMEWORK-22727208 | High | `org.springframework:spring-web@7.0.10` | Allocation of Resources Without Limits or Throttling |
| SNYK-JAVA-ORGSPRINGFRAMEWORKBOOT-22729051 | High | `org.springframework.boot:spring-boot-actuator@4.1.2` | Insecure Temporary File |

Snyk's suggested remediation for every finding is the Spring Boot 4.1.3 version of the starter that brings the package in. They share one root cause: the Boot version in use.

## Proposed outcome
- The next Snyk Open Source scan of `main` no longer reports these seven findings.
- The vulnerable packages resolve to patched versions managed by Spring Boot, with no non-Boot overrides added.
- The build (`./mvnw clean verify`, including the architecture rules) passes and user-visible behaviour does not change.
- Out of scope: new features, and changes to the dependency update automation.

## Affected users and systems
- All users of the web UI (Thymeleaf rendering, request handling, JSON handling).
- Operators of the actuator `health` endpoint.
- `pom.xml` (Spring Boot parent version) and the Snyk workflow (`snyk.yml`), which fails on `high` and above.

## Constraints
- Favour dependencies whose versions Spring Boot manages; a non-Boot version override needs a stated reason.
- Config stays YAML only; the actuator surface stays minimal.
- The change goes through a branch and PR like any other.

## Open questions
- Is a pending Renovate `spring-boot` group PR already carrying this upgrade, in which case the work is merging it? (owner: maintainer)
- Are any of the findings not exploitable in this application, and should they be recorded as ignored in Snyk with a reason if a patched version is not yet available? (owner: maintainer)
