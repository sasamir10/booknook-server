# BookNook - Backend API

BookNook is a web-based library management platform where readers can discover books, contribute titles to a shared collection, and borrow and return available books. This repository contains the Express.js REST API that powers the platform's book catalogue, book management, borrowing, and return operations.

**Live API:** [BookNook Books API](https://booknook-server-sudl.onrender.com/books)  
**Live Application:** [BookNook](https://yourbook-nook.vercel.app/)  
**Client Repository:** [booknook-client](https://github.com/sasamir10/booknook-client)

---

## Features

- **Book Management:** Create, retrieve, update, and delete book entries.
- **Book Discovery:** Retrieve the shared book collection and individual book details.
- **Search and Filtering:** Search books by title or author and filter by category.
- **Ownership Protection:** Restrict book updates and deletion to the user who contributed the book.
- **JWT Authentication:** Verify Better Auth-issued JWTs for protected API operations.
- **Borrowing:** Allow authenticated readers to borrow available books.
- **Return Management:** Process book returns and restore available inventory.
- **Duplicate Borrow Prevention:** Prevent a reader from having multiple active borrow records for the same book.
- **Inventory Validation:** Keep total and available copy counts consistent, including when a book's total inventory is updated.
- **Database Transactions:** Use MongoDB transactions to keep borrowing and return operations consistent.
- **Request Validation:** Validate request bodies and query parameters with Zod.
- **CORS Configuration:** Restrict browser-based requests to the configured client origin.

## Tech Stack

| Area                  | Technologies                      |
| --------------------- | --------------------------------- |
| **Runtime**           | Node.js                           |
| **Backend Framework** | Express.js 5                      |
| **Language**          | TypeScript 5                      |
| **Database**          | MongoDB, MongoDB Node.js Driver 6 |
| **Authentication**    | Better Auth JWT, JOSE             |
| **Validation**        | Zod 4                             |
| **Package Manager**   | pnpm                              |
| **Deployment**        | Render                            |

## Getting Started

### Prerequisites

Make sure the following tools and services are available:

- **Node.js 20.9 or later**
- **pnpm**
- **Git**
- **MongoDB:** A replica-set or sharded deployment that supports transactions

> **Important:** BookNook uses MongoDB transactions for borrowing, returning, and inventory updates. A standalone MongoDB server is not sufficient; use a replica set or sharded cluster. The server checks this requirement during startup.

### Installation

Clone the backend repository and install its dependencies:

```bash
git clone https://github.com/sasamir10/booknook-server.git
cd booknook-server
pnpm install
```

Create a local environment file from the supplied example:

```bash
cp .env.example .env
```

On Windows PowerShell, use:

```powershell
Copy-Item .env.example .env
```

Open `.env` and configure the values described below. Do not commit `.env` or share files containing credentials.

### Environment Variables

| Variable               | Required               | Description                                                                                                                                         |
| ---------------------- | ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `NODE_ENV`             | Yes                    | Application environment. Accepted values: `development`, `test`, or `production`.                                                                   |
| `PORT`                 | No                     | Port used by the API server. Defaults to `4000`.                                                                                                    |
| `MONGODB_URI`          | Yes                    | MongoDB connection URI. Supports `mongodb://` and `mongodb+srv://` connection strings. The deployment must support transactions.                    |
| `DB_NAME`              | Yes                    | MongoDB database name.                                                                                                                              |
| `BETTER_AUTH_URL`      | Yes                    | Origin of the Better Auth application. In production, it must use HTTPS.                                                                            |
| `CLIENT_URL`           | Required in production | Allowed frontend origin for CORS. Defaults to `http://localhost:3000` in development. In production, it must use HTTPS and match `BETTER_AUTH_URL`. |
| `BORROW_DURATION_DAYS` | No                     | Borrowing period in days. Defaults to `7`; accepted values are from `1` to `90`.                                                                    |
| `MONGODB_DNS_SERVERS`  | No                     | Optional, development-only comma-separated list of DNS resolver IP addresses. It is ignored outside development.                                    |

For local development, the environment values can look like this:

```env
NODE_ENV=development
PORT=4000
MONGODB_URI=mongodb://127.0.0.1:27017/booknook?replicaSet=rs0
DB_NAME=booknook
BETTER_AUTH_URL=http://localhost:3000
CLIENT_URL=http://localhost:3000
BORROW_DURATION_DAYS=7
```

The local MongoDB connection example assumes that MongoDB is configured as a replica set named `rs0`. Update the URI to match your own MongoDB setup. `MONGODB_DNS_SERVERS` is only needed when a development environment requires a custom DNS resolver.

### Run Locally

Start the backend development server:

```bash
pnpm dev
```

The API will be available at:

```text
http://localhost:4000
```

The main resource endpoints are `/books` and `/borrows`. The API does not expose a separate landing page at the base URL.

### Production Build

Compile the TypeScript source and start the production server:

```bash
pnpm build
pnpm start
```

The build output is generated in the `dist/` directory.

## Project Structure

```text
booknook-server/
├── scripts/
│   ├── run-tests.cjs                 # Runs the automated test suites
│   └── test-preload.cjs              # Test environment setup
├── src/
│   ├── config/
│   │   ├── cors.test.ts              # CORS behavior tests
│   │   ├── cors.ts                   # CORS origin validation
│   │   ├── db.ts                     # MongoDB connection, indexes, and transaction support
│   │   ├── development-dns.test.ts   # Development DNS tests
│   │   ├── development-dns.ts        # Optional development DNS configuration
│   │   ├── env-validation.test.ts    # Environment validation tests
│   │   ├── env.ts                    # Environment loading
│   │   └── env-validation.ts         # Environment variable validation
│   ├── controllers/
│   │   ├── books.controller.ts       # Book request handlers
│   │   └── borrows.controller.ts     # Borrowing request handlers
│   ├── middleware/
│   │   ├── errorHandler.ts            # Centralized API error handling
│   │   └── verifyJWT.ts              # Better Auth JWT verification
│   ├── routes/
│   │   ├── books.routes.ts           # Book endpoints
│   │   └── borrows.routes.ts         # Borrowing endpoints
│   ├── services/
│   │   ├── books.service.ts          # Book and inventory operations
│   │   └── borrows.service.ts        # Borrow and return operations
│   ├── types/
│   │   ├── domain.ts                 # Domain and response types
│   │   └── express.d.ts              # Express request type extensions
│   ├── utils/
│   │   ├── app-error.ts              # Application error type
│   │   └── inventory.ts              # Inventory consistency rules
│   ├── validators/
│   │   ├── schemas.test.ts           # Request schema and inventory tests
│   │   └── schemas.ts                # Zod request schemas
│   └── server.ts                     # Express application and server startup
├── .env.example                      # Environment variable template
├── .gitignore
├── package.json
├── pnpm-lock.yaml
└── tsconfig.json
```

## API Documentation

All endpoint paths below are relative to the API base URL.

### Base URLs

| Environment    | Base URL                                    |
| -------------- | ------------------------------------------- |
| **Local**      | `http://localhost:4000`                     |
| **Production** | `https://booknook-server-sudl.onrender.com` |

### Authentication

Protected endpoints require a valid Better Auth-issued JWT in the `Authorization` header:

```http
Authorization: Bearer <token>
```

The API verifies tokens using the Better Auth JSON Web Key Set (JWKS) endpoint at `${BETTER_AUTH_URL}/api/auth/jwks`. The token issuer and audience must match `BETTER_AUTH_URL`.

### Endpoints

| Method   | Endpoint       | Description                            | Access   |
| -------- | -------------- | -------------------------------------- | -------- |
| `GET`    | `/books`       | Retrieve the book collection           | Public\* |
| `GET`    | `/books/:id`   | Retrieve a book by its ID              | Private  |
| `POST`   | `/books`       | Add a book to the collection           | Private  |
| `PATCH`  | `/books/:id`   | Update a book you contributed          | Private  |
| `DELETE` | `/books/:id`   | Delete a book you contributed          | Private  |
| `POST`   | `/borrows`     | Borrow an available book               | Private  |
| `GET`    | `/borrows`     | Retrieve your active borrowing records | Private  |
| `DELETE` | `/borrows/:id` | Return a borrowed book                 | Private  |

`*` `GET /books` is public by default. Supplying `?mine=true` requires authentication and returns only books contributed by the authenticated user.

### Book Listing Query Parameters

The `GET /books` endpoint supports the following query parameters:

| Parameter  | Accepted value                                    | Description                                                                                 |
| ---------- | ------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `mine`     | `true` or `false`                                 | Set to `true` to retrieve only books contributed by the authenticated user. Requires a JWT. |
| `limit`    | Integer from `1` to `1000`                        | Maximum number of books to return. If omitted, no explicit result limit is applied.         |
| `category` | `Fiction`, `Science`, `History`, `Kids`, `Others` | Filter books by category.                                                                   |
| `search`   | String, up to 100 characters                      | Case-insensitive search across book titles and author names.                                |
| `sort`     | `newest`                                          | The only accepted value. Results are always returned newest first.                          |

### Request Examples

#### Create a Book

`POST /books` requires authentication and a JSON request body:

```json
{
    "title": "Atomic Habits",
    "author": "James Clear",
    "category": "Others",
    "image": "https://example.com/atomic-habits.jpg",
    "description": "A practical guide to building better habits and making meaningful changes.",
    "totalCopies": 5
}
```

The create endpoint accepts the following fields:

| Field         | Type   | Validation                                                             |
| ------------- | ------ | ---------------------------------------------------------------------- |
| `title`       | String | Required; 1–160 characters after trimming.                             |
| `author`      | String | Required; 1–120 characters after trimming.                             |
| `category`    | String | Required; one of `Fiction`, `Science`, `History`, `Kids`, or `Others`. |
| `image`       | String | Required; valid HTTPS URL, up to 2,048 characters.                     |
| `description` | String | Required; 10–1,200 characters after trimming.                          |
| `totalCopies` | Number | Required; integer from 1 to 10,000.                                    |

The server sets ownership, available copies, and timestamps; these server-managed fields should not be supplied by the client. The request schema rejects unsupported fields.

#### Update a Book

`PATCH /books/:id` accepts one or more of the supported book fields from the create request. At least one field must be provided. Only the user who added the book can update it.

When `totalCopies` changes, the server recalculates `availableCopies` while preserving active loans. The new total cannot be lower than the number of copies currently borrowed. A book cannot be deleted while it has active borrowing records.

#### Borrow a Book

`POST /borrows` requires authentication and a valid MongoDB ObjectId for the book:

```json
{
    "bookId": "507f1f77bcf86cd799439011"
}
```

The authenticated account must have an email address. The server checks availability, prevents duplicate active borrowing by the same reader, decreases the available copy count, and calculates the return date using `BORROW_DURATION_DAYS`.

#### Return a Book

`DELETE /borrows/:id` requires the ID of the active borrowing record. A reader can return only their own active borrowing record. The server restores the available copy count and removes the active borrowing record. Returned loans are not retained as historical records, so `GET /borrows` contains active borrowing records only.

### Response Format and Error Handling

Successful responses use a consistent JSON structure. For example, a book-list response has this shape:

```json
{
    "success": true,
    "data": []
}
```

Operations that create or modify resources may also include a `message` field and the returned resource in `data`.

Error responses use the following structure:

```json
{
    "success": false,
    "message": "A description of the error."
}
```

Common HTTP status codes include:

| Status | Meaning                                                             |
| ------ | ------------------------------------------------------------------- |
| `400`  | Invalid request data, query parameters, or resource ID              |
| `401`  | Authentication is missing or the JWT is invalid or expired          |
| `403`  | The authenticated user does not own the requested book              |
| `404`  | The requested resource or API route was not found                   |
| `409`  | Inventory conflict, unavailable book, or duplicate active borrowing |
| `500`  | Unexpected server error                                             |

## Testing and Quality Checks

The project includes automated tests for request validation, inventory rules, environment configuration, CORS behavior, and development DNS configuration.

Run the automated test suite:

```bash
pnpm test
```

Run ESLint:

```bash
pnpm lint
```

Run TypeScript checks without generating build output:

```bash
pnpm typecheck
```

Verify the production build:

```bash
pnpm build
```

## Author

**Sabbir Ahmed Samir**

- **GitHub:** [@sasamir10](https://github.com/sasamir10)
- **LinkedIn:** [Sabbir Ahmed Samir](https://linkedin.com/in/sabbirahmed10)

---

<p align="center">
  <strong>BookNook - Discover. Borrow. Read.</strong>
</p>
