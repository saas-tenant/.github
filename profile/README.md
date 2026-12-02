# SaaS Tenant Platform

**A multi-tenant SaaS platform built to explore modern backend engineering, distributed systems, authentication, and cloud-native infrastructure.**

[![Next.js](https://img.shields.io/badge/Next.js-Framework-black?logo=next.js)](https://nextjs.org/)
[![NestJS](https://img.shields.io/badge/NestJS-Backend-red?logo=nestjs)](https://nestjs.com/)
[![Go](https://img.shields.io/badge/Go-Backend-00ADD8?logo=go)](https://go.dev/)
[![Python](https://img.shields.io/badge/Python-Workers-3776AB?logo=python)](https://www.python.org/)
[![Docker](https://img.shields.io/badge/Docker-Containerization-2496ED?logo=docker)](https://www.docker.com/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestration-326CE5?logo=kubernetes)](https://kubernetes.io/)

## Overview

SaaS Tenant is a portfolio project focused on designing and building a multi-tenant SaaS architecture from the ground up.

The platform follows a service-oriented architecture, separating authentication, business logic, frontend applications, and asynchronous background processing into independent repositories.

The goal is to build a realistic foundation for a workspace and project management application while gaining practical experience with technologies and concepts commonly used in production systems.

Rather than focusing only on application features, this project explores the engineering challenges behind a SaaS platform: tenant isolation, service-to-service authentication, distributed messaging, caching, object storage, authorization, observability, and container orchestration.

## Architecture

The platform consists of five independent repositories:

| Repository | Responsibility | Main technologies |
|---|---|---|
| [saas-front-app](https://github.com/saas-tenant/saas-front-app) | Frontend application | Next.js, TypeScript |
| [auth-service](https://github.com/saas-tenant/auth-service) | Authentication and tenant management | NestJS, Prisma, ZITADEL |
| [project-service](https://github.com/saas-tenant/project-service) | Core business API | Go, Gin, PostgreSQL |
| [worker-service](https://github.com/saas-tenant/worker-service) | Background processing | Python, Django, RabbitMQ |
| [infrastructure](https://github.com/saas-tenant/infrastructure) | Local infrastructure and deployment | Docker, Kubernetes, Makefile |

### High-level architecture

```mermaid
flowchart TB
    User[User / Browser]

    Frontend[Next.js Frontend]
    Auth[NestJS Auth Service]
    Identity[ZITADEL Identity Provider]
    Go[Go Project Service]

    DB[(PostgreSQL)]
    Redis[(Redis)]
    RabbitMQ[(RabbitMQ)]
    MinIO[(MinIO Object Storage)]

    Worker[Django Worker Service]
    FGA[OpenFGA Authorization]
    Monitoring[Prometheus / Grafana]

    User --> Frontend
    Frontend --> Auth
    Auth <--> Identity

    Frontend -->|Authenticated API requests| Go
    Auth -->|Internal JWT| Go

    Go --> DB
    Go --> Redis
    Go --> RabbitMQ
    Go --> MinIO

    RabbitMQ --> Worker
    Go -.-> FGA
    Go -.-> Monitoring
    Auth -.-> Monitoring
    Worker -.-> Monitoring
```

## Technology Stack

### Frontend
- Next.js App Router
- TypeScript
- Auth.js
- TanStack Query
- Modern component-based architecture

### Authentication and Backend
- NestJS
- Go with Gin
- Python with Django
- Prisma ORM
- REST APIs
- JWT and RS256 service-to-service authentication

### Data and Messaging
- PostgreSQL
- Redis
- RabbitMQ
- MinIO (S3-compatible object storage)

### Identity and Authorization
- ZITADEL for identity management
- OpenFGA for fine-grained authorization

### Infrastructure and Observability
- Docker
- Kubernetes (k3d)
- Prometheus
- Grafana
- Makefile-based development workflows

## Engineering Progress

The project is being developed incrementally, with each milestone introducing a practical engineering concept.

### 1. Multi-tenant Authentication

**Implemented**

- Integrated ZITADEL as the identity provider.
- Integrated Auth.js with the Next.js frontend.
- Built a NestJS authentication service.
- Designed tenant and membership models.
- Implemented tenant-aware authentication.
- Established server-side and browser-side authenticated API requests.
- Implemented internal RS256 JWT generation for service-to-service communication.

### 2. Go Project Service

**Implemented**

- Built an independent REST API using Go and Gin.
- Integrated PostgreSQL for project persistence.
- Implemented project creation and listing.
- Added tenant-aware data access.
- Implemented JWT middleware to validate internal service tokens.
- Propagated authenticated user and tenant context into the Go service.

### 3. Redis Caching

**Implemented**

- Integrated Redis with the Go service.
- Added tenant-scoped project caching.
- Implemented cache invalidation after project creation.
- Verified database fallback and cache-hit behavior.

### 4. RabbitMQ Event-Driven Communication

**Implemented**

- Created a topic-based event exchange.
- Implemented event publishing from the Go service.
- Enabled publisher confirmations.
- Built a Django consumer using RabbitMQ.
- Implemented message acknowledgment.
- Configured retry handling, dead-letter exchanges, and a dead-letter queue.

### 5. MinIO File Storage

**Implemented**

- Integrated MinIO using its Go SDK.
- Created tenant-scoped object storage paths.
- Implemented file upload, download, and listing endpoints.
- Added a Next.js API proxy for authenticated file operations.
- Enforced tenant isolation through verified JWT context.

**Next improvements:** PostgreSQL file metadata, pagination, file validation, project attachments, and deletion workflows.

## Current Development Roadmap

The platform is actively evolving. Planned engineering milestones include:

- [ ] Complete file metadata management in PostgreSQL.
- [ ] Expand project management with tasks, assignments, and comments.
- [ ] Integrate OpenFGA for fine-grained resource permissions.
- [ ] Expand Django background processing and file-processing workflows.
- [ ] Implement transactional outbox and idempotent event consumers.
- [ ] Add application metrics, structured logging, and distributed tracing.
- [ ] Improve Kubernetes deployment, health checks, and resource management.
- [ ] Build CI/CD pipelines and automated integration tests.
- [ ] Prepare a production-style deployment and technical documentation.

## Repository Links

| Repository | Description |
|---|---|
| [Frontend Application](https://github.com/saas-tenant/saas-front-app) | Next.js frontend |
| [Authentication Service](https://github.com/saas-tenant/auth-service) | Multi-tenant authentication |
| [Project Service](https://github.com/saas-tenant/project-service) | Go-based business API |
| [Worker Service](https://github.com/saas-tenant/worker-service) | Django background worker |
| [Infrastructure](https://github.com/saas-tenant/infrastructure) | Infrastructure and deployment configuration |

## Project Philosophy

This project is also a practical engineering learning journey.

My background is in frontend development, with professional experience building applications using React, Next.js, and Angular. Through this project, I am expanding my engineering experience into backend development, distributed systems, and infrastructure.

I chose different technologies for different responsibilities to understand their strengths and how independent services communicate and operate together.

The focus is on understanding the underlying engineering principles, implementing them incrementally, and documenting the decisions and trade-offs along the way.

**The objective is not simply to build another CRUD application, but to understand how to design, develop, and operate a modern multi-tenant SaaS platform.**
