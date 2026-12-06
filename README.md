# Certify

**Certify** is a full-stack certificate verification platform. Universities issue digital certificates, companies verify them by certificate number, and an administrator approves which universities and companies may use the system.

**Live demo:** [https://certify-project-nu.vercel.app](https://certify-project-nu.vercel.app/)

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express_5-339933?logo=node.js&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose_9-47A248?logo=mongodb&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

---

## Table of Contents

- [Why Certify](#why-certify)
- [Features](#features)
- [How It Works](#how-it-works)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Available Scripts](#available-scripts)
- [API Reference](#api-reference)
- [Deployment](#deployment)
- [Author](#author)
- [License](#license)

## Why Certify

Employers often have no quick way to confirm that an academic certificate is genuine. Certify gives universities a single place to record the certificates they issue, and gives companies a simple lookup to check whether a certificate exists and is still valid. An admin approval step keeps unverified organizations out of the system.

## Features

**Admin**
- Secure login with a JWT
- Dashboard with total universities, companies, and certificates
- Approve or reject university registrations, with an optional rejection reason
- Approve or reject company registrations, with an optional rejection reason

**University**
- Self-registration, which an admin must approve
- Dashboard with total, active, and revoked certificate counts
- Issue new certificates (certificate number, student name, course name, issue date)
- View all certificates it has issued and revoke any of them

**Company**
- Self-registration, which an admin must approve
- Verify a certificate by its number and see whether it is valid, revoked, or not found

**General**
- Role-based login portals (each role signs in through its own page)
- Passwords hashed with bcrypt
- Toast notifications for user feedback
- Responsive UI built with Tailwind CSS

## How It Works

```
University / Company registers  ──►  Status: PENDING
                                          │
                         Admin reviews ───┤
                                          ▼
                              APPROVED  or  REJECTED (with reason)
                                  │
            ┌─────────────────────┴─────────────────────┐
            ▼                                           ▼
  University issues / revokes                 Company verifies a
  certificates                                certificate by number
```

Users who are still pending, or who were rejected, cannot log in. A rejected user sees the rejection reason when they try.

## Tech Stack

| Layer      | Technology                                                    |
| ---------- | ------------------------------------------------------------- |
| Frontend   | React 19, Vite 7, React Router 7, Tailwind CSS 3, Axios, react-hot-toast |
| Backend    | Node.js, Express 5                                            |
| Database   | MongoDB with Mongoose 9                                       |
| Auth       | JSON Web Tokens (`jsonwebtoken`), `bcryptjs`                  |
| Tooling    | ESLint 9, PostCSS, Autoprefixer                               |
| Hosting    | Vercel (frontend), Render (backend)                           |

## Project Structure

```
certify/
├── client/                     # React + Vite frontend
│   ├── public/images/          # Logos and illustrations
│   ├── src/
│   │   ├── components/         # Headers, sidebars, route guard
│   │   ├── pages/
│   │   │   ├── admin/          # Admin login, dashboard, approvals
│   │   │   ├── company/        # Company login, register, dashboard, verify
│   │   │   ├── university/     # University login, register, dashboard, certificates
│   │   │   └── Home.jsx        # Landing page with role selection
│   │   ├── services/api.js     # Axios instance (uses VITE_API_URL)
│   │   ├── App.jsx             # Route definitions
│   │   └── main.jsx            # App entry point
│   ├── vercel.json             # SPA rewrite rule for Vercel
│   └── package.json
│
└── server/                     # Express REST API
    ├── controllers/            # Request handlers (auth, admin, certificates)
    ├── middleware/             # JWT auth and admin-only guards
    ├── models/                 # Mongoose schemas (User, Certificate)
    ├── routes/                 # Route definitions
    ├── server.js               # App entry point
    └── package.json
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (a current LTS release) and npm
- A MongoDB database, either local or on [MongoDB Atlas](https://www.mongodb.com/atlas)

### 1. Clone the repository

```bash
git clone https://github.com/muhamed-shahid/certify-project.git
cd certify-project
```

### 2. Set up the backend

```bash
cd server
npm install
cp .env.example .env      # then fill in your values
node server.js
```

The server connects to MongoDB first and then starts listening on `PORT`. You should see `MongoDB connected` followed by `Server running on port <PORT>`.

### 3. Set up the frontend

Open a second terminal:

```bash
cd client
npm install
cp .env.example .env      # set VITE_API_URL to your backend URL
npm run dev
```

Vite prints the local URL, which is `http://localhost:5173` by default.

> On Windows PowerShell, use `Copy-Item .env.example .env` instead of `cp`.

### 4. Create an admin account

The app has no public admin sign-up. New accounts are created with the status `PENDING`, and only `APPROVED` accounts can log in. To create an admin, add a document to the `users` collection in MongoDB with:

- `role`: `"ADMIN"`
- `status`: `"APPROVED"`
- `password`: a **bcrypt hash** of the password (the server compares hashes and rejects plain-text values)
- `name` and `email`

Then sign in at `/admin/login`.

## Environment Variables

### `server/.env`

| Variable     | Description                                   | Example                                   |
| ------------ | --------------------------------------------- | ----------------------------------------- |
| `PORT`       | Port the Express server listens on            | `5000`                                    |
| `MONGO_URL`  | MongoDB connection string                     | `mongodb://localhost:27017/certify`       |
| `JWT_SECRET` | Secret used to sign and verify JWTs           | a long, random string                     |

### `client/.env`

| Variable       | Description                                                       | Example                 |
| -------------- | ----------------------------------------------------------------- | ----------------------- |
| `VITE_API_URL` | Base URL of the backend, **without** a trailing `/api`            | `http://localhost:5000` |

The frontend builds request paths such as `/api/auth/login` on top of `VITE_API_URL`.

Never commit real `.env` files. The repository's `.gitignore` already excludes them.

## Available Scripts

### Client (`client/`)

| Command           | Description                              |
| ----------------- | ---------------------------------------- |
| `npm run dev`     | Start the Vite development server        |
| `npm run build`   | Build for production into `client/dist`  |
| `npm run preview` | Preview the production build locally     |
| `npm run lint`    | Run ESLint                               |

### Server (`server/`)

| Command          | Description            |
| ---------------- | ---------------------- |
| `node server.js` | Start the API server   |

## API Reference

All endpoints are prefixed with `/api`. Protected endpoints expect the header `Authorization: Bearer <token>`.

### Auth: `/api/auth`

| Method | Endpoint    | Auth | Description                                                       |
| ------ | ----------- | ---- | ----------------------------------------------------------------- |
| POST   | `/register` | No   | Register a user (`name`, `email`, `password`, `role`)             |
| POST   | `/login`    | No   | Log in (`email`, `password`, `role`) and receive a JWT, valid for 1 day |

### Certificates: `/api/certificates`

| Method | Endpoint      | Auth | Description                                              |
| ------ | ------------- | ---- | -------------------------------------------------------- |
| POST   | `/verify`     | No   | Verify a certificate by `certificateNumber`              |
| POST   | `/add`        | Yes  | Issue a new certificate for the logged-in university     |
| GET    | `/`           | Yes  | List certificates issued by the logged-in university     |
| GET    | `/dashboard`  | Yes  | Total, active, and revoked counts for the university     |
| PUT    | `/revoke/:id` | No   | Revoke a certificate by its ID                           |

### Admin: `/api/admin`

| Method | Endpoint          | Auth        | Description                              |
| ------ | ----------------- | ----------- | ---------------------------------------- |
| GET    | `/dashboard`      | Yes         | Counts of universities, companies, certificates |
| GET    | `/universities`   | Yes (admin) | List all universities                    |
| PUT    | `/university/:id` | Yes (admin) | Set status to `APPROVED` or `REJECTED` (optional `reason`) |
| GET    | `/companies`      | Yes (admin) | List all companies                       |
| PUT    | `/company/:id`    | Yes (admin) | Set status to `APPROVED` or `REJECTED` (optional `reason`) |

## Deployment

- **Frontend:** deployed on Vercel. `client/vercel.json` rewrites every path to `/`, so React Router can handle client-side routes on page refresh. Set `VITE_API_URL` in the Vercel project's environment variables.
- **Backend:** deployed on Render. Set `PORT`, `MONGO_URL`, and `JWT_SECRET` in the Render service's environment, and use `node server.js` as the start command with `server` as the root directory.

## Author

**Muhamed Shahid**

- GitHub: [@muhamed-shahid](https://github.com/muhamed-shahid)

## License

This project is licensed under the [MIT License](LICENSE).
