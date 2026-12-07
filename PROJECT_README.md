# URL Shortener API — Setup & Technology Guide

> **Note:** This is an additional README created alongside the original [README.md](./README.md). It reflects the actual packages, environment configuration, and routes implemented in the codebase.

---

## 🛠️ Technologies & Libraries Used

| Technology / Library | Version (from `package.json`) | What It Achieves in This Project |
| :--- | :--- | :--- |
| **Node.js (ESM)** | v18+ / v22 (`@types/node ^22.15.30`) | JavaScript runtime executing the server using ES Modules (`"type": "module"`), built-in `crypto` for password hashing, and `--watch` for live reloading. |
| **Express** | `4.x` | Web framework used to build the REST API, parse JSON bodies (`express.json()`), organize modular routers (`/user`, URL routes), and run authentication middlewares. |
| **PostgreSQL** | Latest (`postgres` Docker image) | Relational database storing `users` and `urls` tables with UUID primary keys and foreign-key relationships. |
| **Docker & Docker Compose** | — | Spins up a local PostgreSQL instance with persistent volume storage (`db_data`) using `docker-compose.yml`. |
| **Drizzle ORM** | `^0.44.2` | Type-safe SQL query builder and schema definition library (`pgTable`, `eq`, `and`, `.insert()`, `.select()`, `.delete()`). |
| **Drizzle Kit** | `^0.31.1` *(dev)* | CLI tool (`drizzle-kit push`, `drizzle-kit studio`) used to push schema definitions to PostgreSQL and inspect database records in a browser UI. |
| **node-postgres (`pg`)** | `^8.16.0` | Low-level PostgreSQL driver used under the hood by `drizzle-orm/node-postgres` to connect Node.js to the database. |
| **Zod** | `^3.25.56` | Schema-first runtime validation for incoming request bodies (`signup`, `login`, `shorten`) and JWT token payloads. |
| **JSON Web Token (`jsonwebtoken`)** | `^9.0.2` | Signs and verifies stateless authentication tokens (`Bearer <token>`) to protect private URL endpoints. |
| **Nano ID (`nanoid`)** | `^5.1.5` | Generates compact, URL-friendly 6-character unique short codes (`nanoid(6)`) when no custom code is supplied. |
| **dotenv** | `^16.5.0` | Loads environment variables (`PORT`, `DATABASE_URL`, `JWT_SECRET`) from a `.env` file into `process.env`. |
| **Node `crypto` *(built-in)*** | Built-in | Generates random 256-byte hex salts (`randomBytes`) and hashes passwords using HMAC-SHA256 (`createHmac`). |

> **Note on `devDependencies`:** `@types/express`, `@types/node`, and `@types/pg` provide TypeScript/JSDoc type definitions for editor IntelliSense (such as in `middlewares/auth.middleware.js`). `tsx` is also listed in `devDependencies` but is not currently used in `package.json` scripts.

---

## 💻 How to Run on Your Local Machine

### 1. Prerequisites
Make sure you have the following installed:
- **Node.js** (v18 or higher recommended — required for `node --watch`)
- **pnpm** (recommended, as `pnpm-lock.yaml` is present) or **npm**
- **Docker Desktop** (for running PostgreSQL locally)
- **Postman**, **Thunder Client**, or **curl** (for testing endpoints)

### 2. Install Dependencies
Open a terminal in the project root (`project-url-shortner`) and run:

```bash
pnpm install
```
*(Or if using npm: `npm install`)*

### 3. Configure Environment Variables
Create a `.env` file in the project root directory (same level as `package.json`). Use the credentials defined in `docker-compose.yml`:

```env
PORT=8000
DATABASE_URL=postgres://postgres:admin@localhost:5432/postgres
JWT_SECRET=your_super_secret_jwt_key_here
```

- `PORT` *(optional)*: Defaults to `8000` if omitted.
- `DATABASE_URL` *(required)*: Must match the PostgreSQL user (`postgres`), password (`admin`), port (`5432`), and database (`postgres`) configured in `docker-compose.yml`.
- `JWT_SECRET` *(required)*: Secret string used by `jsonwebtoken` to sign and verify auth tokens.

### 4. Start the PostgreSQL Database
Start the containerized PostgreSQL database in detached mode:

```bash
docker compose up -d
```

Verify the container is running:
```bash
docker compose ps
```

### 5. Push the Database Schema
Sync the Drizzle ORM tables (`users` and `urls` from `models/index.js`) to PostgreSQL:

```bash
pnpm db:push
```
*(Or `npm run db:push`)*

Optionally, you can open Drizzle Studio to inspect your database tables in the browser:
```bash
pnpm db:studio
```

### 6. Start the Development Server
Run the Express server in watch mode:

```bash
pnpm dev
```
*(Or `npm run dev`)*

You should see:
```text
Server is running on PORT 8000
```

Verify the health check endpoint by visiting `http://localhost:8000/` in your browser or running:
```bash
curl http://localhost:8000/
# Expected: {"status":"Server is up and running..."}
```

---

## 🔌 Actual API Endpoints Reference

> The routes below reflect the actual paths mounted in `index.js`, `routes/user.routes.js`, and `routes/url.routes.js` (note that the original `README.md` differs on a few route paths).

### Health Check
| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :--- |
| `GET` | `/` | Check if server is running | No |

### User / Auth Routes (`/user`)
| Method | Endpoint | Body (`JSON`) | Auth Required |
| :--- | :--- | :--- | :--- |
| `POST` | `/user/signup` | `{ "firstname", "lastname"?, "email", "password" }` | No |
| `POST` | `/user/login` | `{ "email", "password" }` | No |

### URL Routes (`/`)
| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :--- |
| `POST` | `/shorten` | Create a short URL (`{ "url", "code"? }`) | Yes (`Bearer <token>`) |
| `GET` | `/codes` | Get all short URLs created by the logged-in user | Yes (`Bearer <token>`) |
| `DELETE` | `/:id` | Delete a short URL by UUID (if owned by the user) | Yes (`Bearer <token>`) |
| `GET` | `/:shortCode` | Redirect to the original `targetURL` | No |
