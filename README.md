# BBAU Event Management System

A full-stack web-based Online Event Management System built for **Babasaheb Bhimrao Ambedkar University (BBAU)**. Supports role-based access for Administrators, Organizers, and Participants with a complete event lifecycle including creation, approval, registration, expenses, and notifications.

---

## Screenshots

| Login | Admin Dashboard | Events |
|-------|----------------|--------|
| ![Login](https://placehold.co/300x200?text=Login) | ![Dashboard](https://placehold.co/300x200?text=Dashboard) | ![Events](https://placehold.co/300x200?text=Events) |

---

## Features

### Admin
- Approve or reject events submitted by organizers (with rejection reason)
- Manage all users — view, change roles, delete accounts
- System-wide dashboard with stats (total users, events, registrations)
- View registrations and expenses across all events

### Organizer
- Create and submit events for admin approval
- Edit event details (name, venue, date, seats, category, image)
- View list of registered participants per event
- Log and track event expenses in INR (₹)
- Organizer dashboard with upcoming events overview

### Participant
- Browse all approved events with search and category filters
- Register for events and cancel registrations
- Personal dashboard showing registered and upcoming events
- Notifications for registrations and event updates

### All Users
- Session-based login and registration
- Profile management (name, department, phone)
- Real-time notifications with mark-read support

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 19, Vite, TypeScript |
| Styling | TailwindCSS v4, shadcn/ui |
| State | TanStack React Query |
| Routing | Wouter |
| Forms | React Hook Form + Zod |
| Backend | Express 5, Node.js 24 |
| Auth | express-session (cookie-based) |
| Database | PostgreSQL + Drizzle ORM |
| Monorepo | pnpm workspaces |
| API Contract | OpenAPI 3.0 → Orval codegen |

---

## Project Structure

```
bbau-event-management/
├── artifacts/
│   ├── api-server/          # Express 5 backend
│   │   └── src/
│   │       ├── routes/      # auth, events, registrations, expenses, users, notifications, dashboard
│   │       ├── middlewares/ # requireAuth, requireRole
│   │       └── app.ts       # Express app with session + CORS
│   └── event-management/    # React + Vite frontend
│       └── src/
│           ├── pages/       # 12 pages (login, register, dashboard, events, ...)
│           ├── components/  # Layout, shadcn/ui components
│           └── contexts/    # AuthContext
├── lib/
│   ├── api-spec/            # OpenAPI 3.0 spec (source of truth)
│   ├── api-client-react/    # Generated React Query hooks + Zod schemas
│   ├── api-zod/             # Generated Zod validation schemas
│   └── db/                  # Drizzle ORM schema + migrations
├── pnpm-workspace.yaml
└── package.json
```

---

## Getting Started

### Prerequisites

- **Node.js** 20+ ([download](https://nodejs.org))
- **pnpm** 9+ — `npm install -g pnpm`
- **PostgreSQL** 14+ running locally or a hosted instance (e.g. Supabase, Neon)

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/bbau-event-management.git
cd bbau-event-management
```

### 2. Install dependencies

```bash
pnpm install
```

### 3. Configure environment variables

Create a `.env` file in the **project root**:

```env
DATABASE_URL=postgresql://username:password@localhost:5432/bbau_events
SESSION_SECRET=replace-with-a-long-random-secret-string
```

> For a quick local PostgreSQL database: `createdb bbau_events`

### 4. Push the database schema

```bash
pnpm --filter @workspace/db run push
```

### 5. Run the application

Open **two terminals**:

```bash
# Terminal 1 — API server (runs on port 8080)
pnpm --filter @workspace/api-server run dev

# Terminal 2 — React frontend (runs on port 5173)
pnpm --filter @workspace/event-management run dev
```

### 6. Configure the API base URL for local dev

In `lib/api-client-react/src/custom-fetch.ts`, find the `setBaseUrl` function and call it from the frontend's entry point, or add this to `artifacts/event-management/src/main.tsx`:

```ts
import { setBaseUrl } from "@workspace/api-client-react";
setBaseUrl("http://localhost:8080");
```

Then open **http://localhost:5173** in your browser.

---

## Demo Credentials

| Role | Email | Password |
|------|-------|----------|
| Admin | admin@bbau.ac.in | admin123 |
| Organizer | priya.sharma@bbau.ac.in | organizer123 |
| Organizer | rajesh.kumar@bbau.ac.in | organizer123 |
| Participant | amit.verma@student.bbau.ac.in | student123 |
| Participant | neha.singh@student.bbau.ac.in | student123 |

---

## Available Scripts

| Command | Description |
|---------|-------------|
| `pnpm --filter @workspace/api-server run dev` | Start API server in dev mode |
| `pnpm --filter @workspace/event-management run dev` | Start React frontend |
| `pnpm run typecheck` | Full TypeScript check across all packages |
| `pnpm --filter @workspace/api-spec run codegen` | Regenerate API hooks from OpenAPI spec |
| `pnpm --filter @workspace/db run push` | Apply DB schema changes |

---

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Login |
| POST | `/api/auth/logout` | Logout |
| GET | `/api/auth/me` | Get current user |
| GET | `/api/events` | List events (filtered by role) |
| POST | `/api/events` | Create event (organizer) |
| GET | `/api/events/:id` | Get event detail |
| PUT | `/api/events/:id` | Update event |
| POST | `/api/events/:id/approve` | Approve event (admin) |
| POST | `/api/events/:id/reject` | Reject event (admin) |
| GET | `/api/events/:id/registrations` | List event registrations |
| GET | `/api/registrations` | My registrations |
| POST | `/api/registrations` | Register for an event |
| DELETE | `/api/registrations/:id` | Cancel registration |
| GET | `/api/expenses` | List expenses |
| POST | `/api/expenses` | Add expense |
| DELETE | `/api/expenses/:id` | Delete expense |
| GET | `/api/users` | List users (admin) |
| PUT | `/api/users/:id` | Update user |
| DELETE | `/api/users/:id` | Delete user |
| GET | `/api/notifications` | List notifications |
| PUT | `/api/notifications/:id/read` | Mark notification read |
| GET | `/api/dashboard/admin` | Admin dashboard stats |
| GET | `/api/dashboard/organizer` | Organizer dashboard stats |
| GET | `/api/dashboard/participant` | Participant dashboard stats |

---

## Database Schema

- **users** — id, name, email, password_hash, role (admin/organizer/participant), department, phone
- **events** — id, name, description, venue, event_date, start_time, end_time, total_seats, available_seats, status (pending/approved/rejected/cancelled), category, image_url, rejection_reason, organizer_id
- **registrations** — id, user_id, event_id, registered_at
- **expenses** — id, event_id, description, amount, category, created_at
- **notifications** — id, user_id, title, message, is_read, created_at

---

## License

MIT — feel free to use and adapt for educational purposes.
