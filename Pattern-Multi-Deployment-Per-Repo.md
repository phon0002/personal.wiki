# Multi-Deployment per Repo

## Intent
Enable a single source repository to produce and manage multiple independent deployments (e.g., dev, staging, prod, regions, tenants, or service variants) without duplicating codebases.

## Context
This problem occurs in:

- Platform engineering environments  
- Microservices architectures  
- Multi-tenant systems  
- Region-specific deployments  
- Services requiring blue/green or canary releases  
- Organizations scaling across environments  

Teams want one codebase but multiple deployment targets with controlled configuration differences.

## Problem
If this pattern is not applied:

- Teams duplicate repositories per environment
- Configuration drift increases
- Deployment logic becomes inconsistent
- CI/CD pipelines become fragmented
- Version control across environments becomes difficult
- Operational complexity grows

This leads to higher maintenance cost and deployment risk.

## Solution
Maintain a single repository that supports multiple deployments through:

- Environment-specific configuration
- Parameterized CI/CD pipelines
- Deployment overlays (e.g., Helm values, Kustomize)
- Infrastructure-as-Code separation
- Feature flags for runtime variability

Each deployment target uses the same application artifact but different configuration and infrastructure parameters.

Core principle:

> **One codebase, many deployment contexts.**

## Diagram

### High-Level Architecture

```
                ┌────────────────────┐
                │   Single Repository │
                │  (Service Source)   │
                └─────────┬──────────┘
                          │
                   CI/CD Pipeline
                          │
        ┌─────────────────┼─────────────────┐
        │                 │                 │
   Deployment A      Deployment B      Deployment C
   (dev)             (staging)         (prod)
        │                 │                 │
  Config A           Config B          Config C
```

## Trade-offs

### Benefits

- Single source of truth
- Reduced code duplication
- Consistent build artifacts
- Easier version tracking
- Simplified governance
- Faster rollout across environments

### Costs

- Increased pipeline complexity
- Strong configuration discipline required
- Risk of misconfiguration between environments
- More sophisticated CI/CD setup needed

## When to Use

- You deploy the same service to multiple environments
- You support multi-region or multi-tenant setups
- You use Kubernetes with Helm/Kustomize overlays
- You want consistent artifact promotion across environments
- You follow GitOps or trunk-based development

Clear signal:

> Same service, different runtime contexts.

## When NOT to Use

- Environments require significantly different codebases
- Services have diverged domain logic
- Different compliance requirements require code isolation
- Teams operate independently with separate release cadences
- Monorepo governance is weak

Avoid if configuration differences start driving code divergence.

## Implementation Notes

### Repository Structure Example

```
service-repo/
├── src/
├── Dockerfile
├── helm/
│   ├── base/
│   ├── dev/
│   ├── staging/
│   └── prod/
├── .github/workflows/
└── README.md
```

### Key Practices

- Use environment-specific config files:
  - `application-dev.yml`
  - `application-staging.yml`
  - `application-prod.yml`

- Parameterize CI/CD pipelines:
  - Use environment inputs
  - Use deployment matrices

- Promote artifacts (do not rebuild per environment)

- Store secrets outside the repository (Vault, cloud secret manager)

- Use feature flags for runtime behavior differences

### Kubernetes Strategy

- Helm values per environment
- Kustomize overlays
- Separate namespaces per environment
- RBAC isolation enforced

## Example

A Spring Boot service is deployed to:

- Dev (single replica, debug logging)
- Staging (2 replicas, production-like config)
- Prod (auto-scaling, strict rate limits)

The CI pipeline:

1. Builds once
2. Pushes Docker image
3. Deploys using environment-specific Helm values

Same artifact, different configuration:

```
helm upgrade service ./helm \
  -f values-dev.yaml
```

```
helm upgrade service ./helm \
  -f values-prod.yaml
```

## Related Patterns

- GitOps
- Infrastructure as Code
- Configuration as Code
- Feature Flag Pattern
- Blue-Green Deployment
- Canary Deployment
- Monorepo Strategy
- Environment Overlay Pattern