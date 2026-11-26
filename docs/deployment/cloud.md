# Cloud Hosting & Managed Platform Deployments

Aegis is architected for zero-friction deployment across modern serverless platforms, container engines, and public cloud providers.

---

## 1. One-Click Deploy to Render

Aegis includes a turnkey `render.yaml` infrastructure-as-code blueprint:

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/TechTonicShift/aegis)

### Blueprint Specification:
```yaml
services:
  - type: web
    name: aegis-gateway
    env: python
    buildCommand: "pip install -r requirements.txt && pip install -e ."
    startCommand: "python -m uvicorn aegis.main:app --host 0.0.0.0 --port $PORT"
    healthCheckPath: /health
    autoDeploy: true
    envVars:
      - key: SIMILARITY_THRESHOLD
        value: "0.82"
      - key: GEMINI_API_KEY
        sync: false
```

---

## 2. Deploying to Railway

Deploy in one command with the Railway CLI:

```bash
# 1. Install Railway CLI
npm i -g @railway/cli

# 2. Login & Link project
railway login
railway init

# 3. Set environment secrets
railway variables set GEMINI_API_KEY="your-gemini-key"
railway variables set SIMILARITY_THRESHOLD="0.82"

# 4. Deploy
railway up
```

Railway automatically detects the `Dockerfile` and assigns an HTTPS domain (e.g. `https://aegis-production.up.railway.app`).

---

## 3. Deploying to Fly.io

Run globally distributed microVMs close to upstream model regions:

```bash
# 1. Launch Fly app
fly launch --name aegis-ai-gateway --port 8000

# 2. Set secrets securely
fly secrets set GEMINI_API_KEY="your-gemini-key"
fly secrets set SIMILARITY_THRESHOLD="0.82"

# 3. Deploy
fly deploy
```

---

## 4. Google Cloud Run (Serverless Containers)

Deploy with automated scale-to-zero:

```bash
gcloud run deploy aegis-gateway \
  --image ghcr.io/techtonicshift/aegis:latest \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated \
  --port 8000 \
  --memory 2Gi \
  --cpu 2 \
  --min-instances 1 \
  --max-instances 10 \
  --set-env-vars SIMILARITY_THRESHOLD="0.82" \
  --set-secrets GEMINI_API_KEY=aegis-gemini-key:latest
```

---

## 5. Instant Public URL via Cloudflare Quick Tunnels

To test or demo the gateway and `/dashboard` live over the public internet without cloud provisioning:

```bash
# Terminal 1: Launch local Aegis Gateway
aegis start --port 8000

# Terminal 2: Expose via Cloudflare Tunnel
cloudflared tunnel --url http://localhost:8000
```

Cloudflare generates an encrypted HTTPS tunnel:
```text
https://aegis-edge.trycloudflare.com/dashboard
```
