# PFE Project

This repository contains a React client and a Node/Express server (with Mongoose) for a small e-commerce demo.

## Repository layout
- `client/` — React front-end (Create React App). Core files: `src/App.js`, components under `src/components/`.
- `server/` — Node/Express API. Routes in `server/routes/`, controllers in `server/controllers/`, Mongoose models in `server/models/`.

Key features discovered by code analysis:
- Shopping cart, product listing and details (`client/src/components/*`).
- Authentication actions and reducers in `client/src/actions/` and `client/src/reducers/`.
- Stripe integration: server-side checkout and webhook handlers in `server/controllers/checkout.js` and `server/controllers/webhook.js` and client-side Stripe usage in `client/src/components/Orders.js`.
- MongoDB via Mongoose; server expects `CNX` environment variable for the DB connection.

## What I changed for safe public publishing
- Replaced hard-coded Stripe keys in `server/controllers/checkout.js` and `server/controllers/webhook.js` with `process.env.STRIPE_SECRET` and `process.env.STRIPE_WEBHOOK_SECRET`.
- Replaced hard-coded publishable key in `client/src/components/Orders.js` with `process.env.REACT_APP_STRIPE_PUBLISHABLE`.
- Replaced `server/.env` contents with a safe template (the original contained credentials).
- Added `.env.example` with required env variable names and a `.gitignore` to prevent committing secrets and node_modules.

## Environment variables
Create local `.env` files (not committed) with the variables below.

Server (`server/.env`):
- PORT (optional) — default 5000
- CNX — MongoDB connection string (e.g. `mongodb://localhost:27017/pfe` or Atlas connection)
- STRIPE_SECRET — Stripe secret API key (sk_test_...)
- STRIPE_WEBHOOK_SECRET — Stripe webhook signing secret (whsec_...)

Client (`client/.env`):
- REACT_APP_STRIPE_PUBLISHABLE — Stripe publishable key (pk_test_...)
- REACT_APP_API_URL — e.g. `http://localhost:5000` or the deployed API URL

## Local development (recommended)

There are two common ways to run MongoDB for local development: install MongoDB on Windows, or use a free MongoDB Atlas cluster. Choose the option you're most comfortable with.

Option A — Install MongoDB locally on Windows
- Download and install MongoDB Community Server for Windows from https://www.mongodb.com/try/download/community
- Follow the Windows installation instructions and run the MongoDB service (it usually creates a Windows service named `MongoDB`).
- Ensure MongoDB is listening on the default port (27017) and then use the following steps to run the app:

```powershell
cd server
npm install
# create server/.env from .env.example and set CNX=mongodb://localhost:27017/pfe
npm start

cd ..\client
npm install
# create client/.env from .env.example and set REACT_APP_API_URL=http://localhost:5000
npm start
```

Option B — Use MongoDB Atlas (cloud)
- Create a free cluster at https://www.mongodb.com/cloud/atlas and create a database user.
- In Atlas Network Access, add your current IP address (or allow access from anywhere while testing).
- Copy the connection string (choose the standard connection string if SRV DNS causes issues) and set it as `CNX` in `server/.env`.
- Then run the same server and client steps above.

If you prefer, I can help you pick and configure Option A (local install) or Option B (Atlas) and update `.env` examples accordingly.

## Deploying for a portfolio
- Recommended: host client on Vercel/Netlify and server on Railway/Render. Set environment variables in the provider dashboard.
- For Stripe webhooks, add the deployed `https://<your-server>/webhook` endpoint in Stripe dashboard and copy `STRIPE_WEBHOOK_SECRET` to the server env.

## Notes & next steps
- Verify all secrets are rotated if they were previously exposed publicly.
- Consider switching server start script for production to `node server.js` instead of `nodemon`.
- If you want, I can prepare a small CI-friendly `start:node` script and add deploy instructions for a chosen provider.
