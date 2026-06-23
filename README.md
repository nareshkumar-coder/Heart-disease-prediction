# Heart Disease Prediction (MongoDB Enabled)

This project now uses:
- Vite + React frontend (`http://localhost:3000`)
- Express + MongoDB API (`http://localhost:4000`)

## Prerequisites

- Node.js 18+
- MongoDB connection URI (Atlas or local MongoDB)

## Environment Setup

Create `.env` in the project root:

```env
MONGODB_URI=mongodb://localhost:27017
MONGODB_DB_NAME=heart_guardian_new_app
MONGODB_MOBILE_DB_NAME=heart_guardian_new_app_mobile
PORT=4000
```

Create/update `.env.local` for frontend:

```env
VITE_GEMINI_API_KEY=your_gemini_key
VITE_API_BASE_URL=http://localhost:4000/api
```

## Run

1. Install dependencies:
   `npm install`
2. Start frontend + backend together:
   `npm run dev:full`

Or run separately:
- API only: `npm run server:dev`
- Frontend only: `npm run dev`

## API Health Check

Open:
`http://localhost:4000/api/health`

If MongoDB is connected, you should get `{ "ok": true, "database": "connected" }`.

## Create Mobile Database

To create a separate MongoDB database for mobile app data:

1. Set in `.env`:
   `MONGODB_MOBILE_DB_NAME=heart_guardian_new_app_mobile`
2. Run:
   `npm run db:init:mobile`

This creates these mobile collections with indexes:
- `hg_mobile_users`
- `hg_mobile_reports`
- `hg_mobile_blockchain`
- `hg_mobile_sync_events`
