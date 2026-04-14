# Railway + Runpod Deployment Guide

## 1) Push this code to your GitHub repo

Run these from project root:

```powershell
git init
git branch -M main
git add .
git commit -m "Deploy setup for Railway + Runpod split runtime"
git remote add origin https://github.com/devlovasit-source/fixedbg.git
git push -u origin main
```

If remote already exists:

```powershell
git remote set-url origin https://github.com/devlovasit-source/fixedbg.git
git push -u origin main
```

## 2) Deploy backend API to Railway

1. Create new Railway project from this GitHub repo.
2. Railway will use `Procfile`:
   `web: uvicorn main:app --host 0.0.0.0 --port $PORT`
3. Set environment variables using `.env.railway.example`.
4. Add Railway Redis plugin and set `REDIS_URL`.
5. Confirm health:
   - `GET /health` should return `{"status":"online"}`

Important split flags on Railway:
- `ENABLE_BG_REMOVER=false`
- `ENABLE_VISION=false`
- `ENABLE_GARMENT_ANALYZER=false`
- `MODEL_RUNTIME_URL=https://<your-runpod-backend-url>`

`MODEL_RUNTIME_URL` makes Railway proxy heavy image endpoints to Runpod:
- `/api/background/remove-bg`
- `/api/analyze-image`

## 3) Deploy heavy vision + RMBG backend to Runpod

1. Create a Runpod GPU pod/serverless endpoint using `Dockerfile.runpod`.
2. Build context: repo root.
3. Expose port `8000`.
4. Set environment variables from `.env.runpod.example`.
5. Confirm Runpod endpoint health:
   - `GET /health`
6. Confirm heavy routes on Runpod:
   - `POST /api/background/remove-bg`
   - `POST /api/analyze-image`

## 4) Ollama on Runpod

Deploy Ollama in Runpod (same pod with process manager or separate pod). Then:
- Pull model(s), for example:
  - `ollama pull llama3.2-vision:latest`
- Set backend `OLLAMA_URL` to that Ollama endpoint.

If Ollama is in a separate Runpod service, use its URL in:
- Runpod backend env: `OLLAMA_URL`
- Railway env (if text generation also uses Ollama): `OLLAMA_URL`

## 5) Smoke test end-to-end

From local terminal (replace URL):

```powershell
$RAILWAY_URL = "https://your-railway-app.up.railway.app"

Invoke-RestMethod "$RAILWAY_URL/health"
Invoke-RestMethod -Method Post "$RAILWAY_URL/api/background/remove-bg" -ContentType "application/json" -Body '{"image_base64":"<base64>"}'
Invoke-RestMethod -Method Post "$RAILWAY_URL/api/analyze-image" -ContentType "application/json" -Body '{"image_base64":"<base64>","user_id":"demo_user"}'
```

If these pass, Railway is proxying to Runpod correctly.
