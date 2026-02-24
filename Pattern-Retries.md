# Pattern Name: Retries Logic

## 🏷️ Category
Reliability / Resilience / Error Handling

## 🎯 Intent
- Ensure transient failures (network issues, temporary service unavailability, rate limits) do not cause requests or jobs to fail permanently.
- Improve system reliability and robustness without adding unnecessary complexity.

## 📖 Motivation / Problem
- Services sometimes fail due to **temporary, recoverable errors**.
- Without retries, these transient issues propagate to users or downstream systems.
- Blind retries without limits can overload services (retry storms).

## 🧩 Applicability
- Network calls (HTTP, gRPC)
- Database queries with transient errors
- Message processing in queues (SQS, Kafka, RabbitMQ)
- Any operation that may fail temporarily and is **idempotent**

## 📍 Known Usage
- retail-bff
- loyalty-service
.. more

## 💡 Solution
- Retry failed operations automatically using a **controlled backoff strategy**.
- Limit retries with **max attempts** and/or **timeouts**.
- Optionally add **jitter** to avoid retry spikes.

**Implementation Steps:**
1. Detect transient failures.
2. Configure retry policy (max attempts, delay, exponential backoff).
3. Log and monitor retries.
4. Fail gracefully if max attempts exceeded.

### Example (TypeScript / NestJS)
```ts
import { Injectable, HttpService } from '@nestjs/common';
import { retry, catchError } from 'rxjs/operators';
import { throwError } from 'rxjs';

@Injectable()
export class ApiService {
  constructor(private readonly http: HttpService) {}

  getData(url: string) {
    return this.http.get(url).pipe(
      retry({ count: 3, delay: 1000 }), // Retry 3 times with 1s delay
      catchError(err => throwError(() => err))
    );
  }
}



