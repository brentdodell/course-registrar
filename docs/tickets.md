# Course Registrar — Project Plan & Tickets

A small Spring Boot + Postgres + React app modeled on a university **course registration and community service** system: students, courses, sections, enrollment rules (capacity, prerequisites, schedule conflicts, waitlists), and community-service hour logging with approval.

**Stack:** Java 21 · Spring Boot 3.5 (upgraded to 4.x in ticket 19) · Gradle (Kotlin DSL) · PostgreSQL 16 (Docker Compose) · Spring Data JPA / Hibernate · Flyway · JUnit 5 · Mockito · Testcontainers · springdoc-openapi · Spring Security · React + TypeScript (Vite) · GitHub Actions CI

**Who writes what:** Ticket #1 (scaffold) is Claude-owned. Every other ticket is written by Brent; Claude explains, answers questions and reviews PRs.

**Résumé checkpoint:** When Milestone 2 is merged (through ticket 9), the project is ready to link on the Liberty application.

---

## Milestone 1 — Foundations

### 1. Project scaffold, local Postgres, and CI  `[claude-owned]` `[setup]`
**Blocked by:** none
**Goal:** An empty but runnable Spring Boot app so Brent starts on real work.
- Spring Boot 3 / Java 21 / Gradle Kotlin DSL, base package `edu.registrar`
- Dependencies: web, data-jpa, validation, actuator, postgresql, flyway, testcontainers, springdoc (security added later in ticket 16)
- `docker-compose.yml` for Postgres 16; `application.yml` with `dev` and `test` profiles
- Empty `db/migration` folder (Brent writes V1)
- GitHub Actions: build + test on PRs
- README with run instructions; `docs/rails-to-spring.md` cheat sheet started with a header and table only
**Done when:** `./gradlew bootRun` starts against local Postgres, `./gradlew test` passes, and CI is green.

### 2. First endpoint: `GET /api/ping` + first test  `[learning]`
**Blocked by:** 1
**Learn:** `@RestController`, `@GetMapping`, how a request flows through the app, `@WebMvcTest` + MockMvc
**Rails analogy:** a route + controller action + request spec
**Done when:** endpoint returns `{"status":"ok"}` and a MockMvc test covers it.

### 3. Student entity, migration, repository  `[domain]`
**Blocked by:** 1
**Learn:** `@Entity`, `@Id`/`@GeneratedValue`, Flyway `V1__create_students.sql`, `JpaRepository`, derived query methods (`findByEmail`)
**Rails analogy:** model + migration + ActiveRecord finders
**Fields:** id, studentNumber (unique), firstName, lastName, email (unique), createdAt
**Done when:** `@DataJpaTest` (with Testcontainers Postgres) saves and finds a student by email.

### 4. Student CRUD API with DTOs and validation  `[api]`
**Blocked by:** 3
**Learn:** constructor injection, a service layer, request/response DTOs (Java `record`s), `@Valid` + Bean Validation, `ResponseEntity`, status codes
**Rails analogy:** strong params + model validations + serializers
**Done when:** GET list/one, POST, PUT and DELETE `/api/students` work, invalid input returns 400, and controller tests cover the happy and failure paths.

### 5. Global error handling  `[api]`
**Blocked by:** 4
**Learn:** `@RestControllerAdvice`, custom exceptions (`NotFoundException`), RFC 7807 `ProblemDetail`
**Rails analogy:** `rescue_from` in ApplicationController
**Done when:** 404s, validation errors and business-rule errors all return consistent ProblemDetail JSON, with tests.

---

## Milestone 2 — Course Registration (résumé checkpoint)

### 6. Course and Section entities  `[domain]`
**Blocked by:** 3
**Learn:** `@ManyToOne` / `@OneToMany`, fetch types (LAZY vs EAGER), enums with `@Enumerated`, `LocalTime`/`DayOfWeek`
**Fields:** Course (code e.g. `CSIS 212`, title, credits); Section (course, term, sectionNumber, capacity, days, startTime, endTime, instructor)
**Done when:** migration plus repository tests for both entities.

### 7. Course and Section API with pagination and filtering  `[api]`
**Blocked by:** 5, 6
**Learn:** `Pageable` / `Page<T>`, `@RequestParam`, filtering by term and course code, avoiding entity leakage through DTOs
**Rails analogy:** scopes + kaminari/pagy
**Done when:** `GET /api/sections?term=2027SP&course=CSIS` is paginated and tested.

### 8. Enrollment: enroll and drop with capacity rule  `[domain]` `[core]`
**Blocked by:** 4, 7
**Learn:** `@Transactional`, putting business rules in a service, a unique constraint on (student, section), translating exceptions
**Rails analogy:** a service object wrapped in `ActiveRecord::Base.transaction`
**Done when:** `POST /api/enrollments` and `DELETE /api/enrollments/{id}` work, a full section is rejected with 409, double enrollment is rejected, and Mockito unit tests cover `EnrollmentService`.

### 9. Schedule conflict detection  `[domain]`
**Blocked by:** 8
**Learn:** domain logic in plain Java, writing a well-tested pure method, parameterized tests (`@ParameterizedTest`)
**Done when:** enrolling in a section whose days and times overlap an existing enrollment in the same term is rejected, with edge cases tested (back-to-back classes, different days).

---

## Milestone 3 — Deeper Rules

### 10. Prerequisites  `[domain]`
**Blocked by:** 8
**Learn:** self-referential `@ManyToMany` with a join table, and completed-course history (enrollment status COMPLETED with a grade)
**Done when:** enrollment is blocked when prerequisites aren't completed, and the error lists the missing courses.

### 11. Waitlist with auto-promotion  `[domain]` `[concurrency]`
**Blocked by:** 8
**Learn:** `@Version` optimistic locking, what happens when two students take the last seat at once, ordering a waitlist
**Done when:** a full section offers the waitlist, a drop promotes the next student in the same transaction, and an integration test simulates the race.

### 12. Integration test suite with Testcontainers  `[testing]`
**Blocked by:** 9
**Learn:** `@SpringBootTest`, a shared container base class, test data builders, the difference between slice tests and full-context tests
**Done when:** one end-to-end test covers create student → create section → enroll → conflict → drop.

---

## Milestone 4 — Community Service

### 13. Service hour logging with approval workflow  `[domain]`
**Blocked by:** 5, 4
**Learn:** state transitions (SUBMITTED → APPROVED / REJECTED) and guarding illegal transitions
**Fields:** student, organization, date, hours (`BigDecimal`), description, status, reviewedBy, reviewedAt
**Done when:** students can submit, an admin can approve or reject with a reason, and illegal transitions return 409.

### 14. Student summary endpoint (and fixing N+1)  `[performance]`
**Blocked by:** 8, 13
**Learn:** JPQL, `@Query`, interface/record projections, `JOIN FETCH` / `@EntityGraph`, turning on SQL logging to *see* N+1
**Rails analogy:** `includes` / bullet gem
**Done when:** `GET /api/students/{id}/summary` returns current enrollments, credits this term and approved service hours, and the query count is verified small.

---

## Milestone 5 — Polish & Front End

### 15. OpenAPI documentation  `[api]`
**Blocked by:** 7
**Learn:** springdoc annotations, generating a TypeScript client from the spec (optional)
**Done when:** Swagger UI at `/swagger-ui.html` documents every endpoint with examples.

### 16. Security: roles for STUDENT and ADMIN  `[security]`
**Blocked by:** 8, 13
**Learn:** a `SecurityFilterChain` bean, HTTP Basic or form login with in-memory users, `@PreAuthorize`, testing with `@WithMockUser`
**Rails analogy:** Devise + Pundit
**Done when:** students can enroll only themselves, only admins approve service hours, and security tests prove it.

### 17. React + TypeScript: course search and enroll page  `[frontend]`
**Blocked by:** 15, 8
**Learn:** Vite + React + TS, typed API calls, CORS config in Spring, handling ProblemDetail errors in the UI
**Done when:** a student can search sections, enroll, and see conflict or capacity errors displayed clearly.

### 18. README, architecture notes, and demo  `[docs]`
**Blocked by:** 12, 14, 16, 17
**Done when:** the README explains the domain, the architecture (controller → service → repository) and key decisions, and links the Rails→Spring cheat sheet. A short demo GIF or screenshots are included. Ready to show a hiring manager.

### 19. Upgrade to the current Spring Boot release  `[setup]` `[learning]`
**Blocked by:** 2, 10, 11, 18 (everything else)
**Goal:** Move from Spring Boot 3.5 to the current 4.x release once the rest of the project is complete and well tested. The test suite is your safety net.
**Learn:** reading the Boot 4.0 migration guide; what changed (Spring Framework 7, Jackson 3, modularized starters, test-annotation changes); `spring-boot-properties-migrator`; OpenRewrite recipes (optional); upgrading the Gradle wrapper
**Rails analogy:** a Rails major-version upgrade: the upgrade guide, `rails app:update`, and fixing deprecations until the suite is green
**Done when:** the app builds on the latest Boot 4.x, `./gradlew test` and CI are green with no deprecation warnings, and `docs/upgrade-notes.md` lists what broke and how you fixed it.
