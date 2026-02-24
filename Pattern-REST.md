# Pattern REST API

**Pattern Name:** REST (Representational State Transfer)


## 🏷️ Category
**Architecture → API**


## 🎯 Intent
Provide a **stateless, resource-oriented API** over HTTP using standard semantics to enable **simple, scalable, and loosely coupled communication** between services and clients.

## 📖 Motivation / Problem
Distributed systems need a consistent way to expose functionality across teams, services, and external consumers.

Without a clear REST pattern:
- APIs become inconsistent
- Clients are tightly coupled to implementations
- Versioning and evolution become difficult
- Error handling and observability vary across services

## 🧩 Applicability
Use this pattern when:
- Exposing HTTP-based APIs
- Supporting multiple clients (web, mobile, partners)
- Performing CRUD-style operations
- You need strong tooling and ecosystem support
- APIs must be documented and discoverable

Avoid this pattern when:
- Ultra-low latency is required (consider gRPC)
- Streaming or real-time bidirectional communication is needed
- APIs are extremely chatty

## 📍 Known Usage
- Public-facing APIs
- Internal service-to-service APIs
- Platform-managed REST endpoints

Examples:
- Profile Service
- Loyalty Service
- Retail BFF

## 💡 Solution
Design APIs around **resources**, identified by URLs, and manipulate them using **standard HTTP methods**.

Key principles:
- Resource-based URLs (nouns, not verbs)
- HTTP verbs express intent
- Stateless requests
- Standard HTTP status codes
- Explicit request and response contracts
- Backward-compatible evolution

## Example (NestJS / Node.js)

### Controller
```ts
@Controller('orders')
export class OrdersController {
  constructor(private readonly ordersService: OrdersService) {}

  @Get(':id')
  getOrder(@Param('id') id: string) {
    return this.ordersService.getById(id);
  }

  @Post()
  createOrder(@Body() dto: CreateOrderDto) {
    return this.ordersService.create(dto);
  }
}
