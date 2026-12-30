# Spring Boot Build Notes

Abhay Amoli’s Spring Boot learning log, from the first Java endpoint to testing, persistence, and production trade-offs.

- [Abhay Amoli on LinkedIn](https://www.linkedin.com/in/abhay-amoli/)
- [Spring practice repository](https://github.com/AbhayAmoli/Spring)

## Daily tracker

| Day | Topic | Exercise | LinkedIn |
| --- | --- | --- | --- |
| 1 · Dec 10, 2026 | Spring Boot basics | Compare application startup with and without the Spring Web starter. | [Published post and learner notes](https://www.linkedin.com/feed/update/urn:li:activity:7536848479260721152/) |
| 2 · Dec 11, 2026 | Spring MVC request flow | Rename `/hello` to `/greeting` and test both routes. | [Published post and learner notes](https://www.linkedin.com/feed/update/urn:li:activity:7536973036919496706/) |
| 3 · Dec 12, 2026 | Three-layer Spring Boot REST API | Send a valid task title and a blank title. Check which request reaches the service and repository. | [Published post and learner notes](https://www.linkedin.com/feed/update/urn:li:activity:7537563497963077632/) |
| 4 · Dec 13, 2026 | PostgreSQL and JPA transactions | Force the history insert to fail and check whether the task rolls back. | [Published post and learner notes](https://www.linkedin.com/feed/update/urn:li:activity:7537888481159720961/) |
| 5 · Dec 14, 2026 | Spring Security and task ownership | Compare the same PATCH as an anonymous caller, a non-owner, and the owner. | [Published post and learner notes](https://www.linkedin.com/feed/update/urn:li:activity:7538243279688089600/) |
| 6 · Dec 19, 2026 | Testing the Task API | Compare unit, MockMvc, and PostgreSQL integration tests. | [Published post and learner notes](https://www.linkedin.com/feed/update/urn:li:activity:7540067912435515392/) |
| 7 · Dec 19, 2026 | Kafka events | Restart a consumer and inspect offsets. | [Published post and learner notes](https://www.linkedin.com/feed/update/urn:li:activity:7540068001996533760/) |
| 8 · Dec 19, 2026 | Kafka reliability and the outbox | Verify deduplication and dead-letter handling. | [Published post and learner notes](https://www.linkedin.com/feed/update/urn:li:activity:7540068084976459776/) |
| 9 · Dec 19, 2026 | Redis cache-aside | Verify eviction after a task update. | [Published post and learner notes](https://www.linkedin.com/feed/update/urn:li:activity:7540068191235125248/) |
| 10 · Dec 19, 2026 | Docker Compose and observability | Compare metrics, request logs, and health. | [Published post and learner notes](https://www.linkedin.com/feed/update/urn:li:activity:7540068241617104896/) |
| 11 · Dec 20, 2026 | Optimistic locking in JPA | Load one task in two transactions and check which edit survives. | [Published post and learner notes](https://www.linkedin.com/feed/update/urn:li:activity:7540436137128148992/) |
| 12 · Dec 21, 2026 | JPA N+1 queries and DTO projections | Seed 20 tasks in distinct projects and compare SQL query counts before and after the projection. | [Published post and learner notes](https://www.linkedin.com/feed/update/urn:li:activity:7540816073500295170/) |
| 13 · Dec 22, 2026 | Idempotent task creation | Submit identical concurrent requests and verify both return one task ID. | [Published post and learner notes](https://www.linkedin.com/feed/update/urn:li:activity:7541155584398544896/) |
| 14 · Dec 23, 2026 | Retrying PostgreSQL transactions | Run two updates with one sprint slot left and verify exactly one task moves. | [Published post and learner notes](https://www.linkedin.com/feed/update/urn:li:activity:7541514278407876608/) |
| 15 · Dec 24, 2026 | Cursor pagination in Spring Data JPA | Insert a newer task between page requests and compare returned IDs with offset and cursor pagination. | [Published post and learner notes](https://www.linkedin.com/posts/abhay-amoli_java-springboot-springdatajpa-ugcPost-7541861522273325056-lnkY/) |
| 16 · Dec 26, 2026 | PostgreSQL composite indexes and query plans | Compare the execution plan, sort step, and buffer reads before and after adding a composite index to the task feed. | [Published post and learner notes](https://www.linkedin.com/feed/update/urn:li:activity:7542652065928458240/) |
| 17 · Dec 27, 2026 | Staged schema migrations with Flyway | Run two app versions against one database, backfill due dates, then verify the NOT NULL constraint. | [Published post and learner notes](https://www.linkedin.com/feed/update/urn:li:activity:7543013632453001216/) |
| 18 · Dec 29, 2026 | Kubernetes liveness and readiness | Delay readiness during a local rollout and log which Task API version answers GET /tasks. | [Published post and learner notes](https://www.linkedin.com/feed/update/urn:li:activity:7543693050728955904/) |
| 19 · Dec 29, 2026 | Graceful shutdown in Spring Boot | Start a slow GET /tasks, stop the app, and check whether the request finishes within the shutdown window. | [Published post and learner notes](https://www.linkedin.com/feed/update/urn:li:activity:7543693205494513664/) |
| 20 · Dec 30, 2026 | Timeouts by layer | Compare two HTTP client read timeouts against a delayed downstream response. | [Published post and learner notes](https://www.linkedin.com/feed/update/urn:li:activity:7543858423982080000/) |

The series follows a daily cadence. Each entry can link to its published post and any related practice commit.
