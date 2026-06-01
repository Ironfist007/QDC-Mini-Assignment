# QDC Mini Assignment Answers

## 1.

The current backend keeps orders in the `ORDERS` array inside `OrdersService`, which is fine for a small assignment but would not work for a production QDC system with thousands of orders and concurrent users. I would move persistence behind a repository or data-access layer backed by a database, keep `OrdersService` focused on business operations, and add pagination, filtering, transactions, and indexes around common POS workflows such as open orders, ready garments, customer lookup, and delivery queues.

I would also separate domain rules from transport concerns. For example, garment status transitions should be validated in service methods instead of letting controllers or clients mutate arbitrary fields. This would make it easier to add audit trails, staff permissions, billing side effects, and integrations without turning the service into a collection of direct array operations.

## 2.

`GET /api/orders/:id` currently returns either an `Order` or `{ error: string }`. That is simple to read, but it makes the response type ambiguous and still returns a successful HTTP status unless the controller explicitly changes it. A client must inspect the body to know whether the request failed, which becomes brittle as the API grows.

In a real NestJS API, I would return normal `Order` responses for success and throw `NotFoundException` for missing orders so the server responds with a proper `404` and a consistent error shape. I would also define DTOs for responses and errors, keep status codes meaningful, and avoid mixing success and error objects in the same TypeScript return type.

## 3.

`App.tsx` currently fetches `http://localhost:3001/api/orders` directly inside `useEffect`, which is acceptable for one request but will become hard to maintain with filters, pagination, retries, and multiple dashboard widgets. I would introduce a small API client module for order endpoints and a custom hook such as `useOrders` to own loading, error, and refresh behavior.

For a larger dashboard, I would split stateful data fetching from presentational components. `App.tsx` could coordinate page-level state like filters, while components such as `OrdersList` would only render data passed through props. Shared types should live in a dedicated file instead of being defined inside `App.tsx` once more screens need the same `Order` and `Garment` shapes.

## 4.

The current `Order` and `Garment` types capture only an id, customer name, creation time, description, and status. Real laundry operations would need customer contact details, due dates, pickup or delivery preferences, store/location, staff assignment, pricing, payment status, discounts, taxes, notes, and a status history for auditability.

At the garment level, QDC would likely need garment category, fabric, color, brand, barcode/tag number, cleaning instructions, damage notes, photos, service type, promised date, and per-garment pricing. I would also model workflows beyond a single status field, because billing, delivery, prepaid packages, refunds, rework, lost garments, and partial pickup can all progress differently within the same order.

## 5.

AI-generated code can look plausible while hiding missing edge cases, weak type boundaries, inconsistent API semantics, or frontend states that only fail under real data. In this codebase, risks include the in-memory service being treated like production-ready persistence, the mixed success/error response shape, hard-coded API URLs, and UI behavior that assumes every order always has garments.

Before shipping, I would review generated code against the domain requirements, run TypeScript builds, manually exercise API endpoints, and test empty, not-found, and filtered states. I would also look for places where code duplicates types across frontend and backend, lacks validation, or skips obvious operational concerns such as logging, authorization, and audit trails.

## 6.

For near real-time garment updates, the simplest first step would be periodic polling of `GET /api/orders` or a future status-focused endpoint. Polling is easy to implement and works with the current REST architecture, but it adds unnecessary traffic and can feel delayed if staff need instant updates.

If the dashboard needs faster updates, I would consider Server-Sent Events for one-way server-to-client status notifications or WebSockets if the UI also needs richer two-way collaboration. The tradeoffs are complexity, connection management, reconnect behavior, authorization, and scaling across multiple backend instances. I would still keep REST endpoints as the source of truth and use real-time events as a way to notify the frontend when it should update its local view.
