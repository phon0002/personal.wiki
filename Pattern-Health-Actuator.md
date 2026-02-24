# Pattern Name: Health Actuator

## 🏷️ Category
Observability / Reliability / Monitoring

## 🎯 Intent
- Expose the **health and status of an application or service** in a standardized way.
- Allow monitoring systems and platform teams to detect issues early and react proactively.

## 📖 Motivation / Problem
- Without a standardized health check endpoint, it is difficult to know if a service is **up, degraded, or failing**.
- Unmonitored services can lead to **downtime, delayed responses, and cascading failures**.
- Automated systems (load balancers, orchestrators) require **health indicators** to make decisions.

## 🧩 Applicability
- Microservices architectures
- Platform services managed in Kubernetes or cloud environments
- Any system where **observability and uptime** are critical
- Integration with monitoring tools (Datadog, Prometheus, ELK)

## 💡 Solution
- Expose a **/health or /actuator/health endpoint** in the service.
- Report key system checks such as:
  - Application status
  - Database connectivity
  - Cache availability
  - External API dependencies
- Return a **structured response** (e.g., JSON) indicating **UP, DOWN, or DEGRADED**.
- Optionally, include **custom health indicators**.

### Example (NestJS / Node.js)
```ts
import { Controller, Get } from '@nestjs/common';

@Controller('health')
export class HealthController {
  @Get()
  check() {
    return {
      status: 'UP',
      database: 'UP',
      cache: 'UP',
    };
  }
}

