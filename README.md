<h1 align="center">Hey, I'm Dmytro 👋</h1>

<p align="center">
  💬 <a href="https://t.me/dima_mtv">Telegram</a> &nbsp;·&nbsp;
  ✉️ <a href="mailto:dimadobrovolski@gmail.com">Email</a> &nbsp;·&nbsp;
  📄 <a href="https://resume-drab-three-79.vercel.app/">Résumé</a>
</p>

---

## Stack

**Languages**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

**Client**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Zustand](https://img.shields.io/badge/Zustand-433E38?style=flat-square)
![TanStack Query](https://img.shields.io/badge/TanStack%20Query-FF4154?style=flat-square&logo=reactquery&logoColor=white)
![React Hook Form](https://img.shields.io/badge/React%20Hook%20Form-EC5990?style=flat-square)
![CSS Modules](https://img.shields.io/badge/CSS%20Modules-1572B6?style=flat-square&logo=css3&logoColor=white)

**Server**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![TypeORM](https://img.shields.io/badge/TypeORM-FE0803?style=flat-square&logo=typeorm&logoColor=white)

**Data & infra**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![BullMQ](https://img.shields.io/badge/BullMQ-E34F26?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

---

## Pet projects

<br>

### 🎬 Ticketember — Cinema Booking

**🔗 Links:** [![FE](https://img.shields.io/badge/FE-000000?style=flat-square&logo=nextdotjs&logoColor=white)](https://github.com/metwoOSha/TicketEmber_FE)
[![BE](https://img.shields.io/badge/BE-E0234E?style=flat-square&logo=nestjs&logoColor=white)](https://github.com/metwoOSha/TicketEmber_BE)
[![Live](https://img.shields.io/badge/LIVE%20DEMO-4285F4?style=flat-square&logo=vercel&logoColor=white)](https://ticketember.vercel.app)

Cinema booking site and admin CRM: pick a session, hold seats for 15 minutes, pay on a hosted checkout and get tickets with QR codes by email. A seat is sold once even under a race — the order is one transaction that takes seats with a single conditional update, covered by an e2e test that fires parallel requests at the same seat. BullMQ releases expired holds, sends emails with retries and runs the cinema: movies from TMDB weekly, a 7-day schedule for every hall daily. Payments go through FakePay with HMAC-signed webhooks; a payment that arrives after the hold expired is refunded automatically. Refresh tokens are rotated and stored hashed in Redis. Frontend is Next.js 16 with a backend-for-frontend proxy, so the browser never sees a token. Backend: NestJS 12, Prisma 7, Postgres, Redis, BullMQ, Brevo.

Create an account with any email; any 16-digit card number pays.

<p>
  <img src="https://raw.githubusercontent.com/metwoOSha/metwoOSha/main/docs/ticketember/home.png" width="270" />
  <img src="https://raw.githubusercontent.com/metwoOSha/metwoOSha/main/docs/ticketember/seats-selected.png" width="270" />
  <img src="https://raw.githubusercontent.com/metwoOSha/metwoOSha/main/docs/ticketember/admin-dashboard.png" width="270" />
</p>

<br>

---

<br>

### 💳 FakePay — Fake Payment Provider

**🔗 Links:** [![Repo](https://img.shields.io/badge/FE%20%2B%20BE-E0234E?style=flat-square&logo=nestjs&logoColor=white)](https://github.com/metwoOSha/FakePay)
[![Docs](https://img.shields.io/badge/DOCS-5B4BF5?style=flat-square&logo=mdx&logoColor=white)](https://fakepay-dev.vercel.app/docs)
[![Live](https://img.shields.io/badge/LIVE%20DEMO-4285F4?style=flat-square&logo=vercel&logoColor=white)](https://fakepay-dev.vercel.app)

A payment provider for pet projects and demos that works like Stripe, only the money is pretend: secret API keys, a hosted checkout, expiring payments, refunds, idempotency keys and signed webhooks with retries. Every event is saved in the same transaction as the change it describes (an outbox table), and the delivery loop claims rows with `FOR UPDATE SKIP LOCKED`, so several instances never send one event twice — no Redis needed. Each project gets a dashboard with payments, a webhook log with resend and its keys. The docs are written like a real provider's: guides, integrations for Next.js, NestJS, Express, Laravel, FastAPI and Spring Boot, and an API reference with samples in 8 languages. Monorepo: NestJS 12 + Prisma 7 API, React 19 + Vite site with MDX docs.

<p>
  <img src="https://raw.githubusercontent.com/metwoOSha/metwoOSha/main/docs/fakepay/landing.png" width="270" />
  <img src="https://raw.githubusercontent.com/metwoOSha/metwoOSha/main/docs/fakepay/checkout.png" width="270" />
  <img src="https://raw.githubusercontent.com/metwoOSha/metwoOSha/main/docs/fakepay/payments.png" width="270" />
</p>

<br>

---

<br>

### 🔗 Squisher — Link Shortener

**🔗 Links:** [![FE](https://img.shields.io/badge/FE-20232A?style=flat-square&logo=react&logoColor=61DAFB)](https://github.com/metwoOSha/Squisher_FE)
[![BE](https://img.shields.io/badge/BE-E0234E?style=flat-square&logo=nestjs&logoColor=white)](https://github.com/metwoOSha/Squisher_BE)
[![Live](https://img.shields.io/badge/LIVE%20DEMO-4285F4?style=flat-square&logo=vercel&logoColor=white)](https://squisher-kappa.vercel.app/)

URL shortener with per-link click tracking, built so an account is optional: a guest shortens a link and owns it through an `anonId` cookie, then keeps it after registering. Auth is a cookie question end to end — httpOnly JWT set by NestJS, `credentials: 'include'` on the client, no token ever touching client JS. The API returns click counts with the link list (Prisma `_count`) instead of a per-link stats call, and serves short links from the root (`/:shortCode`) while leaving other routes reachable. Frontend is React 19 + Vite with CSS Modules over design tokens and a runtime-swappable accent; no UI, state or CSS framework. Backend: NestJS 11, Prisma 7, Neon Postgres, Swagger, rate limiting.

Test account: `demo@squisher.com` / `Demo1234`

<p>
  <img src="https://raw.githubusercontent.com/metwoOSha/metwoOSha/main/docs/squisher/home.png" width="270" />
  <img src="https://raw.githubusercontent.com/metwoOSha/metwoOSha/main/docs/squisher/result.png" width="270" />
  <img src="https://raw.githubusercontent.com/metwoOSha/metwoOSha/main/docs/squisher/auth.png" width="270" />
</p>

<br>

---

<br>

### 🌌 NebulaX — Real-time Chat App

**🔗 Links:** [![FE](https://img.shields.io/badge/FE-000000?style=flat-square&logo=nextdotjs&logoColor=white)](https://github.com/metwoOSha/NebulaX_FE)
[![BE](https://img.shields.io/badge/BE-000000?style=flat-square&logo=express&logoColor=white)](https://github.com/metwoOSha/NebulaX_BE)
[![Live](https://img.shields.io/badge/LIVE%20DEMO-4285F4?style=flat-square&logo=vercel&logoColor=white)](https://nebulax-snowy.vercel.app/)

Real-time chat platform with public rooms, built on WebSockets (Socket.io) and Redis Pub/Sub for message fan-out across server instances. Chat history is paginated with TanStack Query's `useInfiniteQuery` and stays in sync with live socket events; auth uses JWT (httpOnly cookies) with Zustand for UI state. Includes a custom design system (IconBadge, IconButton, CardBadge) with CSS Modules and a persisted theme, styled around a cosmic/aurora "Liquid Glass" look. Backend: Express + TypeScript, Zod-validated REST endpoints, Swagger docs, Docker Compose for local services.

Test account: `test.acc@test.com` / `12345678`

<p>
  <img src="https://raw.githubusercontent.com/metwoOSha/metwoOSha/main/docs/nebulaX/rooms-list-dark.png" width="270" />
  <img src="https://raw.githubusercontent.com/metwoOSha/metwoOSha/main/docs/nebulaX/chat-room.png" width="270" />
  <img src="https://raw.githubusercontent.com/metwoOSha/metwoOSha/main/docs/nebulaX/room-card-hover.png" width="270" />
</p>

<br>

---

<br>

### 🩺 MediFlow — Full Stack CRM

**🔗 Links:** [![FE](https://img.shields.io/badge/FE-000000?style=flat-square&logo=nextdotjs&logoColor=white)](https://github.com/metwoOSha/MediFlow_FE)
[![BE](https://img.shields.io/badge/BE-000000?style=flat-square&logo=express&logoColor=white)](https://github.com/metwoOSha/MediFlow_BE)
[![Live](https://img.shields.io/badge/LIVE%20DEMO-4285F4?style=flat-square&logo=vercel&logoColor=white)](https://mediflowfe.vercel.app)

Full-stack doctor and appointment management system built end-to-end from schema to UI. Appointment slots are generated per-doctor from working hours and existing bookings, with filtering and search state stored in the URL for shareable views. JWT auth protects role-specific routes; an AI-powered (Gemini API) pipeline seeds realistic demo data for doctors, clinics, and appointments. Backend uses raw `pg` (no ORM) to deepen SQL understanding.

Test account: `demo@mediflow.com` / `Demo1234`

<p>
  <img src="https://raw.githubusercontent.com/metwoOSha/metwoOSha/main/docs/mediflow/dashboard.png" width="270" />
  <img src="https://raw.githubusercontent.com/metwoOSha/metwoOSha/main/docs/mediflow/doctors.png" width="270" />
  <img src="https://raw.githubusercontent.com/metwoOSha/metwoOSha/main/docs/mediflow/schedule-modal.png" width="270" />
</p>

<br>

---

<br>

### 🛍️ WarmHeart 2.0 — E-commerce

**🔗 Links:** [![FE](https://img.shields.io/badge/FE-000000?style=flat-square&logo=nextdotjs&logoColor=white)](https://github.com/metwoOSha/WarmHeart_FE)
[![BE (Express)](https://img.shields.io/badge/BE%20(Express)-000000?style=flat-square&logo=express&logoColor=white)](https://github.com/metwoOSha/WarmHeart_BE)
[![BE (NestJS)](https://img.shields.io/badge/BE%20(NestJS)-E0234E?style=flat-square&logo=nestjs&logoColor=white)](https://github.com/metwoOSha/WarmHeart_BE_NestJS)
[![Live](https://img.shields.io/badge/LIVE%20DEMO-4285F4?style=flat-square&logo=vercel&logoColor=white)](https://warm-heart.vercel.app/)

Full-stack e-commerce storefront with JWT auth, a persistent server-synced cart, and paginated, filterable product listings. MVC backend (Express + Prisma) with a normalized PostgreSQL schema, deployed on Vercel with Neon serverless Postgres.

<p>
  <img src="https://raw.githubusercontent.com/metwoOSha/metwoOSha/main/docs/warm-heart/home.png" width="270" />
  <img src="https://raw.githubusercontent.com/metwoOSha/metwoOSha/main/docs/warm-heart/shop.png" width="270" />
  <img src="https://raw.githubusercontent.com/metwoOSha/metwoOSha/main/docs/warm-heart/product.png" width="270" />
</p>

---

⭐ From [metwoOSha](https://github.com/metwoOSha)
