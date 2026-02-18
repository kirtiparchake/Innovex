# Innovex MERN feature

This workspace now contains a simple MERN scaffold (backend + React client).

Quick start

1. Backend

```
cd server
npm install
cp .env.example .env    # set MONGODB_URI if needed
npm run dev
```

2. Client (in a separate terminal)

```
cd client
npm install
npm run dev
```

The client runs on port 3000 by default and the backend on 5000. During development the client proxies calls to `/api/*` to the backend if served from the same host — otherwise ensure correct CORS and `MONGODB_URI`.

Notes

- The backend is in `server/` and exposes a simple notes API at `/api/items`.
- The frontend is a Vite + React app in `client/` with a small UI for create/read/update/delete.
