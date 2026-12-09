
# Requirements — Backend Application

## 1. Overview

Build a production-grade multi-tenant e-commerce backend with all backend engineering fundamentals demonstrated end-to-end.

- Use Java 21, Spring Boot 4.1.1, Spring Cloud, and Kafka as the underpinning event system. 
- Support multiple architectures: monolith and microservices learning tracks building from scratch.  
- Production-like quality gate.
- Theme: Learning-first yet engineering-tier code and docs.

## 2. Objectives

- Move from knowledge to hands-on with clear phases: docs → tasks → implementation → testing → deployment.
- Develop everyday incremental, one-file-at-a-time practice.
- Understand daily trade-offs: small component design vs. big monolith.

## 3. Constraints

- Two months, ~6 hours/day, practical for interview prep.
- No external code-writers; you write everything.
- Limited resources: minimal external dependencies; prefer open-source.

## 4. High-Level Scope

- Multi-tenant e-commerce component with orders, inventory, payment, and notifications.
- Event-driven, using Kafka (and optionally RabbitMQ as fallback).
- Observability logs, metrics, tracing.
- Production patterns: resilience, idempotency, retry, timeout, bulkhead, circuit breaker, rate limiting, pagination, sorting.
- Multipliers: multi-threading, concurrency, Virtual Threads, CompletableFuture, ExecutorService.
- Database: PostgreSQL (relational), MongoDB (logs/events), and Redis (caching).
- Cloud containers: Docker, Kubernetes.
- Events: core topics for order lifecycle, inventory changes, payments, notifications.
- Resilience patterns: outbox (even if not required for this initial flow, we include it as a learning demonstrated).
- Non-functional focus: audit, tracking, observability, health, aliveness.

## 5. Prerequisites

Before starting implementation tasks, establish:
- Technical pattern foundation (MV, tuning, Tart, gateways, feature toggles).
- Deployment approach (blue/green rollbacks, disaster recovery), tracking requirements.
- Security basics (auth and creation).
- Teams: Ops, Security, QA, etc.
- Milestones: narrow + lean (narrow is better).

## 6. Deliverables

- Production code each with a gradable test for success.
- Clear docs, Jira tasks, API specifications, and QA acceptance criteria.

> Note: This is high-level and will be refined daily by small commits. It’s intentionally shallow because we will deepen each piece as it becomes relevant during implementation.
