# Railway Deployment for Compana

This repo has two separate runtime services:

1. `ModelAI-ML` -> Python FastAPI / AI service
2. `Backend-Compana` -> Node.js Express backend

Use two Railway services (one per folder) and connect them via `AI_SERVICE_URL`.

---

## Service 1: AI service (`ModelAI-ML`)

### Railway settings
- Root path: `ModelAI-ML`
- Start command:
  ```bash
  gunicorn ai_ml_module.app:app -k uvicorn.workers.UvicornWorker --bind 0.0.0.0:$PORT
  ```
- Install command: Railway will install dependencies from `requirements.txt` automatically.
- Port: Railway provides `$PORT`.

### Required env vars
- `APP_ENV=production`
- `CORS_ORIGINS=http://localhost:5173` (or your frontend domain)

### Notes
- The service exposes:
  - `/health`
  - `/readiness`
  - `/model-status`
  - `/analyze-pretext`
  - `/select-questions`
  - `/submit-assessment`
  - `/evaluate-task`
  - `/update-progress`
- If the model file is required, ensure `ai_ml_module/models/problem_category_logreg.joblib` and `ai_ml_module/data/*` are included in repo.

---

## Service 2: Backend service (`Backend-Compana`)

### Railway settings
- Root path: `Backend-Compana`
- Install command: `npm install`
- Build command: `npm run build`
- Start command: `npm start`
- Port: Railway provides `$PORT`.

### Required env vars
- `DATABASE_URL` (MySQL connection string)
- `JWT_SECRET`
- `EMAIL_USER`
- `EMAIL_PASS`
- `RESEND_API_KEY`
- `FRONTEND_URL` (frontend origin, e.g. `http://localhost:5173` or deployed URL)
- `AI_SERVICE_URL` (the deployed URL of the AI Railway service)

### Important
- Set `AI_SERVICE_URL` to the AI service Railway URL after deployment.
- Backend routes to AI are under `/api/ai/*`.
- Example FE call remains `http://[backend-url]/api/ai/analyze-pretext`.

---

## Deployment flow

1. Deploy `ModelAI-ML` service first.
2. Copy its public URL, for example `https://compana-ai.up.railway.app`.
3. Deploy `Backend-Compana` service.
4. Set `AI_SERVICE_URL=https://compana-ai.up.railway.app` in Backend env.
5. Deploy backend.
6. Point FE to backend API URL.

---

## Example FE request path

```js
await axios.post('https://[backend-url]/api/ai/analyze-pretext', {
  user_input_text: 'halo saya bingung mau mulai belajar apa',
});
```

## If you need a database

The backend uses Prisma + MySQL, so you will also need a database connection.
Railway can add a MySQL plugin and expose `DATABASE_URL`.

If you do not need user/DB features yet, make sure the backend still has a valid `DATABASE_URL` so Prisma can start.
