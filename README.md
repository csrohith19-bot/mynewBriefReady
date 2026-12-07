# BriefReady frontend

This is a Vite static frontend. Its signed-in workspace syncs projects, comments, offers, chats, notifications, and profile fields with the API every five seconds while the page is open. Changes appear without a manual page reload.

## Deploy on Render

`render.yaml` describes the frontend static site. Connect this folder to a Git repository in Render and create a Blueprint from that file. The backend has its own `render.yaml` in `C:\BriefReady-Database-Backend-Starter\backend` and must be deployed as a separate web service.

1. Run the backend's Supabase migrations in the SQL Editor before enabling project activity. Apply `20261206_briefready_collaboration.sql`, then `20261207_briefready_live_sync.sql`.
2. Deploy the backend first. Add its `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, `FRONTEND_ORIGIN`, and `AI_API_KEY` as Render environment variables. Keep the service-role key on the backend only.
3. Deploy the frontend with `VITE_API_URL` set to the backend's public HTTPS origin (for example, `https://briefready-api.onrender.com`, without a trailing slash).
4. Set the backend's `FRONTEND_ORIGIN` to the frontend's public HTTPS origin, then redeploy the backend.

The frontend setting is baked into the static build, so changing `VITE_API_URL` requires a frontend redeploy. The backend CORS origin must match the frontend URL exactly.

## Local development

Copy `.env.example` to `.env` only if you need a custom API origin. Leave `VITE_API_URL` blank to use the Vite development proxy to `http://localhost:5000`. Start the backend and frontend in separate terminals with `npm run dev`.
