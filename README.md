# JEE Examination Portal

A web platform for running online JEE mock tests. Teachers build question banks and tests, students take them and review their results, and admins manage teachers and subjects.

## Features

**Students**
- View and register for tests
- Take timed tests
- Review results with correct answers and explanations

**Teachers**
- Create and manage question banks
- Create and manage tests
- View tests and results

**Admins**
- Create and manage teacher accounts
- Create and manage subjects
- See an overview of the platform

## Tech stack

| Part | Technology |
|---|---|
| Frontends | React, Redux, React Router, Material UI |
| Backend | Node.js, Express |
| Database | MongoDB with Mongoose |
| Authentication | Passport, JWT, bcrypt |

## Project structure

```
backend/               REST API
frontend/              Admin portal
user-portal-frontend/  Teacher and student portal
```

## Run it locally

You need Node.js 20 or later and MongoDB on port 27017.

**1. Start the backend:**

```bash
cd backend
npm install
cp .env.example .env
```

Set these values in `.env`:

| Variable | Purpose |
|---|---|
| `JWT_SECRET` | Signs login tokens. Generate one with `openssl rand -hex 32`. |
| `ADMIN_USERNAME` | Username for the first admin. Defaults to `sysadmin`. |
| `ADMIN_PASSWORD` | Password for the first admin, 8 to 20 characters. There is no default. |

Then run:

```bash
npm start
```

The API runs on <http://localhost:5000>. The admin account is created on the first start, if that username does not exist yet.

**2. Start the admin portal in a second terminal:**

```bash
cd frontend
npm install
npm start
```

It opens on <http://localhost:3000>.

**3. Start the teacher and student portal in a third terminal:**

```bash
cd user-portal-frontend
npm install
PORT=3001 npm start
```

It opens on <http://localhost:3001>. On Windows, run `npm start` and accept the prompt to use another port.

## Upgrading an older copy

Earlier versions created an admin with a password published in this README. If your database was set up with one of them, delete that account from the `admins` collection, set `ADMIN_PASSWORD`, and restart the backend.

## Authors

- [@ravitejajaligama](https://github.com/ravitejajaligama)
- [@vunnamajay21](https://github.com/vunnamajay21)
- [@Kowsalya-Devi](https://github.com/Kowsalya-Devi)
- [@marupaka-koushik](https://github.com/marupaka-koushik)
- [@sreemanth2909](https://github.com/sreemanth2909)
- [@sonu-2912](https://github.com/sonu-2912)
