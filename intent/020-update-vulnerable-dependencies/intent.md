# Intent: Update vulnerable dependencies on Spring Boot 4.1.2
Author: claude[bot]

## Problem
The latest Snyk Open Source scan of `main` ([run](https://github.com/matthew-js-porter/spring-petclinic-ai-native/actions/runs/50776117619)) reports 29 high and critical vulnerabilities in dependencies that `pom.xml` gets through the Spring Boot 4.1.2 parent. SonarQube Cloud ([dashboard](https://sonarcloud.io/project/overview?id=matthew-js-porter_spring-petclinic-ai-native)) reports no issues or hotspots. All 29 findings come from one cause: the managed dependency set is behind the current patch releases. Snyk's own fix advice is to move to Spring Boot 4.1.3 or 4.1.4 (4.1.4 covers every finding with a fix).

All of these libraries are on the runtime path of the web application (embedded Tomcat, Spring MVC, Thymeleaf, Jackson), so the findings are reachable in principle. Whether each is exploitable depends on how the app uses the library, and that has not been assessed.

| Package (version in use) | Snyk rules | Severity | Fixed in |
|---|---|---|---|
| `org.apache.tomcat.embed:tomcat-embed-core` 11.0.27 | SNYK-JAVA-ORGAPACHETOMCATEMBED-24634290, -24634302, -24634305, -24634308, -24634329, -24634333, -24634345, -24634347, -24634349, -24634364, -24634369, -24634371, -24634375, -24634379, -24634383 (CVE-2026-121649, -135902, -116830, -136450, -118233, -118436, -118580, -135103, -132614, -133868, -137599, -137918, -137115, -138046, -95517) | 2 critical (CVSS 9.1 and 9.3), 13 high | 11.0.30 |
| `org.apache.tomcat.embed:tomcat-embed-websocket` 11.0.27 | SNYK-JAVA-ORGAPACHETOMCATEMBED-24634321 (CVE-2026-116600) | high | 11.0.29 |
| `org.springframework:spring-core` 7.0.10 | SNYK-JAVA-ORGSPRINGFRAMEWORK-22727152, -24583436, -24583723 (CVE-2026-59418, -59495, -59496) | high | 7.0.12 |
| `org.springframework:spring-beans` 7.0.10 | SNYK-JAVA-ORGSPRINGFRAMEWORK-22727191 (CVE-2026-59374) | high | 7.0.11 |
| `org.springframework:spring-web` 7.0.10 | SNYK-JAVA-ORGSPRINGFRAMEWORK-22727208, -24583437 (CVE-2026-59419, -59495) | high | 7.0.12 |
| `org.springframework:spring-webmvc` 7.0.10 | SNYK-JAVA-ORGSPRINGFRAMEWORK-24583710 (CVE-2026-59451) | high | 7.0.12 |
| `org.springframework:spring-context` 7.0.10 | SNYK-JAVA-ORGSPRINGFRAMEWORK-24583715 (CVE-2026-123897) | high | 7.0.11 |
| `org.springframework.boot:spring-boot-actuator` 4.1.2 | SNYK-JAVA-ORGSPRINGFRAMEWORKBOOT-22729051 (CVE-2026-59409, insecure temporary file) | high | 4.1.3 |
| `org.thymeleaf:thymeleaf` and `thymeleaf-spring6` 3.1.5.RELEASE | SNYK-JAVA-ORGTHYMELEAF-22958502, -22958500 (CVE-2026-136410, expression language injection) | critical (CVSS 9.5) | 3.1.6.RELEASE |
| `tools.jackson.core:jackson-databind` 3.1.7 | SNYK-JAVA-TOOLSJACKSONCORE-21761838 (CVE-2026-110879, deserialization of untrusted data), SNYK-JAVA-TOOLSJACKSONCORE-24426172 (CVE-2026-142546, algorithmic complexity) | critical (CVSS 9.3), high | 3.1.10 |

Everyone running or deploying the application is affected. The CI Snyk scan is set to fail on `high` and above, so this also keeps that gate failing.

## Proposed outcome
- A Snyk Open Source scan of `main` reports none of the findings above: every package is at or above the fixed version in the table.
- The build and all tests still pass, and the pages (vets, owners, pets, visits, error page) still render and work as before.
- Any version override added to reach a fixed version is listed with its reason, and can be removed once Spring Boot manages that version (see intent 014).

Out of scope: new features, changes to the actuator surface, and findings in other tools.

## Affected users and systems
`pom.xml` (the Spring Boot parent version and any overrides), the runtime classpath of the application, `snyk.yml` results. Application behaviour is not expected to change.

## Constraints
- Prefer versions managed by Spring Boot; a non-Boot version is allowed only with a stated reason (CLAUDE.md).
- Jackson 3.1.10 is newer than what Spring Boot 4.1.4 may manage, which may need an override. Its fix is not in Snyk's suggested Boot upgrade.
- The change goes through the normal PR and `build`, Snyk and Sonar checks. Config stays YAML only.

## Open questions
- Does the latest Spring Boot patch release manage every fixed version above, especially Jackson 3.1.10? (maintainers)
- Does an open Renovate `spring-boot` PR (intent 014) already cover this? If so, should the work be to merge that PR? (maintainers)
- Is CVE-2026-59409 reachable, given that only `health` is exposed by the actuator? This affects priority, not whether to upgrade. (maintainers)
