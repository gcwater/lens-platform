
# Lens Platform (GitHub-ready)

This repository is a fully GitHub-ready starter for the **Lens Platform** (frontend + backend)
and includes GitHub Actions to automatically deploy the frontend to **Vercel** and the backend to **Render**.

## What is included
- `frontend/` — React + Vite + TypeScript starter (ArcGIS WebMap example)
- `backend/` — FastAPI starter with CORS and minimal endpoints
- `.github/workflows/` — Two workflows: `deploy-frontend.yml` and `deploy-backend.yml`
- Deployment configs for Vercel and Render
- Documentation on required GitHub Secrets and deployment steps

## Quick steps to publish
1. Create a GitHub repository named `lens-platform` (or whatever you prefer).
2. Upload the contents of this folder (or `git init` and push).
3. Configure the following GitHub Secrets (Repository -> Settings -> Secrets -> Actions):
   - `VERCEL_TOKEN`, `VERCEL_ORG_ID`, `VERCEL_PROJECT_ID`
   - `RENDER_API_KEY`, `RENDER_SERVICE_ID`
   - `DATABASE_URL` (your Neon/Supabase/Postgres connection string)
4. Connect Vercel to the `frontend/` project and Render to the `backend/` project (one-time UI step).
5. Push to `main` — GitHub Actions will build & deploy automatically.

## Local dev
- Frontend: `cd frontend && npm install && npm run dev`
- Backend: `cd backend && pip install -r requirements.txt && uvicorn main:app --reload --port 10000`

