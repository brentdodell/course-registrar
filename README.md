# Course Registrar

A Spring Boot + PostgreSQL + React app modeled on a university course registration and community-service system: students, courses, sections, enrollment rules (capacity, prerequisites, schedule conflicts, waitlists) and service-hour approval.

Built ticket by ticket; see [`docs/tickets.md`](docs/tickets.md) and the [issues](../../issues).

**Stack:** Java 21 · Spring Boot 3.5 · Gradle (Kotlin DSL) · PostgreSQL 16 · Spring Data JPA · Flyway · JUnit 5 · Testcontainers · springdoc-openapi

## Prerequisites

- JDK 21 (for example `brew install --cask temurin@21`, SDKMAN or mise)
- Docker (Docker Desktop, OrbStack or Colima), used by both Docker Compose and the tests

You don't need Gradle installed; use the `./gradlew` wrapper.

## Run it

```bash
docker compose up -d     # start Postgres 16 on localhost:5432
./gradlew bootRun        # start the app on http://localhost:8080 (dev profile)
```

Then check:

- Health: <http://localhost:8080/actuator/health>
- API docs: <http://localhost:8080/swagger-ui.html>

Stop Postgres with `docker compose down`. Add `-v` to delete its data too.

If port 5432 or 8080 is taken, override them:

```bash
DB_PORT=5433 docker compose up -d
DB_PORT=5433 SERVER_PORT=8081 ./gradlew bootRun
```

## Test it

```bash
./gradlew test
```

Tests run under the `test` profile and start their own throwaway Postgres container with Testcontainers, so they don't touch your dev database. Docker must be running.

## Layout

| Path | Purpose |
|---|---|
| `build.gradle.kts` | Dependencies and build tasks |
| `src/main/java/edu/registrar/` | Application code |
| `src/main/resources/application.yml` | Config, with `dev` and `test` profiles |
| `src/main/resources/db/migration/` | Flyway migrations (`V1__...sql`) |
| `src/test/java/edu/registrar/` | Tests |
| `docker-compose.yml` | Local Postgres |
| `.github/workflows/ci.yml` | CI: build and test on every PR |
| `docs/rails-to-spring.md` | Rails → Spring cheat sheet |
