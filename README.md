# SparkHub

SparkHub is a student innovation and mentorship platform. Its web app includes idea submission, project detail pages, a community area, and separate student and mentor dashboards. The API handles accounts, ideas, and comments.

## Project layout

| Directory | Stack and purpose |
| --- | --- |
| [frontend/](frontend/) | React, Vite, and Tailwind CSS. Routes live in [frontend/src/router.jsx](frontend/src/router.jsx). |
| [backend/](backend/) | Node.js, Express, MongoDB, and Mongoose. The API starts from [backend/src/server.js](backend/src/server.js). |

## Run locally

Use Node.js 22.12 or newer, npm, and a reachable MongoDB instance. Create `backend/.env` with your own settings:

```dotenv
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb://127.0.0.1:27017/sparkhub
JWT_SECRET=replace-with-a-long-random-local-secret
FRONTEND_URL=http://localhost:5173
```

Start the API from the repository root in one terminal:

```bash
cd backend
npm ci
npm run dev
```

Start the frontend from the repository root in a second terminal:

```bash
cd frontend
npm ci
npm run dev
```

Open the URL Vite prints. If Vite uses a different port, update `FRONTEND_URL` to match and restart the API. Check [localhost:5000/health](http://localhost:5000/health) to confirm the server is responding.

## API and development

The API is grouped under `/api/auth`, `/api/ideas`, and `/api/comments`. See the [API documentation](backend/API_DOCUMENTATION.md) for endpoints and request examples. In `frontend/`, run `npm run lint` for linting or `npm run build` to create the production bundle.
