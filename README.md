# Reactive Microservice Template (single module)

> **A starting point for a reactive Spring Boot service:** Java 21, WebFlux, hexagonal packages checked by ArchUnit, JWT security by role, and a CI that publishes coverage and SonarCloud results as badges.

[![CI](https://github.com/marcoslozina/java-springboot-reactive-hexagonal-monomodule-template/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/marcoslozina/java-springboot-reactive-hexagonal-monomodule-template/actions/workflows/ci.yml)
![Coverage](https://img.shields.io/endpoint?url=https://marcoslozina.github.io/java-springboot-reactive-hexagonal-monomodule-template/coverage.json&cacheSeconds=30)
[![Quality Gate](https://sonarcloud.io/api/project_badges/measure?project=marcoslozina_java-springboot-reactive-hexagonal-monomodule-template&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=marcoslozina_java-springboot-reactive-hexagonal-monomodule-template)
![Vulnerabilities](https://img.shields.io/endpoint?url=https://marcoslozina.github.io/java-springboot-reactive-hexagonal-monomodule-template/security.json&cacheSeconds=60)
[![Release](https://img.shields.io/github/release/marcoslozina/java-springboot-reactive-hexagonal-monomodule-template.svg?label=release)](https://github.com/marcoslozina/java-springboot-reactive-hexagonal-monomodule-template/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

![Java 21](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5-6DB33F?logo=springboot&logoColor=white)
![WebFlux](https://img.shields.io/badge/WebFlux-reactive-6DB33F)
![Gradle](https://img.shields.io/badge/Gradle-Kotlin%20DSL-02303A?logo=gradle&logoColor=white)
![ArchUnit](https://img.shields.io/badge/ArchUnit-architecture%20tests-blue)
![SonarCloud](https://img.shields.io/badge/SonarCloud-F3702A?logo=sonarcloud&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

### At a glance

| | |
|---|---|
| **Runtime** | Java 21, Spring Boot 3.5, WebFlux (non-blocking) |
| **Architecture** | Hexagonal packages: `domain`, `adapters/in/rest`, `config`; the dependency rules are ArchUnit tests |
| **Security** | OAuth2 resource server (JWT). `/public/**` is open, `/secure/**` needs `ROLE_USER`, `/admin/**` needs `ROLE_ADMIN`. The `local` profile opens everything for development |
| **Operations** | Actuator `health` and `metrics`, Prometheus via Micrometer, JSON logs with Logstash Logback, OpenAPI UI |
| **Quality** | JaCoCo coverage, Checkstyle, SonarCloud quality gate, coverage and vulnerability badges published to GitHub Pages |
| **Releases** | Release Please (semantic versions and `CHANGELOG.md`); Dependabot weekly |

## Quick start

Needs JDK 21. The Gradle wrapper downloads Gradle itself.

```bash
git clone https://github.com/marcoslozina/java-springboot-reactive-hexagonal-monomodule-template && cd java-springboot-reactive-hexagonal-monomodule-template
./gradlew test                                          # unit, architecture and security tests
SPRING_PROFILES_ACTIVE=local ./gradlew bootRun          # http://localhost:8081
curl -s localhost:8081/public/hello
```

OpenAPI UI: http://localhost:8081/swagger-ui.html. Outside the `local` profile, `/secure/hello` and `/admin/hello` need a JWT with the right role.

To start your own service from it, follow [`INIT_TEMPLATE.md`](INIT_TEMPLATE.md).

## Project layout

```text
src/main/java/com/company/project/templateservice/
├── Application.java
├── adapters/in/rest/      # PublicController, SecureController, AdminController
├── config/                # SecurityConfig (JWT + roles), LocalSecurityConfig (profile "local")
└── domain/                # business logic, no framework dependencies
src/test/java/.../
├── architecture/          # HexagonalArchitectureTest (ArchUnit)
├── controller/            # WebFlux controller tests per role
├── config/ integration/   # security configuration and end-to-end security tests
```

Profiles: `local`, `dev`, `uat`, `prod` (`src/main/resources/config/`).

## CI/CD

| Workflow | What it does |
|---|---|
| `ci.yml` | `./gradlew clean build jacocoTestReport`, SonarCloud analysis, then publishes `coverage.json` and `security.json` to `gh-pages` for the badges |
| `release-please.yml` | Opens release PRs from conventional commits and tags releases |
| `upload-jar.yml` | Attaches the built JAR to a release |
| Dependabot | Weekly updates for Gradle and GitHub Actions |

A local OWASP Dependency-Check scan is available with `./run-dependency-check.sh`.

## Tech stack

| Area | Tools |
|---|---|
| Language and runtime | Java 21, Spring Boot 3.5, Spring WebFlux |
| Security | Spring Security, OAuth2 resource server (JWT) |
| API docs | springdoc-openapi (WebFlux UI) |
| Observability | Spring Boot Actuator, Micrometer + Prometheus, Logstash Logback encoder |
| Build | Gradle (Kotlin DSL, `buildSrc` for versions) |
| Tests and quality | JUnit 5, ArchUnit, JaCoCo, Checkstyle, SonarCloud |
| Delivery | GitHub Actions, Release Please, Dependabot, Docker Compose, Argo CD manifests (`argocd/`) |

## Support

If this template or the book was useful to you, you can support it:
[Buy Me a Coffee](https://buymeacoffee.com/codefuel) · [PayPal](https://www.paypal.com/donate/?hosted_button_id=4TYGJ5S8CLX8J)

## Security

Report vulnerabilities through [GitHub Security Advisories](https://github.com/marcoslozina/java-springboot-reactive-hexagonal-monomodule-template/security/advisories/new).

## License

MIT. See [LICENSE](LICENSE).
