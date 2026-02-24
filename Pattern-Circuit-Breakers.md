# Pattern Name: Circuit Breaker

## 🏷️ Category
Reliability / Resilience / Fault Tolerance

## 🎯 Intent
- Prevent a system from repeatedly trying to invoke a failing service or operation.
- Fail fast to reduce cascading failures and allow downstream services to recover.

## 📖 Motivation / Problem
- In distributed systems, a failing service can cause **cascading failures** in dependent services.
- Repeated requests to an unhealthy service waste resources and increase latency.
- There needs to be a mechanism to **detect failures and stop further calls temporarily**.

## 🧩 Applicability
- Remote API calls (HTTP, gRPC)
- Database or cache operations that may fail intermittently
- Message processing pipelines
- Any operation where repeated failures could **affect system stability**

## 💡 Solution
- Monitor the success/failure rate of an operation.
- Define thresholds to **trip the circuit** (open state) after consecutive failures.
- When the circuit is open, requests **fail immediately** without invoking the service.
- After a timeout, allow a limited number of **trial requests** (half-open) to test recovery.
- Close the circuit if service recovers, otherwise remain open.

### States
1. **Closed** – Requests flow normally.
2. **Open** – Requests fail fast; service is considered unhealthy.
3. **Half-Open** – Limited trial requests to check if service has recovered.

### Example (TypeScript / NestJS)
```ts
import { Injectable } from '@nestjs/common';
import CircuitBreaker from 'opossum';
import axios from 'axios';

@Injectable()
export class ApiService {
  private breaker: CircuitBreaker;

  constructor() {
    this.breaker = new CircuitBreaker(
      async (url: string) => axios.get(url),
      {
        timeout: 3000,
        errorThresholdPercentage: 50,
        resetTimeout: 10000,
      },
    );

    this.breaker.fallback(() => ({ message: 'Service unavailable, please try later.' }));
  }

  getData(url: string) {
    return this.breaker.fire(url);
  }
}
