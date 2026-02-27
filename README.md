## Microservices Backend (Monorepo)

This repository contains an e-commerce backend split into multiple Node.js microservices. Each service lives in its own subfolder and runs independently.

### Services

- **Auth** (`Auth/`) — authentication + JWT + Redis token blacklist — port **3000**
- **Products** (`Products/`) — product catalog + ImageKit uploads — port **3001**
- **Cart** (`Cart/`) — cart operations — port **3002**
- **Orders** (`Orders/`) — order creation/management — port **3003**
- **Payment** (`Payment/`) — Razorpay integration — port **3004**
- **AI Buddy** (`ai-buddy/`) — assistant/chat service — port **3006**
- **Notification** (`Notification/`) — email + PDF generation — port **3007**
- **Seller Dashboard** (`seller-Dashboard/`) — seller analytics/ops + Redis — port **3008**

### How services communicate (RabbitMQ)

Services publish and consume messages using RabbitMQ via `amqplib`. Each service that participates connects using `RABBIT_URL` and communicates asynchronously through queues (event-driven workflow).

### Environment setup (no secrets in git)

Each service includes a `.env.example`. Copy it to `.env` in the same folder and fill in real values:

```bash
copy .env.example .env
```

The root `.gitignore` excludes all `.env` files, so secrets won’t be committed.

### Running locally

Prerequisites:
- Node.js (for each service)
- MongoDB (for services that use `MONGO_URI`)
- RabbitMQ (for services that use `RABBIT_URL`)
- Redis (used by `Auth` and `seller-Dashboard`)

From a service folder (example: `Auth/`):

```bash
npm install
npm run dev
```

Repeat for each service you want to run.
