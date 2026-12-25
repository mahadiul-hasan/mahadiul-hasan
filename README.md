# Mahadiul Hasan

**Full-Stack Developer** — Next.js · Node.js · TypeScript · Laravel

I build E-commerce, CRMs & Microservice Platforms for Businesses in Bangladesh & Worldwide

---

## About

Full-stack developer from Rangpur, Bangladesh, building production software since 2020. I design and ship complete products — from packaged business software like a one-time-fee CRM for Bangladeshi SMEs to secure digital-products e-commerce platforms. I work with businesses in Bangladesh and with clients worldwide.

## What I Build

- **E-commerce platforms** — including multi-vendor systems built on microservices
- **Business software / CRM** — lead pipelines, invoicing, stock, courier and AI-assisted workflows
- **Digital product stores** — secure file delivery, license keys and payment gateways
- **APIs & real-time systems** — event-driven services, WebSockets and gRPC

## Tech Stack

- **Frontend:** Next.js, Vite, TypeScript
- **Backend:** Node.js, Laravel / PHP, Python, Go
- **Architecture:** Microservices, Kafka, RabbitMQ, WebSockets, gRPC, Docker
- **Data:** PostgreSQL / MySQL (SQL), MongoDB (NoSQL)

## Featured Projects

### 🛒 Multi-Vendor E-Commerce Marketplace — building in public

A Daraz/Amazon-style multi-vendor marketplace built as independently deployable
microservices: GraphQL API gateway, gRPC between services, event-driven
(RabbitMQ/Kafka), database-per-service, RBAC with store-scoped roles,
server-side pricing (never trusted from the frontend), COD payment behind a
dynamic adapter registry. Daily build-in-public updates on
[LinkedIn](https://www.linkedin.com/in/mahadiul-hasan).

**Start here:** [ecommerce-platform](https://github.com/mahadiul-hasan/ecommerce-platform) — master repo (docker-compose, contracts, private libraries)

| Service | Stack | What it does |
|---|---|---|
| [auth](https://github.com/mahadiul-hasan/ecommerce-auth-service) | Go | JWT, refresh rotation + reuse detection, gradual lockout, RBAC |
| [notification](https://github.com/mahadiul-hasan/ecommerce-notification-service) | Go | Queues, retry/backoff, dead-letter handling |
| [user](https://github.com/mahadiul-hasan/ecommerce-user-service) | Node.js | Profiles, address book, wishlist |
| [store](https://github.com/mahadiul-hasan/ecommerce-store-service) | Node.js | Stores, members, store-scoped roles |
| [product](https://github.com/mahadiul-hasan/ecommerce-product-service) | Node.js | Variable products, server-side pricing, full-text search |
| [cart](https://github.com/mahadiul-hasan/ecommerce-cart-service) | Node.js | Guest cart with login merge, multi-store grouping |
| [inventory](https://github.com/mahadiul-hasan/ecommerce-inventory-service) | Node.js | Atomic stock reservations, no oversell, movement ledger |
| [order](https://github.com/mahadiul-hasan/ecommerce-order-service) | Node.js | Multi-store checkout split, server-side totals, state machine |
| [payment](https://github.com/mahadiul-hasan/ecommerce-payment-service) | Node.js | COD adapter + dynamic payment adapter registry |
| [shipping](https://github.com/mahadiul-hasan/ecommerce-shipping-service) | Node.js | Delivery zones/charges, rider assignment, tracking |
| [api-gateway](https://github.com/mahadiul-hasan/ecommerce-api-gateway) | Node.js | GraphQL, field-level permissions, query cost/depth limits |
| [web-app](https://github.com/mahadiul-hasan/ecommerce-web-app) | Next.js 16 | Mobile-first storefront + seller dashboard |

### Other projects

- **[Portfolio](https://github.com/mahadiul-hasan/portfolio)** — my personal portfolio site (Next.js, static export)
- **[University Management — Auth Service](https://github.com/mahadiul-hasan/university-management-auth-service)** — part of a university management system built as microservices (auth, core, API gateway, frontend)

## Contact

- **LinkedIn:** [linkedin.com/in/mahadiul-hasan](https://www.linkedin.com/in/mahadiul-hasan)
- **Email:** mdmahadiulhasan@gmail.com
- **WhatsApp:** [wa.me/8801773826249](https://wa.me/8801773826249)
