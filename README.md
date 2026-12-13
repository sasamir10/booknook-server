# BookNook Backend API

A REST API for BookNook, a shared library where readers can discover books, contribute titles, and borrow and return available copies. The backend uses Express and MongoDB, verifies Better Auth-compatible JWTs, and protects book ownership and inventory operations with request validation and database transactions.

[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Zod](https://img.shields.io/badge/Zod-3E67B1?style=for-the-badge&logo=zod&logoColor=white)](https://zod.dev/)

**Live API:** [BookNook Books API](https://booknook-server-sudl.onrender.com/books)  
**Client Repository:** [booknook-client](https://github.com/sasamir10/booknook-client)

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Data & Routing](#data--routing)
- [API Integration](#api-integration)
- [Testing](#testing)
- [Author](#author)

## Features

### Book Catalogue & Discovery

- **Shared Catalogue:** List books and retrieve an individual book by its MongoDB ID.
- **Search & Filtering:** Search by title or author and filter by category. Results are ordered newest first.
- **Contributor Books:** Authenticated users can request only the books they contributed with `GET /books?mine=true`.
- **Validated Book Details:** Book titles, authors, categories, cover URLs, descriptions, and copy totals are validated before storage.

### Book Contributions & Inventory

- **Add a Book:** Authenticated readers can contribute a book. The API records contributor identity and initializes available copies from the total.
- **Owner-only Changes:** Only the contributor can update or delete a book.
- **Inventory-safe Updates:** Changing the total copy count preserves active loans and rejects a total below the number of borrowed copies.
- **Active Loan Protection:** A book cannot be deleted while it has active borrows.

### Borrowing & Returns

- **Borrow Available Copies:** Authenticated readers can borrow a book when copies are available and their account has an email address.
- **Duplicate Borrow Prevention:** A reader cannot hold multiple active borrows for the same book.
- **Return Processing:** Readers can return their own active loans; available inventory is restored.
- **Transaction-backed Updates:** Borrow, return, inventory update, and guarded deletion operations use MongoDB transactions.
- **Configurable Loan Period:** Return dates are calculated from `BORROW_DURATION_DAYS` (7 days by default).

### Authentication & API Behavior

- **JWT Authentication:** Verify Better Auth-compatible bearer JWTs against a remote JWKS endpoint.
- **Ownership Checks:** Book edits, book deletion, and borrow returns are restricted to the associated user.
- **Request Validation:** Zod validates request bodies, query parameters, and environment settings.
- **CORS Restrictions:** Browser requests are limited to the configured client origin, with localhost support in development.
- **Consistent JSON Responses:** Success and error responses use a `success` flag and, where applicable, `data`, `message`, or both.

## Tech Stack

- **Runtime:** Node.js
- **Framework:** Express 5
- **Language:** TypeScript 5
- **Database:** MongoDB with the official MongoDB Node.js driver
- **Authentication:** Better Auth-compatible JWT verification with `jose`
- **Validation:** Zod
- **Middleware:** `cors`, Express JSON body parser, and custom authentication/error middleware
- **Environment Configuration:** `dotenv` and Zod validation
- **Development Tools:** npm, `tsx`, TypeScript, ESLint, and Node.js test runner

## Getting Started

### Prerequisites

- Node.js and npm
- A MongoDB replica set or sharded cluster that supports transactions
- A Better Auth application that issues JWTs and exposes its JWKS endpoint

> **Important:** A standalone MongoDB server is not sufficient. The API checks for a replica set or sharded cluster at startup because borrowing, returning, inventory updates, and guarded deletion use transactions.

### Installation

Clone the backend repository and navigate to the project directory:

```bash
git clone https://github.com/sasamir10/booknook-server.git
cd booknook-server
```

Install dependencies with npm:

```bash
npm install
```

Create a local environment file from the supplied template:

```bash
cp .env.example .env
```

On Windows PowerShell, use:

```powershell
Copy-Item .env.example .env
```

Configure the values described below in `.env`. Do not commit `.env` or share files containing credentials.

### Environment Variables

| Variable | Required | Description |
| --- | --- | --- |
| `NODE_ENV` | Yes | Runtime mode: `development`, `test`, or `production`. |
| `PORT` | No | HTTP port. Defaults to `4000`; must be a positive integer. |
| `MONGODB_URI` | Yes | MongoDB connection URI using `mongodb://` or `mongodb+srv://`. The server must support transactions. |
| `DB_NAME` | Yes | MongoDB database name; up to 63 characters using letters, numbers, underscores, or hyphens. |
| `BETTER_AUTH_URL` | Yes | Origin of the Better Auth application. Must be an HTTPS origin in production. |
| `CLIENT_URL` | Production only | Allowed frontend origin. Defaults to `http://localhost:3000` outside production; in production it must be HTTPS and match `BETTER_AUTH_URL`. |
| `BORROW_DURATION_DAYS` | No | Loan period in whole days, from 1 to 90. Defaults to `7`. |
| `MONGODB_DNS_SERVERS` | No | Optional comma-separated DNS resolver IPs. Applied only in development. |

**Environment variable notes:**

- Set `NODE_ENV` explicitly to `development`, `test`, or `production`; the server does not infer it.
- `MONGODB_URI` and `DB_NAME` are both required. The URI may point to a local replica set or a remote MongoDB deployment.
- `BETTER_AUTH_URL` is used both as the JWT issuer/audience and as the base for the JWKS URL at `/api/auth/jwks`.
- In production, `CLIENT_URL` and `BETTER_AUTH_URL` must be the same HTTPS origin.
- `MONGODB_DNS_SERVERS` is an optional development-only workaround. If provided in development, each comma-separated value must be an IP address.

### Run Locally

Start the development server with automatic reload:

```bash
npm run dev
```

The API listens on the configured port (4000 by default). Its main resources are available at:

```text
http://localhost:4000/books
http://localhost:4000/borrows
```

The API does not define a separate landing page at `/`.

## Project Structure

```text
booknook-server/
├── scripts/                       # Test runner scripts and test setup.
│   ├── run-tests.cjs              # Runs the selected Node.js test suites.
│   └── test-preload.cjs           # Test runtime compatibility setup.
├── src/                            # Backend application source.
│   ├── config/                     # Environment, database, CORS, and DNS configuration.
│   │   ├── cors.test.ts            # Tests allowed CORS origins.
│   │   ├── cors.ts                 # CORS origin policy.
│   │   ├── db.ts                   # MongoDB connection and indexes.
│   │   ├── development-dns.test.ts # Tests development DNS configuration.
│   │   ├── development-dns.ts      # Optional development DNS resolver setup.
│   │   ├── env-validation.test.ts  # Tests environment validation.
│   │   ├── env-validation.ts       # Environment schema and validation.
│   │   └── env.ts                  # Loads and exports validated environment.
│   ├── controllers/                # HTTP request handlers and response mapping.
│   │   ├── books.controller.ts     # Book endpoint handlers.
│   │   └── borrows.controller.ts  # Borrow and return handlers.
│   ├── middleware/                 # JWT authentication and centralized errors.
│   │   ├── errorHandler.ts         # Not-found and error responses.
│   │   └── verifyJWT.ts            # JWT verification and conditional auth.
│   ├── routes/                     # Books and borrowing endpoint definitions.
│   │   ├── books.routes.ts         # Book routes.
│   │   └── borrows.routes.ts      # Borrow and return routes.
│   ├── services/                   # Database operations and business rules.
│   │   ├── books.service.ts        # Catalogue, ownership, and inventory logic.
│   │   └── borrows.service.ts     # Active borrow and return logic.
│   ├── types/                      # Domain and Express request types.
│   │   ├── domain.ts               # MongoDB documents and API response types.
│   │   └── express.d.ts            # Authenticated request type extension.
│   ├── utils/                      # Shared application and inventory helpers.
│   │   ├── app-error.ts            # HTTP-aware application error.
│   │   └── inventory.ts            # Inventory consistency calculation.
│   ├── validators/                 # Zod request schemas.
│   │   ├── schemas.test.ts         # Tests request schemas and inventory rules.
│   │   └── schemas.ts              # Body and query validation schemas.
│   └── server.ts                   # Express setup and server startup.
├── .env.example                    # Environment variable template.
├── .gitignore                      # Excludes local and generated files.
├── eslint.config.mjs               # ESLint configuration.
├── package-lock.json               # Locked npm dependency versions.
├── package.json                    # Dependencies and npm scripts.
├── README.md                       # Project documentation.
└── tsconfig.json                   # TypeScript compiler configuration.
```
## Data & Routing

### Book and Borrow Data

The API stores data in MongoDB collections named `books` and `borrows`. Collections are accessed using the MongoDB Node.js driver; the project does not use Mongoose models.

The `books` collection contains:

- Title, author, category, HTTPS cover image URL, and description
- Contributor user ID, name, and email
- Total and currently available copy counts
- `createdAt` and `updatedAt` timestamps

Book API responses omit the contributor's user ID and email. The contributor's name is included.

The `borrows` collection contains:

- `bookId`, plus a snapshot of the book title and cover image
- Borrowing user's ID and email
- `borrowDate` and calculated `returnDate`

Borrow documents represent active loans only. Returning a book removes its borrow document, so returned loan history is not retained.

Indexes are created at startup for newest book listings and contributor book listings, borrow lookups by user/date and book, and a unique `(bookId, userId)` pair to prevent duplicate active loans.

### API Routes

All paths are relative to the API base URL.

| Method | Endpoint | Description | Access |
| --- | --- | --- | --- |
| `GET` | `/books` | List the shared catalogue; supports filters below. | Public by default |
| `GET` | `/books/:id` | Retrieve one book by its ID. | JWT required |
| `POST` | `/books` | Add a book to the catalogue. | JWT required |
| `PATCH` | `/books/:id` | Update a contributed book. | Owner only |
| `DELETE` | `/books/:id` | Delete a contributed book with no active loans. | Owner only |
| `POST` | `/borrows` | Borrow an available book. | JWT required |
| `GET` | `/borrows` | List the signed-in user's active borrows. | JWT required |
| `DELETE` | `/borrows/:id` | Return one of the user's active borrows. | Borrower only |

`GET /books` accepts these query parameters:

| Parameter | Accepted value | Description |
| --- | --- | --- |
| `mine` | `true` or `false` | When `true`, requires a JWT and lists only books contributed by the signed-in user. |
| `limit` | Integer from 1 to 1000 | Maximum number of returned books. Omitted means no explicit limit. |
| `category` | `Fiction`, `Science`, `History`, `Kids`, or `Others` | Filters by book category. |
| `search` | Up to 100 characters | Case-insensitive search across title and author. |
| `sort` | `newest` | Accepted value; the service always sorts newest first. |

Book creation accepts the following JSON fields. Ownership, timestamps, and available copies are assigned by the server; unsupported fields are rejected.

| Field | Type | Validation |
| --- | --- | --- |
| `title` | String | Required; 1–160 characters after trimming. |
| `author` | String | Required; 1–120 characters after trimming. |
| `category` | String | Required; one of the supported categories. |
| `image` | String | Required; valid HTTPS URL, up to 2,048 characters. |
| `description` | String | Required; 10–1,200 characters after trimming. |
| `totalCopies` | Number | Required; integer from 1 to 10,000. |

Updates accept one or more of these fields. The new total copy count cannot be less than the number currently borrowed.

### Authentication

Protected endpoints require a Better Auth-compatible JWT in the `Authorization` header:

```http
Authorization: Bearer <token>
```

The API fetches keys from `${BETTER_AUTH_URL}/api/auth/jwks`. JWT issuer and audience must match `BETTER_AUTH_URL`. The token subject identifies the user. Book changes are limited to the contributor, and a borrow can be returned only by its borrower. The backend does not implement role-based access control or issue tokens; sign-in and token issuance are handled by the connected authentication application.

### Borrowing & Inventory

Borrow a book with `POST /borrows` and a JSON body containing its MongoDB ObjectId:

```json
{
  "bookId": "507f1f77bcf86cd799439011"
}
```

The signed-in account must include an email claim. The server checks that the book exists, the user has no existing active borrow for it, and at least one copy is available. Within a transaction, it decrements available copies and creates the borrow record. `returnDate` is calculated by adding `BORROW_DURATION_DAYS` to the borrow date.

Return an active borrow with `DELETE /borrows/:id`, where `:id` is the borrow record's ID. Within a transaction, the server restores one available copy and deletes the active borrow record. A book cannot be deleted while active borrow records reference it.

### Response Format & Error Handling

Successful responses use JSON with `success: true`. Resource responses include `data`; create and update operations also include a `message`.

```json
{
  "success": true,
  "data": []
}
```

Errors use the following format:

```json
{
  "success": false,
  "message": "A description of the error."
}
```

Common status codes include `400` for invalid input, `401` for missing or invalid authentication, `403` for ownership violations, `404` for missing resources or routes, `409` for inventory or duplicate-borrow conflicts, and `500` for unexpected server errors. Unexpected error details are logged only outside production; the client receives a generic message for server errors.

## API Integration

The separate Next.js client communicates with this backend over HTTP using JSON. Protected requests include a bearer JWT. Browser origins are restricted by CORS to `CLIENT_URL`; in development, `http://localhost:3000` is also allowed. CORS credentials are disabled.

### API Endpoints

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/books` | Fetch the catalogue with optional category, search, limit, and contributor filters. |
| `GET` | `/books/:id` | Fetch an individual book. |
| `POST` | `/books` | Submit a book contribution. |
| `PATCH` | `/books/:id` | Update a contributed book. |
| `DELETE` | `/books/:id` | Remove a contributed book with no active loans. |
| `POST` | `/borrows` | Borrow a book using `{ "bookId": "<book-id>" }`. |
| `GET` | `/borrows` | Fetch the signed-in user's active borrows. |
| `DELETE` | `/borrows/:id` | Return an active borrow. |

### External Services

| Service | Purpose |
| --- | --- |
| MongoDB | Stores books and active borrow records; transactions keep inventory and borrow changes consistent. |
| Better Auth JWKS endpoint | Supplies public signing keys for validating bearer JWTs. |

Book cover images are provided as HTTPS URLs by the client. This backend does not upload or host image files.

## Testing

Run the automated test suite:

```bash
npm test
```

The test runner covers request validation, inventory calculations, environment validation, CORS rules, and development DNS configuration.

Run ESLint:

```bash
npm run lint
```

Check TypeScript without generating build output:

```bash
npm run typecheck
```

Create a production build:

```bash
npm run build
```

Start the compiled production server:

```bash
npm start
```

## Author

**Sabbir Ahmed Samir**

- GitHub: [@sasamir10](https://github.com/sasamir10)
- LinkedIn: [Sabbir Ahmed Samir](https://www.linkedin.com/in/sabbirahmed10)
