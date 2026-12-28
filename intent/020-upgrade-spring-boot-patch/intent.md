# Intent: Move off vulnerable Spring Boot 4.1.2 dependencies
Author: claude[bot]

## Problem
The Snyk Open Source scan of `main` ([run](https://github.com/matthew-js-porter/spring-petclinic-ai-native/actions/runs/52279323077)) reports 29 findings at high or critical severity, all in dependencies that come in through the Spring Boot 4.1.2 parent in `pom.xml` (line 1 in the SARIF). The scan fails on `high` and above, so this keeps the Snyk check red. The application is a web app with Thymeleaf pages and the health actuator, so the embedded Tomcat, Spring MVC, Thymeleaf and Jackson are all reachable at runtime.

Findings, by package (Snyk rule IDs `SNYK-JAVA-…`, CVE as listed by Snyk):

- `tomcat-embed-core@11.0.27`, 15 findings, Snyk suggests Boot 4.1.4: critical `ORGAPACHETOMCATEMBED-24634302` (CVE-2026-135902) and `-24634383` (CVE-2026-95517); high `-24634290` (CVE-2026-121649), `-24634305` (CVE-2026-116830), `-24634308` (CVE-2026-136450), `-24634329` (CVE-2026-118233), `-24634333` (CVE-2026-118436), `-24634345` (CVE-2026-118580), `-24634347` (CVE-2026-135103), `-24634349` (CVE-2026-132614), `-24634364` (CVE-2026-133868), `-24634369` (CVE-2026-137599), `-24634371` (CVE-2026-137918), `-24634375` (CVE-2026-137115), `-24634379` (CVE-2026-138046).
- `tomcat-embed-websocket@11.0.27`, high, `ORGAPACHETOMCATEMBED-24634321` (CVE-2026-116600), Boot 4.1.4.
- Spring Framework 7.0.10, all high: `spring-core` `ORGSPRINGFRAMEWORK-22727152` (CVE-2026-59418), `-24583436` (CVE-2026-59495), `-24583723` (CVE-2026-59496); `spring-beans` `-22727191` (CVE-2026-59374); `spring-web` `-22727208` (CVE-2026-59419), `-24583437` (CVE-2026-59495); `spring-webmvc` `-24583710` (CVE-2026-59451); `spring-context` `-24583715` (CVE-2026-123897). Snyk suggests Boot 4.1.3 or 4.1.4.
- `spring-boot-actuator@4.1.2`, high, `ORGSPRINGFRAMEWORKBOOT-22729051` (CVE-2026-59409), Boot 4.1.3.
- `thymeleaf@3.1.5.RELEASE` and `thymeleaf-spring6@3.1.5.RELEASE`, critical, `ORGTHYMELEAF-22958502` and `-22958500` (CVE-2026-136410), Boot 4.1.3.
- `jackson-databind@3.1.7` (`tools.jackson.core`): critical `TOOLSJACKSONCORE-21761838` (CVE-2026-110879, Boot 4.1.3); high `-24426172` (CVE-2026-142546, no fix version given by Snyk).

All of them share one root cause: the project is on an old Boot patch release whose managed dependencies are affected. Snyk's suggested upgrades point at the Boot 4.1.x patch line (4.1.3 and 4.1.4).

## Proposed outcome
- The Snyk Open Source scan of `main` reports no high or critical findings for the packages above, and the `snyk.yml` check passes.
- `./mvnw clean verify` still passes and the app still starts, with `/actuator/health` returning UP.
- Any finding Boot's patch line does not fix (for example the Jackson high finding with no suggested fix) is called out with the reason rather than silently left.

Out of scope: moving to a different Boot minor or major line, and adding dependencies outside Boot's management.

## Affected users and systems
- Everyone who runs or deploys the application: embedded Tomcat, Spring MVC, Thymeleaf rendering, Actuator, JSON handling.
- `pom.xml` (Spring Boot parent version), and CI (`build.yml`, `snyk.yml`).

## Constraints
- Favour dependency versions that Spring Boot manages; avoid version overrides unless a spec states a reason.
- Renovate normally proposes Boot upgrades in its grouped `spring-boot` PR; this intent covers whatever is still needed if that PR is not merged or does not clear the findings.
- Keep Java 27 and the existing architecture rules green.

## Open questions
- Does the highest 4.1.x patch release clear all 29 findings, including `SNYK-JAVA-TOOLSJACKSONCORE-24426172`, which has no suggested fix? (Owner: whoever picks up the spec.)
- Is an open Renovate `spring-boot` PR already pending, making this a review-and-merge rather than a code change? (Owner: maintainer.)
