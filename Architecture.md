
### Category Overview
- **System Architecture** 
  Monolithic Architecture, Microservices Architecture, Layered Architecture

- **API**  
  Contract Design, Versioning, Error Handling Standards, Backward Compatibility, Pagination, [REST](Pattern-REST), GraphQL, API Gateway Pattern, [Backend-for-Frontend](Pattern-BFF), Event-driven APIs (Pub/Sub)

- **Data**  
  Caching Strategies, Transactions & Consistency

- **Reliability**  
  [Retries](Pattern-Retries), [Circuit Breakers](Pattern-Circuit-Breakers), [Timeouts](Pattern-Timeouts), [Health Actuator](Pattern-Health-Actuator),[Liveness & Readiness Probes](Pattern-Liveness-Readiness-Probes), [Dead Letter Queue (DLQ)](Pattern-DLQ), graceful degradation

- **Scalability**  
  Async processing, Auto-Scaling Policies, load distribution, sharding strategies

- **Security**  
  Authentication, Authorization, Secrets Management, Token Mgmt, [Secure Service-to-Service Communication](Pattern-Inter-Process-Communication)

- **Deployment**  
  Release strategies,[Shared-Deployment Monorepo](Pattern-Shared-Deployment-Monorepo) [Monorepo Deployment](Pattern-Monorepo-Deployment),  [Multi-Deployment per Repo](Pattern-Multi-Deployment-Per-Repo), [Service Template](Pattern-Service-Template), [Feature Flags](Pattern-Feature-Flags), Configuration Management, Rollback Strategies, environment promotion

- **Observability**
  Logging, Metrics, Tracing, Alert

- **Decision Records (ADRs)**  
  Architectural decisions and the reasoning behind them

---

## 📄 Pattern Documentation Standard

Every architecture pattern follows the same structure to ensure consistency and usefulness.

### Pattern Template

```markdown
# Pattern Name

## Intent
What problem does this pattern solve?

## Context
When and where this problem occurs.

## Problem
What goes wrong if this pattern is not applied?

## Solution
High-level explanation of how the pattern works.

## Diagram
Simple architecture or sequence diagram.

## Trade-offs
Benefits and costs of the approach.

## When to Use
Clear signals this pattern is appropriate.

## When NOT to Use
Scenarios where this pattern causes harm.

## Implementation Notes
Practical guidance and framework-specific considerations.

## Example
Real-world usage or simplified walkthrough.

## Related Patterns
Links to complementary or alternative patterns.
