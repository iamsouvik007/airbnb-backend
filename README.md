# Airbnb Microservices Backend

A polyglot microservices backend for a hotel booking platform built with **Go** (`chi`) and **Node.js / TypeScript** (`Express 5`), using **MySQL** for relational persistence and **Redis / BullMQ** for distributed locking and asynchronous background processing.

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Service Inventory](#service-inventory)
- [Tech Stack](#tech-stack)
- [Repository Structure](#repository-structure)
- [Core Workflows & Data Models](#core-workflows--data-models)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [1. Database & Infrastructure Setup](#1-database--infrastructure-setup)
  - [2. Environment Configuration](#2-environment-configuration)
  - [3. Install, Migrate & Run Each Service](#3-install-migrate--run-each-service)
- [API Reference](#api-reference)
  - [AuthInGo (`:3001`)](#authingo-3001)
  - [BookingService (`:3002`)](#bookingservice-3002)
  - [HotelService (`:3003`)](#hotelservice-3003)
  - [NotificationService (`:3004`)](#notificationservice-3004)
  - [ReviewService (`:8081`)](#reviewservice-8081)
- [Observability & Logging](#observability--logging)
- [Implementation Notes](#implementation-notes)

---

## Architecture Overview

```mermaid
flowchart LR
    Client["Client / API Consumer"]

    subgraph Go["Go Services (Chi v5)"]
        Auth["AuthInGo\nJWT + RBAC + Reverse Proxy"]
        Review["ReviewService\nRatings & Reviews CRUD"]
    end

    subgraph Node["Node.js / TypeScript Services (Express 5)"]
        Hotel["HotelService\nHotels, Room Categories & Rooms"]
        Booking["BookingService\nBookings & Idempotency"]
        Notify["NotificationService\nEmail Worker & HBS Templates"]
    end

    subgraph Infra["Infrastructure"]
        MySQL[("MySQL 8.0\nService Databases")]
        Redis[("Redis\nRedlock + BullMQ")]
        Cron["node-cron\nDaily Room Extension"]
        SMTP["Nodemailer\nGmail SMTP"]
    end

    Client --> Auth
    Client --> Hotel
    Client --> Booking
    Client --> Review

    Auth --> MySQL
    Review --> MySQL
    Hotel --> MySQL
    Booking --> MySQL

    Booking -- "Redlock (hotel:<id>)" --> Redis
    Booking -- "Enqueue payload:mail\n(queue-mailer)" --> Redis
    Redis -- "Consume queue-mailer" --> Notify
    Notify --> SMTP

    Cron -- "Trigger extension" --> Hotel
    Hotel -- "Enqueue payload:room-generation\n(queue-room-generation)" --> Redis
    Redis -- "Consume queue-room-generation" --> Hotel
```

### Design Highlights

- **Polyglot Service Separation**: Latency-sensitive auth/RBAC (`AuthInGo`) and review queries (`ReviewService`) are written in Go with `chi` and `database/sql`, while domain orchestration (`HotelService`, `BookingService`, `NotificationService`) uses TypeScript + Express 5.
- **Database-per-Service Pattern**: Each stateful service owns its own MySQL schema and migration pipeline (Goose for Go services, Sequelize CLI for `HotelService`, Prisma Migrate for `BookingService`).
- **Concurrency & Idempotency (`BookingService`)**: Combines Redis-backed distributed locking (`Redlock` on `hotel:<hotelId>`) during booking creation with database transactions (`SELECT ... FOR UPDATE` on `IdempotencyKey`) during booking confirmation.
- **Asynchronous Job Queues (`BullMQ` + `Redis`)**:
  - `BookingService` publishes email notification jobs to `queue-mailer`, consumed asynchronously by `NotificationService`.
  - `HotelService` publishes bulk room inventory generation jobs to `queue-room-generation`, consumed by its embedded BullMQ worker and periodically triggered by `node-cron`.

---

## Service Inventory

| Service | Language / Framework | Persistence / Queue | Migration Tool | Code Fallback Port | Recommended Local Port | Entrypoint |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`AuthInGo`** | Go 1.24 / Chi v5 | MySQL (`auth_dev`) | Goose (`make`) | `:8080` | `:3001` | `AuthInGo/main.go` |
| **`BookingService`** | TypeScript / Express 5 | MySQL (Prisma) + Redis (`Redlock`, `BullMQ`) | Prisma Migrate | `3001` | `3002` | `BookingService/src/server.ts` |
| **`HotelService`** | TypeScript / Express 5 | MySQL (Sequelize) + Redis (`BullMQ`) + `node-cron` | Sequelize CLI | `3001` | `3003` | `HotelService/src/server.ts` |
| **`NotificationService`** | TypeScript / Express 5 | Redis (`BullMQ`) + Nodemailer + Handlebars | — | `3001` | `3004` | `NotificationService/src/server.ts` |
| **`ReviewService`** | Go 1.24 / Chi v5 | MySQL (`airbnb_reviews`) | Goose (`make`) | `:8081` | `:8081` | `ReviewService/main.go` |

> **Port Note:** `BookingService`, `HotelService`, and `NotificationService` all fall back to `3001` if `PORT` is omitted. Set distinct `PORT` values in each service's `.env` (using the provided `.env.example` templates) when running services simultaneously.

---

## Tech Stack

- **Languages & Runtimes**: Go `1.24.1`, Node.js, TypeScript `5.8`
- **Web Frameworks**: `go-chi/chi/v5`, `express` (`v5.1.0`)
- **Databases & ORMs**:
  - MySQL 8.0+
  - `database/sql` + `go-sql-driver/mysql` (`AuthInGo`, `ReviewService`)
  - Prisma `^6.8.2` (`BookingService`)
  - Sequelize `^6.37.7` + `mysql2` (`HotelService`)
- **Migrations**: `goose` (Go SQL migrations), `prisma migrate`, `sequelize-cli`
- **Caching, Locking & Queues**: Redis, `ioredis`, `bullmq`, `redlock`
- **Scheduling & Templating**: `node-cron`, `handlebars`, `nodemailer`
- **Auth & Security**: `golang-jwt/jwt/v5` (HS256), `golang.org/x/crypto/bcrypt`, `golang.org/x/time/rate`
- **Validation & Logging**: `go-playground/validator/v10`, `zod`, `winston`, `winston-daily-rotate-file`

---

## Repository Structure

```text
Airbnb-Node-master/
├── .gitignore
├── README.md
│
├── AuthInGo/                        # Authentication, JWT & RBAC service (Go)
│   ├── app/application.go           # DI wiring & HTTP server bootstrap
│   ├── config/{db,env}/             # MySQL DSN setup & .env loader
│   ├── controllers/                 # ping, user, and role HTTP handlers
│   ├── db/
│   │   ├── migrations/              # Goose SQL migrations (users, roles, permissions)
│   │   └── repositories/            # User, Role, Permission, RolePermission, UserRole repos
│   ├── dto/                         # Request DTOs with validator tags
│   ├── middlewares/                 # JWT auth, RBAC checks, validator, rate limiter
│   ├── models/                      # User, Role, Permission, RolePermission structs
│   ├── router/                      # Chi router setup (/signup, /login, /profile, /roles)
│   ├── services/                    # Auth, JWT signing & RBAC business logic
│   ├── utils/                       # bcrypt, JSON helpers, reverse proxy
│   ├── Makefile                     # Goose migration targets
│   └── .env.example
│
├── BookingService/                  # Booking & idempotent confirmation service (TS)
│   ├── src/
│   │   ├── config/                  # Env config, Winston logger, Redis/Redlock client
│   │   ├── controllers/             # Booking & ping handlers
│   │   ├── dto/                     # Booking & Notification DTOs
│   │   ├── middlewares/             # Correlation ID (AsyncLocalStorage) & error handlers
│   │   ├── prisma/                  # schema.prisma, PrismaClient, MySQL migrations
│   │   ├── producers/email.producer.ts  # BullMQ producer for queue-mailer
│   │   ├── queues/email.queue.ts
│   │   ├── repositories/            # Transactional booking & idempotency repository
│   │   ├── routers/{v1,v2}/         # /api/v1/bookings, /api/v1/ping
│   │   ├── services/                # Redlock booking creation & transactional confirmation
│   │   ├── utils/                   # AppError hierarchy, UUID key gen, AsyncLocalStorage
│   │   ├── validators/              # Zod request validation middleware
│   │   └── server.ts
│   └── .env.example
│
├── HotelService/                    # Hotel, room inventory & scheduler service (TS)
│   ├── src/
│   │   ├── config/                  # Env, Sequelize CLI config, Redis, Winston logger
│   │   ├── controllers/             # Hotel, room generation, room scheduler, ping
│   │   ├── db/
│   │   │   ├── migrations/          # 10 Sequelize migrations (hotels, rooms, categories)
│   │   │   ├── models/              # Hotel, RoomCategory, Room Sequelize models
│   │   │   └── seeders/             # Sample hotels, categories, and initial rooms
│   │   ├── dto/                     # Hotel DTO & RoomGeneration Zod schemas
│   │   ├── middlewares/             # Correlation ID & error handlers
│   │   ├── processors/              # BullMQ worker for room generation
│   │   ├── producers/               # BullMQ producer for queue-room-generation
│   │   ├── queues/                  # BullMQ queue definition
│   │   ├── repositories/            # Generic BaseRepository + Hotel/Room/RoomCategory
│   │   ├── routers/{v1,v2}/         # /api/v1/hotels, /room-generation, /scheduler, /ping
│   │   ├── scheduler/               # node-cron room availability extender
│   │   ├── services/                # Hotel CRUD & batched room generation logic
│   │   ├── utils/                   # AppError classes & correlation helpers
│   │   ├── validators/              # Zod middleware & hotel/ping schemas
│   │   └── server.ts
│   └── .env.example
│
├── NotificationService/             # Async email delivery worker (TS)
│   ├── src/
│   │   ├── config/                  # Env, Nodemailer (Gmail), Redis, Winston logger
│   │   ├── controllers/             # Ping handler
│   │   ├── dto/                     # NotificationDto interface
│   │   ├── middlewares/             # Correlation ID & error handlers
│   │   ├── processors/              # BullMQ worker consuming queue-mailer
│   │   ├── producers/               # Mailer queue producer helper
│   │   ├── queues/                  # queue-mailer queue definition
│   │   ├── routers/{v1,v2}/         # /api/v1/ping
│   │   ├── services/                # Nodemailer sendEmail wrapper
│   │   ├── templates/               # Handlebars compiler & mailer/welcome.hbs
│   │   ├── utils/                   # AppError classes & correlation helpers
│   │   ├── validators/              # Zod middleware & ping schema
│   │   └── server.ts
│   └── .env.example
│
└── ReviewService/                   # Hotel & booking review microservice (Go)
    ├── app/application.go           # DI wiring & HTTP server bootstrap
    ├── config/{db,env}/             # MySQL DSN setup & .env loader
    ├── controllers/                 # Ping & Review CRUD/filter HTTP handlers
    ├── db/
    │   ├── migrations/              # Goose SQL migration for reviews table
    │   └── repositories/            # MySQL CRUD + soft-delete & filtered queries
    ├── dto/                         # Create, Update, and Response review DTOs
    ├── middlewares/                 # JSON body & validator/v10 request validators
    ├── models/                      # Review struct
    ├── router/                      # Chi router setup (/ping, /reviews/*)
    ├── services/                    # Review validation & repository orchestration
    ├── utils/                       # Standardized JSON success/error envelopes
    ├── Makefile                     # Build, run, deps & Goose migration targets
    └── .env.example
```

---

## Core Workflows & Data Models

### 1. Authentication & RBAC (`AuthInGo`)

- **Schema (`auth_dev`)**: `users`, `roles`, `permissions` (`resource`, `action`), `role_permissions`, and `user_roles` with `ON DELETE CASCADE` foreign keys.
- **Auth Flow**:
  - `POST /signup` validates `{ username, email, password }`, hashes the password with `bcrypt`, and persists the user.
  - `POST /login` verifies the bcrypt hash and returns an HS256 JWT containing `id` and `email` claims signed with `JWT_SECRET`.
  - Protected routes attach `JWTAuthMiddleware` followed by `RequireAnyRole(...)` or `RequireAllRoles(...)` backed by `user_roles` queries.

### 2. Hotel Inventory & Automated Room Extension (`HotelService`)

- **Schema (`airbnb_hotel` / `test_db`)**:
  - `hotels`: `id`, `name`, `address`, `location`, `rating`, `rating_count`, `deleted_at` (soft delete).
  - `room_categories`: `id`, `hotel_id`, `room_type` (`SINGLE`, `DOUBLE`, `FAMILY`, `DELUXE`, `SUITE`), `price`, `room_count`, `deleted_at`.
  - `rooms`: `id`, `hotel_id`, `room_category_id`, `date_of_availability`, `price`, `booking_id`, `deleted_at`.
- **Async Room Generation**:
  - `POST /api/v1/room-generation` validates the request and pushes a `payload:room-generation` job to the `queue-room-generation` BullMQ queue.
  - `setupRoomGenerationWorker` validates that `startDate < endDate` and `startDate` is in the future, iterates in `batchSize` day chunks (default `100`), skips already-existing `(roomCategoryId, dateOfAvailability)` rows, and bulk-creates missing `Room` records.
- **Scheduled Extension (`node-cron`)**:
  - Initialized automatically on startup using `ROOM_CRON` (default `0 2 * * *` in UTC).
  - Queries the latest `date_of_availability` for every `room_category_id` and enqueues a 1-day extension job for the next day if not already present.

### 3. Distributed-Locked & Idempotent Booking (`BookingService`)

- **Schema (`airbnb_booking`)**:
  - `Booking`: `id`, `userId`, `hotelId`, `bookingAmount`, `totalGuests`, `status` (`PENDING` | `CONFIRMED` | `CANCELLED`).
  - `IdempotencyKey`: `id`, `idemKey` (unique UUID), `finalized` (boolean), `bookingId` (1:1 foreign key to `Booking`).
- **Two-Phase Flow**:
  1. **Create (`POST /api/v1/bookings`)**: Acquires a `Redlock` lock on `hotel:${hotelId}` (`LOCK_TTL` ms), creates a `PENDING` booking, generates a UUID `idempotencyKey`, and returns `{ bookingId, idempotencyKey }`.
  2. **Confirm (`POST /api/v1/bookings/confirm/:idempotencyKey`)**: Validates UUID format and runs inside `prismaClient.$transaction`:
     - Locks the key row via `SELECT * FROM IdempotencyKey WHERE idemKey = '...' FOR UPDATE`.
     - Rejects if missing (`404`) or already `finalized` (`400`).
     - Updates `Booking.status` to `CONFIRMED` and sets `IdempotencyKey.finalized = true`.

### 4. Asynchronous Email Pipeline (`BookingService` → `NotificationService`)

- `BookingService` exposes `addEmailToQueue(payload)` targeting Redis BullMQ queue `queue-mailer` (job name `payload:mail`) with `{ to, subject, templateId, params }`.
- `NotificationService` starts `setupMailerWorker()` on boot, listens to `queue-mailer`, renders `src/templates/mailer/<templateId>.hbs` via Handlebars (e.g., `welcome.hbs`), and sends HTML emails using Nodemailer (`gmail` transport).

### 5. Reviews (`ReviewService`)

- **Schema (`airbnb_reviews`)**: `reviews` (`id`, `user_id`, `booking_id`, `hotel_id`, `comment`, `rating` `1..5`, `created_at`, `updated_at`, `deleted_at`, `is_synced`), indexed by `user_id`, `booking_id`, `hotel_id`, `created_at`, and `deleted_at`.
- Supports full CRUD, soft deletion (`deleted_at = CURRENT_TIMESTAMP`), and filtered queries by `user_id`, `hotel_id`, and `booking_id`.

---

## Getting Started

### Prerequisites

- **Go**: `1.24.1+`
- **Node.js & npm**: `Node 18+` / `Node 20+` recommended
- **MySQL**: `8.0+`
- **Redis**: `6.0+` / `7.0+`
- **Goose CLI**: required for Go SQL migrations (`go install github.com/pressly/goose/v3/cmd/goose@latest`)

### 1. Database & Infrastructure Setup

Start **MySQL** and **Redis** locally, then create the four MySQL databases:

```sql
CREATE DATABASE IF NOT EXISTS auth_dev;
CREATE DATABASE IF NOT EXISTS airbnb_booking;
CREATE DATABASE IF NOT EXISTS airbnb_hotel;
CREATE DATABASE IF NOT EXISTS airbnb_reviews;
```

### 2. Environment Configuration

Copy each service's `.env.example` to `.env` and fill in your local credentials:

```bash
cp AuthInGo/.env.example AuthInGo/.env
cp BookingService/.env.example BookingService/.env
cp HotelService/.env.example HotelService/.env
cp NotificationService/.env.example NotificationService/.env
cp ReviewService/.env.example ReviewService/.env
```

<details>
<summary><strong>Environment Variable Reference (All 5 Services)</strong></summary>

#### `AuthInGo/.env`

| Variable | Description | Code Fallback | Example |
| :--- | :--- | :--- | :--- |
| `PORT` | Listen address | `:8080` | `:3001` |
| `DB_USER` | MySQL username | `root` | `root` |
| `DB_PASSWORD` | MySQL password | `root` | `your_mysql_password` |
| `DB_NET` | MySQL network protocol | `tcp` | `tcp` |
| `DB_ADDR` | MySQL host:port | `127.0.0.1:3306` | `127.0.0.1:3306` |
| `DBName` | Database name (exact casing) | `auth_dev` | `auth_dev` |
| `JWT_SECRET` | HS256 signing secret | `TOKEN` | `your_jwt_secret` |

#### `BookingService/.env`

| Variable | Description | Code Fallback | Example |
| :--- | :--- | :--- | :--- |
| `PORT` | HTTP server port | `3001` | `3002` |
| `DATABASE_URL` | Prisma MySQL connection URL | — | `mysql://root:your_mysql_password@localhost:3306/airbnb_booking` |
| `REDIS_SERVER_URL` | Redis connection URL | `redis://localhost:6379` | `redis://localhost:6379` |
| `LOCK_TTL` | Redlock TTL in milliseconds | `5000` | `5000` |

#### `HotelService/.env`

| Variable | Description | Code Fallback | Example |
| :--- | :--- | :--- | :--- |
| `PORT` | HTTP server port | `3001` | `3003` |
| `DB_HOST` | MySQL host | `localhost` | `localhost` |
| `DB_USER` | MySQL username | `root` | `root` |
| `DB_PASSWORD` | MySQL password | `root` | `your_mysql_password` |
| `DB_NAME` | MySQL database name | `test_db` | `airbnb_hotel` |
| `REDIS_HOST` | Redis host | `localhost` | `localhost` |
| `REDIS_PORT` | Redis port | `6379` | `6379` |
| `ROOM_CRON` | Cron expression (UTC) | `0 2 * * *` | `0 2 * * *` |

#### `NotificationService/.env`

| Variable | Description | Code Fallback | Example |
| :--- | :--- | :--- | :--- |
| `PORT` | HTTP server port | `3001` | `3004` |
| `REDIS_HOST` | Redis host | `localhost` | `localhost` |
| `REDIS_PORT` | Redis port | `6379` | `6379` |
| `MAIL_USER` | Gmail sender address | `""` | `your_email@gmail.com` |
| `MAIL_PASS` | Gmail app password | `""` | `your_gmail_app_password` |

#### `ReviewService/.env`

| Variable | Description | Code Fallback | Example |
| :--- | :--- | :--- | :--- |
| `PORT` | Listen address | `:8081` | `:8081` |
| `DB_USER` | MySQL username | `root` | `root` |
| `DB_PASSWORD` | MySQL password | `Maclocal12345` | `your_mysql_password` |
| `DB_NET` | MySQL network protocol | `tcp` | `tcp` |
| `DB_ADDR` | MySQL host:port | `127.0.0.1:3306` | `127.0.0.1:3306` |
| `DBName` | Database name (exact casing) | `airbnb_reviews` | `airbnb_reviews` |

</details>

### 3. Install, Migrate & Run Each Service

Run each service in a separate terminal:

#### AuthInGo
```bash
cd AuthInGo
go mod download
# Update DB_URL in Makefile if your MySQL credentials differ, or run goose directly:
goose -dir db/migrations mysql "root:your_mysql_password@tcp(127.0.0.1:3306)/auth_dev" up
go run main.go
```

#### BookingService
```bash
cd BookingService
npm install
npx prisma migrate deploy
npx prisma generate
npm run dev
```

#### HotelService
```bash
cd HotelService
npm install
npm run migrate
npm run dev
```
*(Optional seeding: check `HotelService/src/db/seeders/20250603065141-seed-hotels-rooms-data.ts`—see [Implementation Notes](#implementation-notes) regarding `room_no` before running `npx sequelize-cli db:seed:all` against the latest migration.)*

#### NotificationService
```bash
cd NotificationService
npm install
npm run dev
```

#### ReviewService
```bash
cd ReviewService
make deps
goose -dir db/migrations mysql "root:your_mysql_password@tcp(127.0.0.1:3306)/airbnb_reviews" up
make run
```

---

## API Reference

### AuthInGo (`:3001`)

| Method | Endpoint | Auth / Middleware | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/ping` | Public | Health check (`"pong"`) |
| `POST` | `/signup` | Body validation | Register a user (`username`, `email`, `password` min 8) |
| `POST` | `/login` | Body validation | Authenticate (`email`, `password`) and receive a JWT token |
| `GET` | `/profile` | `JWTAuthMiddleware`, `RequireAnyRole("user", "admin")` | Fetch user by `?id=` or authenticated `userID` claim |
| `GET` | `/roles` | Public | List all roles |
| `GET` | `/roles/{id}` | Public | Fetch role by ID |
| `POST` | `/roles` | Body validation | Create a role (`name`, `description`) |
| `PUT` | `/roles/{id}` | Body validation | Update a role (`name`, `description`) |
| `DELETE` | `/roles/{id}` | Public | Delete a role by ID |
| `GET` | `/roles/{id}/permissions` | Public | List permissions assigned to a role |
| `POST` | `/roles/{id}/permissions` | Body validation | Assign a permission (`permission_id`) to a role |
| `DELETE` | `/roles/{id}/permissions` | Body validation | Remove a permission (`permission_id`) from a role |
| `GET` | `/role-permissions` | Public | List all role-permission mappings |
| `POST` | `/roles/{userId}/assign/{roleId}` | `JWTAuthMiddleware`, `RequireAllRoles("admin")` | Assign a role to a user |
| `ANY` | `/fakestoreservice/*` | Reverse proxy | Example proxy forwarding to `https://fakestoreapi.in` |

<details>
<summary>Example: Signup, Login & Profile Request</summary>

```bash
# Signup
curl -X POST http://localhost:3001/signup \
  -H "Content-Type: application/json" \
  -d '{"username":"alice","email":"alice@example.com","password":"password123"}'

# Login (returns JWT inside data)
curl -X POST http://localhost:3001/login \
  -H "Content-Type: application/json" \
  -d '{"email":"alice@example.com","password":"password123"}'

# Fetch profile (requires role "user" or "admin" in user_roles)
curl http://localhost:3001/profile \
  -H "Authorization: Bearer <JWT_TOKEN>"
```

</details>

---

### BookingService (`:3002`)

Base prefix: `/api/v1`

| Method | Endpoint | Validation | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/ping` | JSON body `{ "message": "..." }` | Ping check (`{ "message": "Pong!" }`) |
| `GET` | `/api/v1/ping/health` | — | Health check (`OK`) |
| `POST` | `/api/v1/bookings` | `{ userId, hotelId, totalGuests >= 1, bookingAmount >= 1 }` | Acquires `Redlock` on `hotel:<hotelId>`, creates `PENDING` booking + UUID `idempotencyKey` |
| `POST` | `/api/v1/bookings/confirm/:idempotencyKey` | Valid UUID path param | Locks row `FOR UPDATE`, confirms booking (`CONFIRMED`), marks key `finalized = true` |

<details>
<summary>Example: Create & Confirm Booking</summary>

```bash
# 1. Create booking (returns bookingId and idempotencyKey)
curl -X POST http://localhost:3002/api/v1/bookings \
  -H "Content-Type: application/json" \
  -d '{"userId":1,"hotelId":1,"totalGuests":2,"bookingAmount":5000}'

# 2. Confirm booking idempotently
curl -X POST http://localhost:3002/api/v1/bookings/confirm/<IDEMPOTENCY_KEY>
```

</details>

---

### HotelService (`:3003`)

Base prefix: `/api/v1`

| Method | Endpoint | Validation | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/ping` | JSON body `{ "message": "..." }` | Ping check (`{ "message": "Pong!" }`) |
| `GET` | `/api/v1/ping/health` | — | Health check (`OK`) |
| `POST` | `/api/v1/hotels` | `{ name, address, location, rating?, ratingCount? }` | Create a hotel |
| `GET` | `/api/v1/hotels` | — | List active hotels (`deletedAt IS NULL`) |
| `GET` | `/api/v1/hotels/:id` | — | Fetch hotel by ID |
| `DELETE` | `/api/v1/hotels/:id` | — | Soft-delete hotel (`deletedAt = NOW()`) |
| `POST` | `/api/v1/room-generation` | `{ roomCategoryId, startDate, endDate, priceOverride?, batchSize? }` | Enqueue room inventory generation job onto `queue-room-generation` |
| `POST` | `/api/v1/scheduler/start` | — | Start the `node-cron` availability extension scheduler |
| `POST` | `/api/v1/scheduler/stop` | — | Stop the `node-cron` availability extension scheduler |
| `GET` | `/api/v1/scheduler/status` | — | Get scheduler state (`{ isRunning }`) |
| `POST` | `/api/v1/scheduler/extend` | — | Manually trigger availability extension for all room categories |

<details>
<summary>Example: Create Hotel & Enqueue Room Generation</summary>

```bash
# Create a hotel
curl -X POST http://localhost:3003/api/v1/hotels \
  -H "Content-Type: application/json" \
  -d '{"name":"Ocean View Hotel","address":"123 Beachside Lane","location":"Goa"}'

# Enqueue room generation (ISO-8601 future dates)
curl -X POST http://localhost:3003/api/v1/room-generation \
  -H "Content-Type: application/json" \
  -d '{
    "roomCategoryId": 1,
    "startDate": "2027-01-01T00:00:00.000Z",
    "endDate": "2027-01-10T00:00:00.000Z",
    "priceOverride": 3500,
    "batchSize": 10
  }'
```

</details>

---

### NotificationService (`:3004`)

Base prefix: `/api/v1`

| Method | Endpoint | Validation | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/ping` | JSON body `{ "message": "..." }` | Ping check (`{ "message": "Pong!" }`) |
| `GET` | `/api/v1/ping/health` | — | Health check (`OK`) |

- **Queue Consumer**: Listens to Redis BullMQ queue `queue-mailer` for `payload:mail` jobs containing `{ to, subject, templateId, params }`.
- **Available Template**: `src/templates/mailer/welcome.hbs` (expects `name` and `appName`).

---

### ReviewService (`:8081`)

| Method | Endpoint | Validation | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/ping` | — | Health check (`"pong"`) |
| `POST` | `/reviews` | `{ user_id, booking_id, hotel_id, comment (1..1000), rating (1..5) }` | Create a review |
| `GET` | `/reviews` | — | List all active reviews (`deleted_at IS NULL`) |
| `GET` | `/reviews/{id}` | — | Get active review by ID |
| `PUT` | `/reviews/{id}` | `{ comment (1..1000), rating (1..5) }` | Update an active review |
| `DELETE` | `/reviews/{id}` | — | Soft-delete review (`deleted_at = CURRENT_TIMESTAMP`) |
| `GET` | `/reviews/user?user_id={id}` | Query `user_id` required | List reviews by user |
| `GET` | `/reviews/hotel?hotel_id={id}` | Query `hotel_id` required | List reviews by hotel |
| `GET` | `/reviews/booking?booking_id={id}` | Query `booking_id` required | List reviews by booking |

---

## Observability & Logging

- **Request Correlation IDs**: `BookingService`, `HotelService`, and `NotificationService` generate a UUID per request in `attachCorrelationIdMiddleware`, bind it to `req.headers['x-correlation-id']`, and store it in Node's `AsyncLocalStorage`.
- **Structured Rotating Logs**: Each Node.js service configures `winston` with JSON output including `correlationId` and writes daily rotated files to `logs/YYYY-MM-DD-app.log` (max `20m`, `14d` retention).
- **HTTP Request Logging**: `AuthInGo` and `ReviewService` use Chi's built-in `middleware.Logger`.

---

## Implementation Notes

The following behaviors are present directly in the current codebase and worth noting before extending or deploying:

1. **AuthInGo RBAC & Middleware Caveats**:
   - `RequireAllRoles` in `AuthInGo/db/repositories/user_roles.go` passes `strings.Join(roleNames, ",")` as a single SQL `IN (?)` parameter (works for 1 role like `"admin"`; multi-role checks should expand placeholders like `HasAnyRole` does).
   - `RateLimitMiddleware` (`AuthInGo/middlewares/rate_limiter.go`) and `RequestLogger` (`AuthInGo/middlewares/sample.go`) are implemented and commented out in `AuthInGo/router/router.go`.
   - `UserService.LoginUser` returns `"", nil` when a password does not match rather than an error, and `AuthInGo/Makefile` uses `MIGRATIONS_DIR` instead of `MIGRATIONS_FOLDER` in targets below `migrate-down`.
2. **HotelService Seeder vs. Latest Migration**:
   - Migration `20250802094115-remove-room-no-from-rooms.ts` drops `room_no` from `rooms`, while seeder `20250603065141-seed-hotels-rooms-data.ts` includes `room_no` in `bulkInsert('rooms', ...)`. Also, `HotelService/src/db/models/index.js` references `../../config/config.ts` while `.sequelizerc` points CLI operations to `src/config/sequelize.config.js`.
3. **BookingService Startup & Queue Payload**:
   - `BookingService/src/server.ts` enqueues a sample email job on startup (`templateId: "sample-template"`) for queue testing; `NotificationService` currently includes `welcome.hbs` under `src/templates/mailer/`.
   - `GET /api/v1/ping` across the three Express services uses `validateRequestBody(pingSchema)`, so hitting `GET /api/v1/ping/health` is recommended for body-less health probes.
