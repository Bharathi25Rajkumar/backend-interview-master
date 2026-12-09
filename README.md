
# Backend Engineering Interview—Master Plan

This is a real-world, step-by-step learning environment for backend engineering.
Goal: Learn the full lifecycle of building a production-grade, multi-tenant e-commerce system.
Practices include documentation-first approach, Jira task planning, feature-by-feature development, and rigorous testing.


**Current Phase: Setup documentation repository (no code yet).**

## Phase Goals

1. Build a shared repository for all planning docs (requirements, architecture, API, infrastructure).
2. Learn how to produce, version, and own professional documentation.
3. Turn docs into Jira epic/story/task items.
4. Then start feature-by-feature development based on clear units of work.
5. Adhere to small, one-commit-at-a-time principle.
6. Call out essential trade-offs (big-tech style), and external systems together.

## Documentation Habits

- docs/requirements.md → Updated daily (record what we understand, assumptions).
- docs/architecture.md → System design, you add per iteration.
- docs/api-specs.md → OpenAPI style, per-file API design.
- docs/infrastructure.md → Kubernetes manifests, configs, environment strat.
- docs/design-decisions.md → Every important decision (e.g., choose Kafka now).
- docs/dev-log.md → Day-by-day notes for you to review.
  
Every doc is versioned via git (main branch) and each commit message clearly states the scope/focus.

## Tech Stack (Learning & Exploring)

- Backend: Java 21, Spring Boot 4.1.1, Spring Cloud Gateway, Spring Data JPA
- Databases: PostgreSQL (relational), MongoDB (logs/events), Redis (caching)
- Messaging: Kafka (events), RabbitMQ (fallback/retry)
- Observability: ELK/OpenSearch, Prometheus, Grafana, Kibana/Zipkin/Jaeger
- Cloud & Containers: AWS (primary), Docker, Kubernetes (stateful sets for Kafka partitions; PostgreSQL primary/replica optionally)
- IaC: CDK preferred; Terraform as fallback
- Build: Maven (choose M or Gradle after I guide you on pros/cons)
- Verification: JUnit5, integration tests with TestContainers, checkstyle/spotless/eslint
- Style: Lombok optional; immutables where appropriate; structured JSON logs; MDC for correlation
- Security: OAuth2 (Authorization Code + PKCE), JWT tokens stored in HttpOnly cookies; idempotency for external APIs; static secrets via vault; tenant isolation; risk contexts for audits

## Milestones (Overview)

1) Foundation & Planning Library (Weeks 1–2)
   - Repo structure, docs-first practice, Jira basics, versioned docs, central repo for docs.
2) Core Domain Design  
   - E-Contextual: multi-tenant product catalog, orders, inventory, and payment flows with rigorous isolation and no-code-library bias.
3) Persistence & Observability Surface  
   - SQL entities, migrations, log level policies, granular dashboards per-tenant, end-to-end tracing.
4) Resilience & Observability Patterns  
   - Retry, timeout, circuit breaker, bulkhead, rate-limiting, idempotency, accounting for hidden data (consent/gameplay), joins on content, complex queries and N+1.
5) Inter-Service Patterns  
   - Event-driven choreography, explicit ex. Bloom filters for oversized gen-summing, outbox-pattern placeholders, saga orchestration, reprocessing logic, phase-out strategy for Kinesis.
6) Production-Grade Deployment  
   - Blue/green, rollbacks, rollback/training templates, regular disaster recovery plan updates, double-boundary patterns, storage strategy, measured debouncing (MMAPs) (only when needed).
7) Performance & Evolution  
   - Partition strategies, use of Redis Cuckoo filters/count-min sketches vs Bloom; operational vs analytical stacks; graph visualization (optional).
8) Cloud & External Systems  
   - CDK-friendly modules, provider abstraction; decode privates to compute pools; testability; avoid duplicate implementation costs.
9) Advanced Testing & Scaling  
   - Performance regression testing, tool integration, automated testing, scale-out; maintain fixed metric elasticity.
10) Final Polish & Interview Coach  
    - Microspecifics for each domain, functional suitability vs transactional overhead; tuning focus; practical advice for next roles (senior-level expectations).

## Commit Policy

- Commit messages: `"[docs] Create requirements.md"`  
- Keep each commit focused (single doc or small set).
