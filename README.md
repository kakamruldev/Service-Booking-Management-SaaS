# ServiceHub — Service Booking & Management Platform

A full-stack service marketplace where customers discover and book professional services, service providers manage their listings and bookings, and administrators oversee the platform.

**Project type:** Full-stack SaaS / Service Marketplace  
**Backend:** Node.js, Express.js, TypeScript, PostgreSQL  
**Mobile frontend:** Flutter, Dart, Riverpod, Dio  
**API style:** REST  
**API version:** `v1`

> This README is the implementation blueprint for the project. The endpoint examples describe the intended API contract; update them if your implementation changes.

---

## Table of Contents

- [1. Project Overview](#1-project-overview)
- [2. Goals and Learning Outcomes](#2-goals-and-learning-outcomes)
- [3. User Roles and Permissions](#3-user-roles-and-permissions)
- [4. Main Features](#4-main-features)
- [5. Technology Stack](#5-technology-stack)
- [6. System Architecture](#6-system-architecture)
- [7. Database Design](#7-database-design)
- [8. Project Structure](#8-project-structure)
- [9. API Standards](#9-api-standards)
- [10. API Endpoint Reference](#10-api-endpoint-reference)
  - [Authentication](#authentication)
  - [User Profile](#user-profile)
  - [Services](#services)
  - [Bookings](#bookings)
  - [Reviews](#reviews)
- [11. Booking Business Rules](#11-booking-business-rules)
- [12. Flutter Application Plan](#12-flutter-application-plan)
- [13. Environment Variables](#13-environment-variables)
- [14. Local Development Setup](#14-local-development-setup)
- [15. Testing Checklist](#15-testing-checklist)
- [16. Security and Production Checklist](#16-security-and-production-checklist)
- [17. Future Improvements](#17-future-improvements)
- [18. GitHub Repository Checklist](#18-github-repository-checklist)

---

## 1. Project Overview

ServiceHub connects customers with local service professionals. Customers can browse available services, view details, book appointments, track booking status, cancel eligible bookings, and leave reviews. Providers can publish and manage their services and process incoming bookings. Administrators have platform-wide oversight.

### Example use case

1. A customer creates an account and logs in.
2. The customer browses available AC repair services.
3. The customer opens a service detail page and chooses an appointment date and time.
4. The customer submits a booking.
5. The provider views the booking and accepts or rejects it.
6. The provider updates the booking as in progress and then completed.
7. The customer submits a review after completion.

### Project scope

The first release focuses on the core marketplace workflow and **17 REST API endpoints**. Payment gateway integration, push notifications, provider availability calendars, chat, and advanced analytics are planned extensions rather than unfinished promises in the MVP.

---

## 2. Goals and Learning Outcomes

This project is intended to demonstrate practical full-stack engineering skills:

- Designing RESTful APIs and a versioned API structure.
- Building authentication with JWT and password hashing.
- Implementing role-based access control (RBAC).
- Designing relational database tables and constraints.
- Writing validation, centralized error handling, and reusable middleware.
- Implementing booking workflows and transaction-safe business logic.
- Supporting search, filtering, sorting, and pagination.
- Connecting a Flutter application to a deployed backend.
- Writing API documentation and automated tests.
- Deploying and monitoring an application.

---

## 3. User Roles and Permissions

| Feature | Customer | Provider | Admin |
|---|---:|---:|---:|
| Register / login | Yes | Yes | Admin account provisioned securely |
| View and update own profile | Yes | Yes | Yes |
| Browse active services | Yes | Yes | Yes |
| Create a service | No | Yes | Yes |
| Update/delete own service | No | Yes | Yes |
| Create a booking | Yes | No | Administrative override only if explicitly implemented |
| View own bookings | Yes | Yes | All bookings |
| Change booking status | No | Assigned provider | All bookings |
| Cancel own eligible booking | Yes | No | All bookings |
| Submit a review | Yes, after completion | No | No |
| View service reviews | Yes | Yes | Yes |

**Role assignment:** Public registration must not allow a user to register as `admin`. A safe default is `customer`. Provider accounts can be provisioned through an admin-controlled process or an explicit provider onboarding workflow. For development, seed a provider and admin account using a secure seed script.

### Roles

- `customer`
- `provider`
- `admin`

---

## 4. Main Features

### Customer application

- Register and log in.
- View and edit profile.
- Browse, search, and filter services.
- View service details and provider information.
- Create a booking.
- View booking history and booking details.
- Cancel a booking when allowed.
- Review a completed service.

### Provider application

- Log in and manage profile.
- Create, edit, and delete owned services.
- View bookings for the provider's services.
- Accept, reject, start, and complete bookings through valid status transitions.
- View customer reviews for services.

### Admin capabilities

- View platform data through protected administrative access.
- Manage any service and booking.
- Review user and booking records.
- Admin-only actions must be authorized on the server, not merely hidden in the Flutter UI.

---

## 5. Technology Stack

### Backend

| Technology | Responsibility |
|---|---|
| Node.js | JavaScript runtime |
| Express.js | HTTP server and routing |
| TypeScript | Static typing |
| PostgreSQL | Relational database |
| `pg` (node-postgres) | PostgreSQL connection pool and parameterized queries |
| JWT | Access-token authentication |
| bcrypt | Password hashing |
| Zod | Request validation |
| dotenv | Environment configuration |
| Swagger / OpenAPI | API documentation |
| Jest or Vitest + Supertest | Automated API testing |

You can use Prisma instead of `pg` if you prefer an ORM. Pick one database access approach for the first implementation rather than mixing both.

### Flutter

| Technology | Responsibility |
|---|---|
| Flutter / Dart | Cross-platform app |
| Riverpod | State management |
| Dio | HTTP client |
| GoRouter | Navigation |
| Freezed / json_serializable | Optional model generation |
| Flutter Secure Storage | Secure token storage |

### Infrastructure

- PostgreSQL hosting: Neon, Supabase, or another managed PostgreSQL provider.
- Backend hosting: Render, Railway, or another Node.js-compatible host.
- Flutter delivery: Android build and, optionally, Flutter Web.
- GitHub: source control, issue tracking, and project documentation.

---

## 6. System Architecture

```text
                 ┌──────────────────────────┐
                 │      Flutter Client      │
                 │ Customer / Provider UI   │
                 └────────────┬─────────────┘
                              │ HTTPS + JSON
                              ▼
                 ┌──────────────────────────┐
                 │      Express API         │
                 │       /api/v1            │
                 └────────────┬─────────────┘
                              │
              ┌───────────────┼────────────────┐
              ▼               ▼                ▼
        Auth Middleware  Validation       Route Handlers
        JWT + RBAC       Zod               Controllers
                              │
                              ▼
                       Service Layer
                  Business rules / transactions
                              │
                              ▼
                       Repository Layer
                              │
                              ▼
                       PostgreSQL DB
```

### Suggested backend request flow

1. Request reaches the Express router.
2. Authentication middleware verifies the access token when required.
3. Authorization middleware checks the user's role.
4. Validation middleware validates parameters, query strings, and request body.
5. Controller calls the service layer.
6. Service layer applies business rules and database transactions.
7. Repository/database layer executes parameterized SQL.
8. A consistent JSON response is returned.

---

## 7. Database Design

Use PostgreSQL and create these core tables.

### 7.1 `users`

| Column | Type | Rules |
|---|---|---|
| id | UUID | Primary key |
| name | VARCHAR(100) | Not null |
| email | VARCHAR(255) | Unique, not null |
| password_hash | TEXT | Not null; never return in API |
| phone | VARCHAR(30) | Nullable |
| role | VARCHAR(20) | `customer`, `provider`, `admin` |
| created_at | TIMESTAMPTZ | Default current timestamp |
| updated_at | TIMESTAMPTZ | Default current timestamp |

### 7.2 `services`

| Column | Type | Rules |
|---|---|---|
| id | UUID | Primary key |
| provider_id | UUID | FK to `users.id` |
| title | VARCHAR(150) | Not null |
| description | TEXT | Not null |
| category | VARCHAR(80) | Not null |
| price | NUMERIC(10,2) | Must be >= 0 |
| duration_minutes | INTEGER | Must be > 0 |
| location | VARCHAR(255) | Not null |
| image_url | TEXT | Nullable |
| is_active | BOOLEAN | Default true |
| created_at | TIMESTAMPTZ | Default current timestamp |
| updated_at | TIMESTAMPTZ | Default current timestamp |

### 7.3 `bookings`

| Column | Type | Rules |
|---|---|---|
| id | UUID | Primary key |
| customer_id | UUID | FK to `users.id` |
| service_id | UUID | FK to `services.id` |
| provider_id | UUID | FK to `users.id` |
| scheduled_at | TIMESTAMPTZ | Not null |
| address | TEXT | Not null |
| notes | TEXT | Nullable |
| total_price | NUMERIC(10,2) | Snapshot of service price |
| status | VARCHAR(20) | Booking status |
| cancellation_reason | TEXT | Nullable |
| created_at | TIMESTAMPTZ | Default current timestamp |
| updated_at | TIMESTAMPTZ | Default current timestamp |

Suggested booking statuses:

- `pending`
- `accepted`
- `rejected`
- `in_progress`
- `completed`
- `cancelled`

### 7.4 `reviews`

| Column | Type | Rules |
|---|---|---|
| id | UUID | Primary key |
| booking_id | UUID | FK to `bookings.id`, unique |
| customer_id | UUID | FK to `users.id` |
| service_id | UUID | FK to `services.id` |
| rating | SMALLINT | Between 1 and 5 |
| comment | TEXT | Nullable |
| created_at | TIMESTAMPTZ | Default current timestamp |

### Relationships

```text
users (1) ───────── (many) services
  │                       │
  │                       │
  └────── (many) bookings ┘
              │
              │ (1)
              ▼
           reviews
```

More precisely:

- One provider can create many services.
- One customer can create many bookings.
- One service can receive many bookings.
- One booking can have at most one review.
- Each booking stores `provider_id` and `total_price` as booking-time snapshots.
- Use foreign keys and indexes to enforce data integrity and improve common queries.

### Recommended indexes and constraints

- Unique index on `users.email`.
- Index on `services.provider_id`.
- Index on `services.category`.
- Index on `services.is_active`.
- Index on `bookings.customer_id, created_at`.
- Index on `bookings.provider_id, scheduled_at`.
- Index on `bookings.service_id`.
- Unique constraint on `reviews.booking_id`.
- Check constraint on `services.price >= 0`.
- Check constraint on `reviews.rating BETWEEN 1 AND 5`.
- Check constraint on valid role and booking status values.

---

## 8. Project Structure

### Backend folder structure

```text
servicehub-backend/
├── src/
│   ├── app.ts
│   ├── server.ts
│   ├── config/
│   │   ├── env.ts
│   │   └── database.ts
│   ├── middlewares/
│   │   ├── authenticate.ts
│   │   ├── authorize.ts
│   │   ├── validateRequest.ts
│   │   ├── notFound.ts
│   │   └── errorHandler.ts
│   ├── modules/
│   │   ├── auth/
│   │   │   ├── auth.route.ts
│   │   │   ├── auth.controller.ts
│   │   │   ├── auth.service.ts
│   │   │   └── auth.validation.ts
│   │   ├── users/
│   │   ├── services/
│   │   ├── bookings/
│   │   └── reviews/
│   ├── shared/
│   │   ├── errors/
│   │   ├── responses/
│   │   ├── types/
│   │   └── utils/
│   └── database/
│       ├── migrations/
│       └── seeds/
├── tests/
├── docs/
│   └── openapi.yaml
├── .env.example
├── .gitignore
├── package.json
├── tsconfig.json
└── README.md
```

### Flutter folder structure

```text
servicehub_app/
├── lib/
│   ├── main.dart
│   ├── app/
│   │   ├── app.dart
│   │   ├── router.dart
│   │   └── theme/
│   ├── core/
│   │   ├── network/
│   │   │   ├── api_client.dart
│   │   │   └── api_endpoints.dart
│   │   ├── storage/
│   │   ├── errors/
│   │   └── constants/
│   ├── features/
│   │   ├── auth/
│   │   │   ├── data/
│   │   │   ├── domain/
│   │   │   └── presentation/
│   │   ├── profile/
│   │   ├── services/
│   │   ├── bookings/
│   │   └── reviews/
│   └── shared/
│       ├── widgets/
│       └── models/
├── test/
└── pubspec.yaml
```

---

## 9. API Standards

### Base URL

Local development:

```text
http://localhost:5000/api/v1
```

Production example:

```text
https://your-api-domain.com/api/v1
```

Replace the production example with your actual deployed URL.

### Request format

- Content type: `application/json`
- Authentication: `Authorization: Bearer <ACCESS_TOKEN>`
- Dates: ISO 8601 strings with timezone, preferably UTC.
- IDs: UUID strings.
- Currency: BDT in this project; store prices as PostgreSQL `NUMERIC`, not floating-point values.

### Standard success response

```json
{
  "success": true,
  "message": "Request completed successfully",
  "data": {
    "id": "a12b3456-7890-4abc-8def-1234567890ab"
  },
  "meta": null
}
```

### Standard paginated response

```json
{
  "success": true,
  "message": "Services retrieved successfully",
  "data": [],
  "meta": {
    "page": 1,
    "limit": 10,
    "total": 35,
    "totalPages": 4
  }
}
```

### Standard error response

```json
{
  "success": false,
  "message": "Validation failed",
  "errors": [
    {
      "field": "email",
      "message": "A valid email address is required"
    }
  ]
}
```

### HTTP status codes

| Code | Meaning |
|---|---|
| 200 | Successful request |
| 201 | Resource created |
| 400 | Invalid request or business-rule violation |
| 401 | Missing, invalid, or expired access token |
| 403 | Authenticated user lacks permission |
| 404 | Resource not found |
| 409 | Conflict, such as duplicate email |
| 422 | Semantically invalid input, if used consistently |
| 500 | Unexpected server error |

Choose a consistent policy for `400` versus `422` and use it throughout the API.

---

# 10. API Endpoint Reference

**MVP total: 17 endpoints**

All protected endpoints require:

```http
Authorization: Bearer <ACCESS_TOKEN>
```

The examples below use `localhost:5000`. Replace sample UUIDs and tokens with real values from your local database and login response.

## Authentication

### API 01 — Register

**POST** `/api/v1/auth/register`

**Access:** Public

**Purpose:** Create a customer account. Public registration must not accept an admin role. Provider onboarding should be a separate, protected process.

**Request body:**

```json
{
  "name": "Kamrul Hasan",
  "email": "kamrul@example.com",
  "password": "StrongPass123!",
  "phone": "+8801700000000"
}
```

**cURL example:**

```bash
curl -X POST http://localhost:5000/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Kamrul Hasan",
    "email": "kamrul@example.com",
    "password": "StrongPass123!",
    "phone": "+8801700000000"
  }'
```

**Success response — 201 Created:**

```json
{
  "success": true,
  "message": "Account created successfully",
  "data": {
    "user": {
      "id": "a12b3456-7890-4abc-8def-1234567890ab",
      "name": "Kamrul Hasan",
      "email": "kamrul@example.com",
      "phone": "+8801700000000",
      "role": "customer"
    }
  }
}
```

**Important validation:**

- Name is required.
- Email must be valid and unique.
- Password must meet the defined password policy.
- Hash the password with bcrypt before storing it.
- Never return `password` or `password_hash`.
- Never trust a public `role` field.

---

### API 02 — Login

**POST** `/api/v1/auth/login`

**Access:** Public

**Purpose:** Verify credentials and return an access token.

**Request body:**

```json
{
  "email": "kamrul@example.com",
  "password": "StrongPass123!"
}
```

**cURL example:**

```bash
curl -X POST http://localhost:5000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "kamrul@example.com",
    "password": "StrongPass123!"
  }'
```

**Success response — 200 OK:**

```json
{
  "success": true,
  "message": "Login successful",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.example.signature",
    "tokenType": "Bearer",
    "expiresIn": "1d",
    "user": {
      "id": "a12b3456-7890-4abc-8def-1234567890ab",
      "name": "Kamrul Hasan",
      "email": "kamrul@example.com",
      "role": "customer"
    }
  }
}
```

**Important validation:**

- Verify the password using bcrypt.
- Return `401` for invalid email/password without revealing which one was incorrect.
- JWT payload should contain the user's ID and role.
- Use an environment variable for the JWT secret.
- Set a sensible token expiry.

---

### API 03 — Get Current User

**GET** `/api/v1/auth/me`

**Access:** Authenticated users

**Purpose:** Return the profile of the user represented by the access token.

**cURL example:**

```bash
curl http://localhost:5000/api/v1/auth/me \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

**Success response — 200 OK:**

```json
{
  "success": true,
  "message": "Current user retrieved successfully",
  "data": {
    "id": "a12b3456-7890-4abc-8def-1234567890ab",
    "name": "Kamrul Hasan",
    "email": "kamrul@example.com",
    "phone": "+8801700000000",
    "role": "customer"
  }
}
```

**Important validation:**

- Verify token signature and expiry.
- Load the current user from the database if current account status/role must be enforced immediately.
- Return `401` for missing, malformed, invalid, or expired tokens.

---

## User Profile

### API 04 — Get My Profile

**GET** `/api/v1/users/profile`

**Access:** Authenticated users

**Purpose:** Retrieve the logged-in user's profile.

**cURL example:**

```bash
curl http://localhost:5000/api/v1/users/profile \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

**Success response — 200 OK:**

```json
{
  "success": true,
  "message": "Profile retrieved successfully",
  "data": {
    "id": "a12b3456-7890-4abc-8def-1234567890ab",
    "name": "Kamrul Hasan",
    "email": "kamrul@example.com",
    "phone": "+8801700000000",
    "role": "customer",
    "createdAt": "2026-12-09T08:00:00.000Z"
  }
}
```

---

### API 05 — Update My Profile

**PATCH** `/api/v1/users/profile`

**Access:** Authenticated users

**Purpose:** Update allowed profile fields for the logged-in user.

**Request body:**

```json
{
  "name": "Kamrul Hasan Updated",
  "phone": "+8801711111111"
}
```

**cURL example:**

```bash
curl -X PATCH http://localhost:5000/api/v1/users/profile \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Kamrul Hasan Updated",
    "phone": "+8801711111111"
  }'
```

**Success response — 200 OK:**

```json
{
  "success": true,
  "message": "Profile updated successfully",
  "data": {
    "id": "a12b3456-7890-4abc-8def-1234567890ab",
    "name": "Kamrul Hasan Updated",
    "email": "kamrul@example.com",
    "phone": "+8801711111111",
    "role": "customer"
  }
}
```

**Important validation:**

- Only allow explicitly permitted fields such as `name` and `phone`.
- Do not allow users to update their own `id`, `role`, or password through this endpoint.
- Use the authenticated user's ID, not an ID supplied by the client.
- Reject an empty update body.

---

## Services

### API 06 — Create Service

**POST** `/api/v1/services`

**Access:** Provider, Admin

**Purpose:** Publish a service listing.

**Request body:**

```json
{
  "title": "Professional AC Repair",
  "description": "AC inspection, servicing, and repair by an experienced technician.",
  "category": "AC Repair",
  "price": 1200,
  "durationMinutes": 90,
  "location": "Uttara, Dhaka",
  "imageUrl": "https://example.com/images/ac-repair.jpg"
}
```

**cURL example:**

```bash
curl -X POST http://localhost:5000/api/v1/services \
  -H "Authorization: Bearer PROVIDER_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Professional AC Repair",
    "description": "AC inspection, servicing, and repair by an experienced technician.",
    "category": "AC Repair",
    "price": 1200,
    "durationMinutes": 90,
    "location": "Uttara, Dhaka",
    "imageUrl": "https://example.com/images/ac-repair.jpg"
  }'
```

**Success response — 201 Created:**

```json
{
  "success": true,
  "message": "Service created successfully",
  "data": {
    "id": "b23c4567-8901-4bcd-8ef0-2345678901bc",
    "providerId": "c34d5678-9012-4cde-8f01-3456789012cd",
    "title": "Professional AC Repair",
    "category": "AC Repair",
    "price": "1200.00",
    "durationMinutes": 90,
    "location": "Uttara, Dhaka",
    "isActive": true
  }
}
```

**Important validation:**

- The provider ID must come from the authenticated token.
- Price must be zero or greater.
- Duration must be a positive integer.
- Validate image URLs if supplied.
- Do not accept `providerId` from the request body.

---

### API 07 — Get All Services

**GET** `/api/v1/services`

**Access:** Public

**Purpose:** Browse active services with search, filtering, sorting, and pagination.

**Supported query parameters:**

| Parameter | Example | Purpose |
|---|---|---|
| `search` | `AC repair` | Search title/description |
| `category` | `AC Repair` | Filter by category |
| `location` | `Uttara` | Filter by location |
| `minPrice` | `500` | Minimum price |
| `maxPrice` | `2000` | Maximum price |
| `sortBy` | `price` | Sort field |
| `sortOrder` | `asc` | `asc` or `desc` |
| `page` | `1` | Page number |
| `limit` | `10` | Items per page |

**Example URL:**

```text
GET /api/v1/services?search=AC&category=AC%20Repair&minPrice=500&maxPrice=2000&sortBy=price&sortOrder=asc&page=1&limit=10
```

**cURL example:**

```bash
curl "http://localhost:5000/api/v1/services?category=AC%20Repair&page=1&limit=10"
```

**Success response — 200 OK:**

```json
{
  "success": true,
  "message": "Services retrieved successfully",
  "data": [
    {
      "id": "b23c4567-8901-4bcd-8ef0-2345678901bc",
      "title": "Professional AC Repair",
      "category": "AC Repair",
      "price": "1200.00",
      "durationMinutes": 90,
      "location": "Uttara, Dhaka",
      "provider": {
        "id": "c34d5678-9012-4cde-8f01-3456789012cd",
        "name": "Rahim Service Center"
      }
    }
  ],
  "meta": {
    "page": 1,
    "limit": 10,
    "total": 1,
    "totalPages": 1
  }
}
```

**Important validation:**

- Return active services to public users.
- Validate and cap `limit` (for example, maximum 100).
- Whitelist sort fields; never interpolate arbitrary user input into SQL.
- Use parameterized SQL for search and filters.
- Use stable ordering when paginating.

---

### API 08 — Get Service Details

**GET** `/api/v1/services/:id`

**Access:** Public

**Purpose:** Retrieve one service and its provider summary.

**cURL example:**

```bash
curl http://localhost:5000/api/v1/services/b23c4567-8901-4bcd-8ef0-2345678901bc
```

**Success response — 200 OK:**

```json
{
  "success": true,
  "message": "Service retrieved successfully",
  "data": {
    "id": "b23c4567-8901-4bcd-8ef0-2345678901bc",
    "title": "Professional AC Repair",
    "description": "AC inspection, servicing, and repair by an experienced technician.",
    "category": "AC Repair",
    "price": "1200.00",
    "durationMinutes": 90,
    "location": "Uttara, Dhaka",
    "imageUrl": "https://example.com/images/ac-repair.jpg",
    "provider": {
      "id": "c34d5678-9012-4cde-8f01-3456789012cd",
      "name": "Rahim Service Center"
    },
    "isActive": true
  }
}
```

**Important validation:**

- Validate UUID format.
- Return `404` when the service does not exist or is not publicly visible.
- Do not expose private provider information.

---

### API 09 — Update Service

**PATCH** `/api/v1/services/:id`

**Access:** Service owner provider, Admin

**Purpose:** Update a service listing.

**Request body:**

```json
{
  "title": "Premium AC Repair and Servicing",
  "description": "Updated service description.",
  "price": 1500,
  "durationMinutes": 120
}
```

**cURL example:**

```bash
curl -X PATCH http://localhost:5000/api/v1/services/b23c4567-8901-4bcd-8ef0-2345678901bc \
  -H "Authorization: Bearer PROVIDER_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Premium AC Repair and Servicing",
    "description": "Updated service description.",
    "price": 1500,
    "durationMinutes": 120
  }'
```

**Success response — 200 OK:**

```json
{
  "success": true,
  "message": "Service updated successfully",
  "data": {
    "id": "b23c4567-8901-4bcd-8ef0-2345678901bc",
    "title": "Premium AC Repair and Servicing",
    "price": "1500.00",
    "durationMinutes": 120
  }
}
```

**Important validation:**

- Check that the service exists before checking ownership.
- A provider can update only their own service.
- Admin can update any service.
- Reject unknown fields and empty update bodies.
- Use a database update that only changes allowed columns.

---

### API 10 — Delete Service

**DELETE** `/api/v1/services/:id`

**Access:** Service owner provider, Admin

**Purpose:** Remove a service from public listings.

**cURL example:**

```bash
curl -X DELETE http://localhost:5000/api/v1/services/b23c4567-8901-4bcd-8ef0-2345678901bc \
  -H "Authorization: Bearer PROVIDER_ACCESS_TOKEN"
```

**Success response — 200 OK:**

```json
{
  "success": true,
  "message": "Service deactivated successfully",
  "data": {
    "id": "b23c4567-8901-4bcd-8ef0-2345678901bc",
    "isActive": false
  }
}
```

**Important validation:**

- Prefer soft deletion (`is_active = false`) so booking history remains valid.
- Check existence before ownership.
- A provider can deactivate only their own service.
- Existing bookings must remain accessible.

---

## Bookings

### API 11 — Create Booking

**POST** `/api/v1/bookings`

**Access:** Customer

**Purpose:** Book an active service.

**Request body:**

```json
{
  "serviceId": "b23c4567-8901-4bcd-8ef0-2345678901bc",
  "scheduledAt": "2027-01-15T04:00:00.000Z",
  "address": "House 12, Road 5, Sector 4, Uttara, Dhaka",
  "notes": "Please call before arriving."
}
```

**cURL example:**

```bash
curl -X POST http://localhost:5000/api/v1/bookings \
  -H "Authorization: Bearer CUSTOMER_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "serviceId": "b23c4567-8901-4bcd-8ef0-2345678901bc",
    "scheduledAt": "2027-01-15T04:00:00.000Z",
    "address": "House 12, Road 5, Sector 4, Uttara, Dhaka",
    "notes": "Please call before arriving."
  }'
```

**Success response — 201 Created:**

```json
{
  "success": true,
  "message": "Booking created successfully",
  "data": {
    "id": "d45e6789-0123-4def-9012-4567890123de",
    "customerId": "a12b3456-7890-4abc-8def-1234567890ab",
    "serviceId": "b23c4567-8901-4bcd-8ef0-2345678901bc",
    "providerId": "c34d5678-9012-4cde-8f01-3456789012cd",
    "scheduledAt": "2027-01-15T04:00:00.000Z",
    "address": "House 12, Road 5, Sector 4, Uttara, Dhaka",
    "totalPrice": "1500.00",
    "status": "pending"
  }
}
```

**Important business rules:**

- Customer ID comes from the authenticated user.
- Service must exist and be active.
- A customer cannot book their own service if they also own a provider account.
- Scheduled time must be in the future.
- Provider ID and price must be read from the service record, never trusted from the client.
- Save the booking in a transaction if multiple records or availability checks are involved.
- Prevent overlapping bookings when provider availability is implemented. For the MVP, clearly define the booking conflict policy and enforce it server-side.

---

### API 12 — Get My Bookings

**GET** `/api/v1/bookings`

**Access:** Customer, Provider, Admin

**Purpose:** Retrieve bookings relevant to the logged-in user.

**Supported query parameters:**

| Parameter | Example | Purpose |
|---|---|---|
| `status` | `pending` | Filter by status |
| `page` | `1` | Page number |
| `limit` | `10` | Items per page |
| `sortOrder` | `desc` | Sort by creation date |

**cURL example:**

```bash
curl "http://localhost:5000/api/v1/bookings?status=pending&page=1&limit=10" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

**Success response — 200 OK:**

```json
{
  "success": true,
  "message": "Bookings retrieved successfully",
  "data": [
    {
      "id": "d45e6789-0123-4def-9012-4567890123de",
      "status": "pending",
      "scheduledAt": "2027-01-15T04:00:00.000Z",
      "totalPrice": "1500.00",
      "service": {
        "id": "b23c4567-8901-4bcd-8ef0-2345678901bc",
        "title": "Premium AC Repair"
      },
      "customer": {
        "id": "a12b3456-7890-4abc-8def-1234567890ab",
        "name": "Kamrul Hasan"
      },
      "provider": {
        "id": "c34d5678-9012-4cde-8f01-3456789012cd",
        "name": "Rahim Service Center"
      }
    }
  ],
  "meta": {
    "page": 1,
    "limit": 10,
    "total": 1,
    "totalPages": 1
  }
}
```

**Important authorization rules:**

- Customer sees only bookings where `customer_id` matches their ID.
- Provider sees only bookings where `provider_id` matches their ID.
- Admin can see all bookings.
- Apply role-based filtering in the database query, not only in the frontend.

---

### API 13 — Get Booking Details

**GET** `/api/v1/bookings/:id`

**Access:** Booking customer, assigned provider, Admin

**Purpose:** Retrieve a booking and related service/customer/provider information.

**cURL example:**

```bash
curl http://localhost:5000/api/v1/bookings/d45e6789-0123-4def-9012-4567890123de \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

**Success response — 200 OK:**

```json
{
  "success": true,
  "message": "Booking retrieved successfully",
  "data": {
    "id": "d45e6789-0123-4def-9012-4567890123de",
    "status": "accepted",
    "scheduledAt": "2027-01-15T04:00:00.000Z",
    "address": "House 12, Road 5, Sector 4, Uttara, Dhaka",
    "notes": "Please call before arriving.",
    "totalPrice": "1500.00",
    "service": {
      "id": "b23c4567-8901-4bcd-8ef0-2345678901bc",
      "title": "Premium AC Repair"
    },
    "customer": {
      "id": "a12b3456-7890-4abc-8def-1234567890ab",
      "name": "Kamrul Hasan"
    },
    "provider": {
      "id": "c34d5678-9012-4cde-8f01-3456789012cd",
      "name": "Rahim Service Center"
    }
  }
}
```

**Important authorization rules:**

- Check whether the booking exists first.
- Return `404` if it does not exist.
- Then verify the caller is the customer, assigned provider, or admin.
- Return `403` for an existing booking the caller is not allowed to access.

---

### API 14 — Update Booking Status

**PATCH** `/api/v1/bookings/:id/status`

**Access:** Assigned Provider, Admin

**Purpose:** Process a booking through allowed status transitions.

**Request body:**

```json
{
  "status": "accepted"
}
```

**cURL example:**

```bash
curl -X PATCH http://localhost:5000/api/v1/bookings/d45e6789-0123-4def-9012-4567890123de/status \
  -H "Authorization: Bearer PROVIDER_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "status": "accepted"
  }'
```

**Success response — 200 OK:**

```json
{
  "success": true,
  "message": "Booking status updated successfully",
  "data": {
    "id": "d45e6789-0123-4def-9012-4567890123de",
    "status": "accepted",
    "updatedAt": "2027-01-10T09:30:00.000Z"
  }
}
```

**Allowed status transitions:**

| Current status | Allowed next status |
|---|---|
| `pending` | `accepted`, `rejected` |
| `accepted` | `in_progress` |
| `in_progress` | `completed` |
| `rejected` | No further transition |
| `completed` | No further transition |
| `cancelled` | No further transition |

**Important validation:**

- Provider can update only bookings assigned to them.
- Admin may override status if that policy is explicitly implemented.
- Reject invalid transitions with `400` or `409`.
- Use a conditional update or transaction to prevent concurrent status changes from overwriting each other.
- A customer must not use this endpoint to mark their own booking completed.

---

### API 15 — Cancel Booking

**PATCH** `/api/v1/bookings/:id/cancel`

**Access:** Booking customer, Admin

**Purpose:** Cancel a booking according to the cancellation policy.

**Request body:**

```json
{
  "reason": "I need to reschedule my appointment."
}
```

**cURL example:**

```bash
curl -X PATCH http://localhost:5000/api/v1/bookings/d45e6789-0123-4def-9012-4567890123de/cancel \
  -H "Authorization: Bearer CUSTOMER_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "reason": "I need to reschedule my appointment."
  }'
```

**Success response — 200 OK:**

```json
{
  "success": true,
  "message": "Booking cancelled successfully",
  "data": {
    "id": "d45e6789-0123-4def-9012-4567890123de",
    "status": "cancelled",
    "cancellationReason": "I need to reschedule my appointment."
  }
}
```

**Important validation:**

- Customer can cancel only their own booking.
- Admin can cancel any booking if permitted by policy.
- Define which statuses can be cancelled. A simple MVP policy allows cancellation only while `pending` or `accepted`.
- Completed, rejected, and already cancelled bookings cannot be cancelled again.
- Check existence before ownership.
- Apply the status change atomically.

---

## Reviews

### API 16 — Create Review

**POST** `/api/v1/reviews`

**Access:** Customer

**Purpose:** Submit a rating and comment after a completed booking.

**Request body:**

```json
{
  "bookingId": "d45e6789-0123-4def-9012-4567890123de",
  "rating": 5,
  "comment": "Excellent service. The technician was professional and arrived on time."
}
```

**cURL example:**

```bash
curl -X POST http://localhost:5000/api/v1/reviews \
  -H "Authorization: Bearer CUSTOMER_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "bookingId": "d45e6789-0123-4def-9012-4567890123de",
    "rating": 5,
    "comment": "Excellent service. The technician was professional and arrived on time."
  }'
```

**Success response — 201 Created:**

```json
{
  "success": true,
  "message": "Review submitted successfully",
  "data": {
    "id": "e56f7890-1234-4efa-8123-5678901234ef",
    "bookingId": "d45e6789-0123-4def-9012-4567890123de",
    "serviceId": "b23c4567-8901-4bcd-8ef0-2345678901bc",
    "customerId": "a12b3456-7890-4abc-8def-1234567890ab",
    "rating": 5,
    "comment": "Excellent service. The technician was professional and arrived on time."
  }
}
```

**Important validation:**

- Booking must exist.
- Booking must belong to the authenticated customer.
- Booking status must be `completed`.
- A booking can have only one review.
- Rating must be an integer between 1 and 5.
- Derive `customer_id` and `service_id` from the booking record, not the request body.
- Enforce one review per booking with a database unique constraint.

---

### API 17 — Get Service Reviews

**GET** `/api/v1/services/:id/reviews`

**Access:** Public

**Purpose:** Retrieve reviews for a service.

**Supported query parameters:**

- `page`
- `limit`
- `sortOrder` (`asc` or `desc`)

**cURL example:**

```bash
curl "http://localhost:5000/api/v1/services/b23c4567-8901-4bcd-8ef0-2345678901bc/reviews?page=1&limit=10"
```

**Success response — 200 OK:**

```json
{
  "success": true,
  "message": "Service reviews retrieved successfully",
  "data": [
    {
      "id": "e56f7890-1234-4efa-8123-5678901234ef",
      "rating": 5,
      "comment": "Excellent service. The technician was professional and arrived on time.",
      "customer": {
        "id": "a12b3456-7890-4abc-8def-1234567890ab",
        "name": "Kamrul Hasan"
      },
      "createdAt": "2027-01-16T08:30:00.000Z"
    }
  ],
  "meta": {
    "page": 1,
    "limit": 10,
    "total": 1,
    "totalPages": 1,
    "averageRating": 5
  }
}
```

**Important validation:**

- Validate service UUID.
- Return an empty list when a service has no reviews.
- Calculate average rating from actual reviews.
- Do not expose private customer information.

---

## 10.1 Endpoint Summary

| # | Method | Endpoint | Access |
|---:|---|---|---|
| 01 | POST | `/auth/register` | Public |
| 02 | POST | `/auth/login` | Public |
| 03 | GET | `/auth/me` | Authenticated |
| 04 | GET | `/users/profile` | Authenticated |
| 05 | PATCH | `/users/profile` | Authenticated |
| 06 | POST | `/services` | Provider, Admin |
| 07 | GET | `/services` | Public |
| 08 | GET | `/services/:id` | Public |
| 09 | PATCH | `/services/:id` | Owner Provider, Admin |
| 10 | DELETE | `/services/:id` | Owner Provider, Admin |
| 11 | POST | `/bookings` | Customer |
| 12 | GET | `/bookings` | Customer, Provider, Admin |
| 13 | GET | `/bookings/:id` | Booking parties, Admin |
| 14 | PATCH | `/bookings/:id/status` | Assigned Provider, Admin |
| 15 | PATCH | `/bookings/:id/cancel` | Booking Customer, Admin |
| 16 | POST | `/reviews` | Customer |
| 17 | GET | `/services/:id/reviews` | Public |

All endpoint paths above are relative to `/api/v1`.

---

## 11. Booking Business Rules

Booking logic is one of the most important parts of this project. Do not implement it as a simple insert operation.

### Booking creation workflow

1. Authenticate the customer.
2. Validate the request body.
3. Fetch the service and verify that it is active.
4. Get the provider ID and current service price from the database.
5. Validate the scheduled date/time.
6. Check the customer is not booking their own service.
7. Check the provider's booking conflict/availability policy.
8. Insert the booking with status `pending`.
9. Commit the transaction.
10. Return the created booking.

### Transaction guidance

Use a PostgreSQL transaction when multiple database operations must succeed or fail together:

```sql
BEGIN;

-- Read and validate the active service.
-- Apply the chosen availability/conflict protection.
-- Insert the booking using server-derived customer,
-- provider, and price values.

COMMIT;
```

If any step fails:

```sql
ROLLBACK;
```

Use a dedicated database client from the connection pool for the complete transaction. Do not execute transaction statements through unrelated pooled connections.

### Preventing double bookings

For a robust scheduling implementation, add a provider availability model in a later iteration. Define service duration, provider working hours, blocked periods, timezone handling, and the exact overlap rule. Enforce conflicts in the database or through transaction-safe locking; checking availability only in Flutter is not sufficient.

---

## 12. Flutter Application Plan

Build one Flutter application with role-aware navigation, or separate apps if you want to demonstrate distinct customer and provider experiences. The backend remains the same.

### Customer screens

1. Splash screen
2. Register screen
3. Login screen
4. Home / service discovery
5. Search and filter
6. Service details
7. Booking form
8. Booking confirmation
9. My bookings
10. Booking details
11. Profile
12. Review form

### Provider screens

1. Provider dashboard
2. My services
3. Create service
4. Edit service
5. Incoming bookings
6. Booking details
7. Update booking status
8. Reviews

### Admin interface

For the first release, admin access can be handled through protected API testing or a simple admin web dashboard. Do not claim to have built an admin dashboard until it exists.

### Flutter integration workflow

1. Configure the API base URL for development and production.
2. Create a Dio client with JSON headers and timeout settings.
3. Add an interceptor to attach the access token.
4. Store tokens using secure storage.
5. Create request/response models.
6. Implement repositories for auth, profile, services, bookings, and reviews.
7. Use Riverpod providers for loading, data, and error states.
8. Handle `401`, `403`, `404`, validation errors, and network failures.
9. Implement role-aware navigation.
10. Test the app against the deployed API.

### Example Dio client

```dart
import 'package:dio/dio.dart';

class ApiClient {
  ApiClient(String baseUrl)
      : dio = Dio(
          BaseOptions(
            baseUrl: baseUrl,
            connectTimeout: const Duration(seconds: 15),
            receiveTimeout: const Duration(seconds: 15),
            headers: {
              'Content-Type': 'application/json',
              'Accept': 'application/json',
            },
          ),
        );

  final Dio dio;
}
```

Add token injection through a secure-storage-backed interceptor. Avoid hardcoding access tokens in source code.

---

## 13. Environment Variables

Create `.env` locally and keep it out of Git.

### `.env.example`

```env
NODE_ENV=development
PORT=5000

DATABASE_URL=postgresql://USER:PASSWORD@HOST:5432/DATABASE

JWT_SECRET=replace_with_a_long_random_secret
JWT_EXPIRES_IN=1d

BCRYPT_SALT_ROUNDS=12

CLIENT_ORIGIN=http://localhost:3000
```

The exact database SSL settings depend on your PostgreSQL provider. Configure SSL explicitly according to the provider's current instructions.

Never commit real database credentials, JWT secrets, private keys, or production tokens.

---

## 14. Local Development Setup

### Prerequisites

- Node.js LTS
- npm
- PostgreSQL or a hosted PostgreSQL database
- Git
- Postman
- Flutter SDK
- Android Studio or another Flutter-supported IDE

### Backend setup

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/servicehub.git

# Enter the backend folder
cd servicehub/servicehub-backend

# Install dependencies
npm install

# Create your environment file
cp .env.example .env

# Run database migrations
npm run migrate

# Start development server
npm run dev
```

The migration command is a planned script name; configure it in `package.json` for your selected migration tool.

Example package scripts:

```json
{
  "scripts": {
    "dev": "tsx watch src/server.ts",
    "build": "tsc",
    "start": "node dist/server.js",
    "test": "vitest run",
    "test:watch": "vitest",
    "typecheck": "tsc --noEmit"
  }
}
```

### Flutter setup

```bash
cd servicehub_app

flutter pub get
flutter run
```

Set the API base URL to the backend address reachable from the device. For an Android emulator, `localhost` refers to the emulator itself; use the emulator's host-machine address or a deployed API URL.

---

## 15. Testing Checklist

Test every endpoint for success, invalid input, authentication, authorization, and missing resources.

### Authentication

- [ ] Register with valid data.
- [ ] Reject duplicate email.
- [ ] Reject invalid email and weak password.
- [ ] Confirm password is hashed in the database.
- [ ] Login with valid credentials.
- [ ] Reject invalid credentials.
- [ ] Reject missing, malformed, and expired JWTs.
- [ ] Confirm public registration cannot create an admin.

### Profile

- [ ] Retrieve own profile.
- [ ] Update allowed profile fields.
- [ ] Reject attempts to change role or ID.
- [ ] Reject empty update body.

### Services

- [ ] Provider creates a service.
- [ ] Customer cannot create a service.
- [ ] Public user can browse active services.
- [ ] Search and filters return correct results.
- [ ] Pagination and sorting work.
- [ ] Provider cannot update another provider's service.
- [ ] Provider cannot deactivate another provider's service.
- [ ] Admin can perform authorized administrative actions.

### Bookings

- [ ] Customer can book an active service.
- [ ] Provider cannot create a customer booking.
- [ ] Inactive/nonexistent service is rejected.
- [ ] Past appointment time is rejected.
- [ ] Price and provider are derived from the database.
- [ ] Customer sees only their bookings.
- [ ] Provider sees only assigned bookings.
- [ ] Unrelated user receives `403`.
- [ ] Invalid status transition is rejected.
- [ ] Cancellation follows the policy.
- [ ] Concurrent booking requests do not violate availability rules.

### Reviews

- [ ] Customer can review a completed booking.
- [ ] Customer cannot review another customer's booking.
- [ ] Customer cannot review a non-completed booking.
- [ ] Duplicate review is rejected.
- [ ] Rating outside 1–5 is rejected.
- [ ] Public review listing and average rating work.

---

## 16. Security and Production Checklist

- [ ] Hash passwords with bcrypt.
- [ ] Keep JWT secret in environment variables.
- [ ] Verify token signature, expiry, and expected claims.
- [ ] Use authentication and role authorization middleware.
- [ ] Validate all request bodies, params, and query strings.
- [ ] Use parameterized SQL queries.
- [ ] Never trust client-supplied ownership IDs or prices.
- [ ] Apply rate limiting to authentication endpoints.
- [ ] Configure CORS for known client origins.
- [ ] Use HTTPS in production.
- [ ] Do not return password hashes or private user data.
- [ ] Use database constraints for important invariants.
- [ ] Add centralized error handling and structured logging.
- [ ] Keep secrets out of Git and logs.
- [ ] Back up production database data.
- [ ] Test production environment variables and migrations.
- [ ] Add health-check and monitoring support.

---

## 17. Future Improvements

After the 17-endpoint MVP works reliably, expand it in stages.

### Stage 2 — Scheduling and payments

- Provider availability and working hours.
- Available appointment slot API.
- Payment initiation and payment verification.
- Payment history and refunds.
- Booking rescheduling.

### Stage 3 — Engagement

- Push notifications.
- Email notifications.
- In-app notification history.
- Customer/provider chat.
- Favorites and saved services.

### Stage 4 — Business intelligence

- Provider earnings dashboard.
- Admin analytics.
- Revenue reports.
- Booking conversion metrics.
- Service performance metrics.

### Possible future endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/v1/providers/:id/availability` | View provider availability |
| PUT | `/api/v1/providers/availability` | Configure working hours |
| POST | `/api/v1/payments/checkout` | Start payment |
| POST | `/api/v1/payments/webhook` | Receive verified payment event |
| GET | `/api/v1/notifications` | List notifications |
| PATCH | `/api/v1/notifications/:id/read` | Mark notification as read |
| GET | `/api/v1/admin/analytics` | Admin analytics |

Payment webhooks must verify the payment provider's signature. Never trust a payment-success response sent directly by the mobile client.

---

## 18. GitHub Repository Checklist

Before publishing:

- [ ] Add backend source code.
- [ ] Add Flutter source code.
- [ ] Add `.env.example`, not `.env`.
- [ ] Add database migrations and safe seed instructions.
- [ ] Add API documentation / Postman collection.
- [ ] Add screenshots of the working Flutter app.
- [ ] Add backend deployment URL.
- [ ] Add a short demo video or GIF.
- [ ] Add tests and test instructions.
- [ ] Add license information if you choose to publish a license.
- [ ] Remove secrets, personal data, and local build artifacts.

### Suggested repository layout

```text
servicehub/
├── servicehub-backend/
├── servicehub_app/
├── docs/
│   ├── database-erd.png
│   ├── api-documentation.md
│   └── screenshots/
├── postman/
│   └── ServiceHub.postman_collection.json
├── README.md
└── LICENSE
```

### Suggested GitHub repository description

```text
A full-stack service booking platform built with Node.js,
Express, TypeScript, PostgreSQL, and Flutter.
Includes JWT authentication, role-based access control,
service management, booking workflows, and customer reviews.
```

### Suggested resume entry

Use this only after implementing the described features:

**ServiceHub — Service Booking & Management Platform**  
*Full-Stack Developer | Node.js, Express.js, TypeScript, PostgreSQL, Flutter*

- Built a role-based service marketplace for customers, providers, and administrators.
- Designed and implemented 17 REST API endpoints with JWT authentication, request validation, and PostgreSQL.
- Developed service discovery, provider service management, booking workflows, and customer reviews.
- Integrated the backend with a Flutter application using Dio and Riverpod.
- Implemented transaction-safe booking operations, ownership checks, API testing, and deployment.

Add real performance metrics only after measuring them.

---

## Development Recommendation

Build this project in the following order:

1. Database schema and migrations.
2. Backend configuration and database connection.
3. Authentication and role-based access control.
4. Profile APIs.
5. Service APIs.
6. Booking APIs and transaction handling.
7. Review APIs.
8. Postman testing and Swagger documentation.
9. Backend deployment.
10. Flutter UI and API integration.
11. End-to-end testing and demo.

**The goal is not simply to finish 17 endpoints. The goal is to make all 17 endpoints secure, tested, documented, and usable by a real Flutter application.**
