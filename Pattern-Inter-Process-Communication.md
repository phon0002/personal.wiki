# Pattern Secure Service-to-Service Communication

**Pattern Name:** Secure Service-to-Service Communication

## 🏷️ Category
**Architecture → Security**

## 🎯 Intent
Ensure that services communicate securely over **internal URLs defined in configuration YAML files**, by authenticating service identities, authorizing access, and encrypting traffic.

This pattern makes internal service dependencies **explicit, configurable, and secure**.

## 📖 Motivation / Problem
Internal services communicate via internal URLs that are:
- Defined in `config.yaml` / `application.yaml`
- Environment-specific (dev, staging, prod)
- Loaded at runtime

Risks:
- Implicit trust in internal URLs
- Hardcoded or duplicated service endpoints
- Environment drift
- Accidental exposure of internal topology

This pattern ensures internal URLs remain **config-driven but security-enforced**.

## 🧩 Applicability
Use this pattern when:
- Internal service URLs are stored in YAML config files
- Multiple environments exist
- Services communicate over private networks
- URLs differ per environment
- You want centralized control of service endpoints

## 📍 Known Usage
- REST API → internal service calls 
- BFF → backend services 
- Cron jobs using internal endpoints
- Workers reading endpoints from config

## 💡 Solution
### 1. Configuration-Driven Internal URLs
Define internal service endpoints in YAML configuration:

```yaml
services:
  orders:
    baseUrl: https://orders.internal
  payments:
    baseUrl: http://payments.default.svc.cluster.local
