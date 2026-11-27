# LifeLink — Blood Donor Finder

LifeLink connects blood donors with urgent requests in their community.

> **Every Second Matters. Every Donor Saves a Life.**  
> Connecting Donors. Saving Lives. One Drop at a Time.

This is a full-stack React + Express application backed by MongoDB. Donor eligibility shown by the app is a **preliminary 90-day donation-interval check only**. It is not medical advice or medical clearance; qualified blood-bank personnel determine final eligibility and compatibility.

## Requirements

- Node.js 20+
- MongoDB 6+ locally, or a MongoDB Atlas connection string
- npm

## Local setup

1. Copy `.env.example` to `.env` and set `MONGODB_URI` and a unique random `JWT_SECRET` of at least 32 characters. The API refuses to start with the example placeholder.
2. Install packages: `npm install`
3. Optional sample data: `npm run seed`
4. Start the API and frontend together: `npm run dev`
5. Open [http://localhost:5173](http://localhost:5173). The API runs at `http://localhost:5000`.

The optional seed creates sample donor and requester records in Pune. Demo sign-in:

- Donor: `aarav.donor@example.com`
- Requester: `nisha.requester@example.com`
- Moderator: `moderator@example.com`
- Password for all demo accounts: `LifeLinkDemo2026!`

Seed data is for local development only. Change or remove these accounts before using a non-development database.

## Configuration

| Variable | Purpose |
| --- | --- |
| `PORT` | Express API port (default `5000`) |
| `CLIENT_ORIGIN` | Comma-separated allowed frontend origins |
| `MONGODB_URI` | MongoDB connection string |
| `JWT_SECRET` | Secret used to sign access tokens; use a high-entropy value |
| `JWT_EXPIRES_IN` | Token lifetime (default `7d`) |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASS` | Optional SMTP transport for donor match email |
| `MAIL_FROM` | Optional sender identity |

Without SMTP credentials, matching notifications are still recorded in the donor's in-app dashboard; email delivery is simply disabled. Email transport errors are logged and do not roll back a posted request.

## Features

- Donor/requester registration, sign-in, and role-aware dashboards.
- Donor search by blood group, city, and area. Search results include only donors who marked themselves available and pass the preliminary 90-day interval check. Public results never include donor phone, email, donation date, or exact coordinates.
- Donor availability, donation date, and optional map-location consent controls.
- Emergency request board with Pending, In Progress, and Fulfilled statuses; request reports; and requester/admin status controls.
- Match notifications for available donors with matching blood group and location. A unique recipient/request index prevents duplicate in-app notifications. Optional SMTP email notifications.
- A donor can privately offer to help on a matching request. Their phone number is shared only with that request's owner through the authenticated dashboard.
- Leaflet/OpenStreetMap map showing active requests at city-level locations and approximate locations only for donors who explicitly opted in. Exact donor coordinates are not returned by the public map API.
- General blood-group compatibility reference and live request/donor counts.
- Validation, password hashing with bcrypt, signed JWT sessions, security headers, CORS allow-listing, and API/auth rate limits.

The default match rule is same city and area plus red-cell blood-group compatibility; `Any` blood-group requests match all groups. Requests are community posts, not verified clinical instructions. Contact the listed hospital/blood bank to coordinate; do not use LifeLink in place of emergency services or medical advice.

## API overview

- `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me`, `PATCH /api/auth/me`
- `GET /api/donors`, `GET /api/donors/me`, `GET /api/donors/map`
- `GET /api/requests`, `POST /api/requests`, `GET /api/requests/mine`, `GET /api/requests/stats`
- `PATCH /api/requests/:id/status`, `POST /api/requests/:id/report`, `POST /api/requests/:id/respond`
- `GET /api/requests/reported` and `PATCH /api/requests/:id/review` (admin only), `PATCH /api/requests/notifications/:id/read`
- `GET /api/health`

Authenticated routes accept `Authorization: Bearer <token>`. Public request details are limited to information needed to coordinate with the named hospital; requester contact information is not exposed. Donor contact details are returned only to the owner of a request after that donor chooses to offer help.

## Production

Build the static frontend with `npm run build`. Deploy the Express API and the generated `dist/` assets using your hosting platform's static-site setup (or a static host of your choice). Set `VITE_API_URL` at build time if the API is on another origin, and set `CLIENT_ORIGIN`, MongoDB, JWT, and optional SMTP variables in the server environment. Use HTTPS, a managed secret store, a production MongoDB deployment, and change seeded demo credentials before any public deployment.

## Checks

- `npm test` — focused eligibility and blood-group matcher tests
- `npm run build` — production frontend build
