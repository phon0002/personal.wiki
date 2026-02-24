# Microservice Template

## Overview

Standardized template for building production-ready microservices.
Ensures consistency in architecture, security, observability, and deployment across the platform.

---

## Service Metadata

| Field | Value |
|-------|-------|
| Service Name |  |
| Repository |  |
| Owner |  |
| Domain |  |
| Bounded Context |  |
| Tier (Critical / Core / Supporting) |  |
| SLA |  |
| Data Classification |  |
| API Version | v1 |

---

## Architecture Principles

- Single Responsibility (one bounded context per service)
- Database per service
- API-first design
- Stateless service instances
- Observable by default
- Secure by default

---

## High-Level Architecture

```
Client
  ↓
API Gateway
  ↓
Microservice
  ├── Controller Layer
  ├── Service Layer
  ├── Repository Layer
  └── Database (owned)
  ↓
Event Broker (Kafka/SNS/SQS)
```

---

## Responsibilities

- Expose REST or gRPC endpoints
- Enforce authentication & authorization
- Implement domain logic
- Own and manage its data store
- Publish and/or consume domain events
- Emit logs, metrics, and traces

---

## Project Structure

```
microservice-name/
├── src/
│   ├── main/
│   │   ├── java/com/company/service/
│   │   │   ├── controller/
│   │   │   ├── service/
│   │   │   ├── repository/
│   │   │   ├── domain/
│   │   │   ├── config/
│   │   │   └── exception/
│   │   └── resources/
│   │       ├── application.yml
│   │       └── logback.xml
│   └── test/
├── Dockerfile
├── pom.xml / build.gradle
├── helm/
├── k8s/
└── README.md
```

---

## Technology Stack (Recommended)

- **Language:** Java
- **Framework:** Spring Boot
- **Build Tool:** Maven or Gradle
- **Database:** PostgreSQL / MongoDB
- **Messaging:** Kafka / SNS / SQS
- **Containerization:** Docker
- **Orchestration:** Kubernetes
- **CI/CD:** GitHub Actions / Jenkins

---

## API Standards

- RESTful naming conventions
- Versioned endpoints (`/api/v1/...`)
- OpenAPI documentation auto-generated
- Consistent error response format:

```json
{
  "timestamp": "",
  "status": 400,
  "error": "Bad Request",
  "message": "Validation failed",
  "path": "/api/v1/resource"
}
```

---

## Security Standards

- OAuth2 / OIDC authentication
- Role-based access control (RBAC)
- TLS enforced
- Input validation required
- No secrets stored in code
- Dependency vulnerability scanning required

---

## Configuration Management

- Environment-specific configuration (`application-{env}.yml`)
- Secrets managed externally (Vault / Cloud Secret Manager)
- Feature flags supported
- Config separated from code

---

## Observability

### Logging

- Structured JSON logging
- Correlation ID propagation
- No sensitive data in logs

### Metrics

- Prometheus-compatible metrics
- Custom business metrics
- JVM metrics enabled

### Tracing

- Distributed tracing enabled
- Trace ID propagation across services

---

## CI/CD Requirements

- Build on every pull request
- Minimum 80% unit test coverage
- Static code analysis enabled
- Security scanning (SAST + dependency scanning)
- Container image scanning
- Artifact promotion (build once, deploy many)

---

## Deployment Standards

- Stateless service
- Horizontal scaling supported
- Resource limits defined
- Liveness and readiness probes configured

Health endpoints:

```
/actuator/health
/actuator/metrics
```

---

## Data Ownership Rules

- Database per service
- No cross-service database joins
- Communication via APIs or events only
- Data access only through repository layer

---

## Eventing Standards

- Publish domain events after state changes
- Idempotent event consumers
- Dead-letter queue configured
- Schema versioning enforced

---

## Testing Strategy

- Unit tests
- Integration tests
- Contract tests
- API tests
- Load testing (for critical services)

---

## Operational Readiness Checklist

Before Production:

- [ ] SLA defined  
- [ ] Monitoring alerts configured  
- [ ] Dashboards created  
- [ ] Runbook documented  
- [ ] Secrets rotated  
- [ ] Security review completed  
- [ ] Performance testing completed  
- [ ] Backup and recovery validated  

---

## Versioning Policy

- Semantic Versioning (`MAJOR.MINOR.PATCH`)
- Major version required for breaking changes
- Deprecation must be documented
- Backward compatibility maintained during transitions

---

## Service Creation Workflow

1. Create repository from microservice template
2. Rename service and package structure
3. Configure database and environment
4. Implement domain logic
5. Add tests
6. Open pull request
7. CI validation passes
8. Deploy to development
9. Validate logs, metrics, tracing
10. Promote to production

---

## Governance Rules

- No shared databases
- No business logic in controllers
- No environment-specific logic in code
- Configuration-driven behavior
- All external calls must include timeouts and retries

---

## Related Templates

- Service Template
- API Template
- Event Consumer Template
- Batch Job Template
- Worker Template
- Shared Library Template