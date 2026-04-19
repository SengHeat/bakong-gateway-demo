# khqr-lab

A Spring Boot sandbox for integrating with the **Bakong** payment gateway (KHQR + Deep link) using PostgreSQL. Built as a learning / test integration — not production-ready out of the box, but structured like a real project so you can grow it into one.

Supports USD and KHR, webhook callbacks, and a polling fallback for when webhooks fail.

---

## Features

- Create orders and generate KHQR codes on demand
- Support for both KHQR (scan) and Deep link (Bakong app) payment methods
- Multi-currency: USD and KHR
- Webhook handler with signature verification and idempotency
- Polling fallback job for payments stuck in `PENDING`
- "One QR = one scan" enforcement via status + expiry
- Full audit trail of every request/response to Bakong in `payment_gateway_transactions`
- Flyway-managed schema migrations

---

## Tech stack

| Layer        | Choice                            |
|--------------|-----------------------------------|
| Language     | Java 21                           |
| Framework    | Spring Boot 3.3.x                 |
| Database     | PostgreSQL 16                     |
| Migrations   | Flyway                            |
| HTTP client  | Spring WebClient (reactive)       |
| Build        | Maven                             |
| Boilerplate  | Lombok                            |

---

## Prerequisites

- JDK 21+
- Maven 3.9+
- Docker & Docker Compose (for the local Postgres)
- A Bakong developer account (for the bearer token) — the app also runs against a mock gateway without one

---

## Quick start

```bash
# 1. Clone
git clone https://github.com/your-org/khqr-lab.git
cd khqr-lab

# 2. Copy env template and fill in values
cp .env.example .env

# 3. Start Postgres
docker compose up -d

# 4. Run the app (Flyway migrates on boot)
./mvnw spring-boot:run
```

The app starts on `http://localhost:8080`.

---

## Environment variables

Set these in `.env` (see `.env.example`):

| Variable                  | Description                                          |
|---------------------------|------------------------------------------------------|
| `DB_USER`                 | Postgres username                                    |
| `DB_PASS`                 | Postgres password                                    |
| `BAKONG_TOKEN`            | Bearer token from the Bakong developer portal        |
| `BAKONG_MERCHANT_ID`      | Your merchant ID                                     |
| `BAKONG_MERCHANT_NAME`    | Merchant display name (shown in the payer's app)     |
| `BAKONG_WEBHOOK_SECRET`   | Shared secret for webhook signature verification     |

---

## Project structure

Organized by feature, not by layer — each package is self-contained.

```
src/main/java/com/khqrlab/
├── config/       Application and Bakong config
├── product/      Catalog (what you sell)
├── order/        An intent to buy (status: PENDING → PAID)
├── payment/      An attempt to collect payment (one order → many attempts)
├── gateway/      Everything Bakong-specific (client, webhook, raw transaction log)
├── scheduler/    Background polling job
└── common/       Shared exceptions and handlers
```

The `gateway/` package is isolated. To add a second gateway (Wing, ABA PayWay) later, add a sibling package — nothing else has to change.

---

## Database schema

Four tables, managed by Flyway (`src/main/resources/db/migration/`):

- **`products`** — catalog items with price and currency
- **`orders`** — customer intent to buy, with status and total amount
- **`payments`** — individual payment attempts, each with a unique `md5_hash`, QR string, and expiry
- **`payment_gateway_transactions`** — append-only log of every Bakong request/response (debugging + reconciliation)

Indexes on `payments.md5_hash` and `payments(status, expires_at)` are critical — the webhook handler and polling job hit them constantly.

---

## Payment flow

1. Customer picks a product → `POST /orders` creates an order (`PENDING`)
2. Customer clicks "Pay" → `POST /orders/{id}/pay` calls Bakong, generates a KHQR, saves a `payment` row, returns the QR string
3. Customer scans the QR in the Bakong app and approves
4. Bakong settles the transaction and fires a webhook to `/webhooks/bakong`
5. Webhook handler verifies the signature, looks up the payment by `md5_hash`, updates status to `PAID`, marks the order as `PAID`
6. If the webhook never arrives, the polling job picks it up within ~30 seconds via Bakong's `check_transaction_by_md5` endpoint

A QR can only be paid once — after `PAID` or `EXPIRED`, it won't be shown again.

---

## API endpoints

| Method | Path                          | Purpose                           |
|--------|-------------------------------|-----------------------------------|
| POST   | `/products`                   | Create a product                  |
| GET    | `/products`                   | List products                     |
| POST   | `/orders`                     | Create an order                   |
| GET    | `/orders/{id}`                | Get order status                  |
| POST   | `/orders/{id}/pay`            | Generate a KHQR for the order     |
| GET    | `/payments/{id}`              | Get payment status                |
| POST   | `/webhooks/bakong`            | Bakong callback (not for clients) |

---

## Running tests

```bash
./mvnw test
```

Integration tests use Testcontainers to spin up a real Postgres — no mocking the DB.

---

## Common gotchas

- **Don't use `spring.jpa.hibernate.ddl-auto=update`.** Flyway owns the schema. The config sets it to `validate` — if your entities drift from the migrations, the app refuses to start. That's the point.
- **Money is `BigDecimal`, never `double`.** The `NUMERIC(12, 2)` columns map to `BigDecimal` in Java.
- **Timestamps are `OffsetDateTime`.** `TIMESTAMPTZ` columns must not be mapped to `LocalDateTime` — you'll lose the timezone.
- **Webhooks must be idempotent.** Bakong may retry. The handler checks `if (payment.status == PAID) return 200 OK` before doing any work.
- **KHQR is single-currency per QR.** A USD order gets a USD QR; a KHR order gets a KHR QR. You can't mix them on one QR.

---

## Roadmap

- [ ] Real `BakongClient` (currently mocked)
- [ ] Webhook signature verification
- [ ] Polling job
- [ ] Refund endpoint (Bakong doesn't support this natively yet — will use manual reversal)
- [ ] Admin dashboard for viewing transactions

---

## License

MIT — this is a learning project, do whatever you want with it.

## Disclaimer

This is a test/sandbox integration. Do not use in production without adding: proper authentication, rate limiting, PII handling, PCI-adjacent security review, and real reconciliation against Bakong settlement reports.# bakong-gateway-demo
