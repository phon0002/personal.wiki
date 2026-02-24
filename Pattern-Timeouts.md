# Pattern Name: Timeout

## 🏷️ Category
Reliability / Resilience / Fault Tolerance

## 🎯 Intent
- Limit the maximum time an operation can take to complete.
- Prevent requests or processes from hanging indefinitely and affecting system responsiveness.

## 📖 Motivation / Problem
- Some services or operations may **hang or take too long** due to network issues, resource contention, or downstream failures.
- Without timeouts, hung operations can **consume resources**, block other processes, and degrade system stability.

## 🧩 Applicability
- Remote API calls (HTTP, gRPC)
- Database or cache queries
- Message processing pipelines
- Any operation where **delayed responses can impact system health**

## 💡 Solution
- Set a **maximum duration** for an operation.
- If the operation exceeds the timeout, **fail fast** and optionally trigger retries or fallbacks.
- Combine with **circuit breakers** to protect the system from repeated slow responses.

### Example (TypeScript / NestJS)
```ts
import { Injectable, HttpService, HttpException } from '@nestjs/common';
import { timeout, catchError } from 'rxjs/operators';
import { throwError } from 'rxjs';

@Injectable()
export class ApiService {
  constructor(private readonly http: HttpService) {}

  getData(url: string) {
    return this.http.get(url).pipe(
      timeout(3000), // 3 seconds timeout
      catchError(err => throwError(() => new HttpException('Request timed out', 504)))
    );
  }
}
