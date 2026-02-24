# Pattern Backend-for-Frontend (BFF)

**Pattern Name:** Backend-for-Frontend (BFF)

## 🏷️ Category
**Architecture → API**

## 🎯 Intent
Provide a **client-specific backend** that tailors APIs, data aggregation, and performance optimizations for a **specific frontend or consumer**.

The BFF pattern reduces frontend complexity while avoiding overloading shared backend services with client-specific concerns.

## 📖 Motivation / Problem
Modern systems often serve multiple clients (web, mobile, partner APIs) with different requirements.

Without a BFF:
- Frontends must orchestrate multiple backend calls
- APIs become overly generic or overly complex
- Backend services leak client-specific logic
- Performance suffers due to over-fetching or chatty APIs

## 🧩 Applicability
Use this pattern when:
- Multiple frontends have different data needs
- Aggregation or orchestration is required
- Frontends should remain thin
- You want to isolate frontend-specific logic

Avoid this pattern when:
- There is only a single consumer
- Backends already provide perfectly shaped APIs
- Operational overhead is a concern

## 📍 Known Usage
- Web applications
- Mobile applications
- Partner-facing APIs

## 💡 Solution
Introduce a **dedicated backend per frontend** that:
- Aggregates data from multiple services
- Adapts response shapes to client needs
- Handles authentication, caching, and error mapping
- Shields frontend clients from backend changes

Each BFF exposes APIs **designed specifically for its client**.

## Example (NestJS / Node.js)

### BFF Controller
```ts
@Controller('dashboard')
export class DashboardController {
  constructor(
    private readonly ordersService: OrdersService,
    private readonly usersService: UsersService,
  ) {}

  @Get()
  async getDashboard() {
    const [orders, user] = await Promise.all([
      this.ordersService.getRecentOrders(),
      this.usersService.getCurrentUser(),
    ]);

    return {
      user,
      orders,
    };
  }
}
