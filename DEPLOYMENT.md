# Deployment

This project is ready for a Render backend and Vercel frontend.

## Backend: Render

1. Push this repository to GitHub.
2. In Render, create a new Web Service from the repository.
3. Use these settings if you create it manually:
   - Root Directory: `Backend`
   - Runtime: Python
   - Build Command: `pip install -r requirements.txt`
   - Start Command: `uvicorn main:app --host 0.0.0.0 --port $PORT`
4. Add these environment variables:
   - `ANTHROPIC_API_KEY`: your Anthropic API key
   - `SECRET_KEY`: a long random string
   - `FRONTEND_URL`: your Vercel app URL after frontend deployment
   - `CLAUDE_MODEL`: `claude-sonnet-4-20250514`

The included `render.yaml` can also be used as a Render Blueprint.

### SQLite persistence

Without extra configuration, Render's filesystem is ephemeral and the SQLite database can reset on redeploys. For a demo portfolio app this may be acceptable.

For persistent SQLite on a paid Render service, add a persistent disk mounted at `/var/data` and set:

```text
DATABASE_URL=sqlite:////var/data/job_tracker.db
```

For production, prefer Postgres and set `DATABASE_URL` to your Postgres connection string.

## Frontend: Vercel

1. Import the same GitHub repository into Vercel.
2. Use these settings:
   - Root Directory: `Frontend`
   - Framework Preset: Vite
   - Build Command: `npm run build`
   - Output Directory: `dist`
3. Add this environment variable:

```text
VITE_API_BASE_URL=https://your-render-service.onrender.com
```

4. Deploy the frontend.
5. Copy the final Vercel URL back into Render as `FRONTEND_URL`, then redeploy the backend.

## Smoke test

After both deployments are live:

1. Open the Vercel URL.
2. Sign up with a test account.
3. Complete the profile setup.
4. Create one application.
5. Open analytics and AI tools.
6. If API calls fail in the browser console, confirm `VITE_API_BASE_URL` and `FRONTEND_URL` match the deployed URLs exactly.
