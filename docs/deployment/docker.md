# Docker Containerization & Compose Stacks

Aegis provides an enterprise-hardened, multi-stage `Dockerfile` built on `python:3.11-slim`, designed for minimal attack surface, non-root execution, and sub-100MB compressed image size.

---

## 1. Multi-Stage Dockerfile Anatomy

```dockerfile
FROM python:3.11-slim as builder

WORKDIR /app
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir --user -r requirements.txt

FROM python:3.11-slim as runner

WORKDIR /app
# Run as non-root user for enterprise container security
RUN addgroup --system aegis && adduser --system --group aegis

COPY --from=builder /root/.local /home/aegis/.local
COPY . /app

ENV PATH=/home/aegis/.local/bin:$PATH \
    PYTHONUNBUFFERED=1 \
    PORT=8000

USER aegis

EXPOSE 8000

HEALTHCHECK --interval=20s --timeout=3s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health')" || exit 1

CMD ["python", "-m", "uvicorn", "aegis.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

---

## 2. Standalone Container Execution

### Build the Image
```bash
docker build -t aegis-gateway:latest .
```

### Run with Resource Bounds
Enforce memory and CPU caps to guarantee predictable noisy-neighbor isolation:

```bash
docker run -d \
  --name aegis-gateway \
  -p 8000:8000 \
  --cpus="2.0" \
  --memory="2g" \
  --restart unless-stopped \
  -e GEMINI_API_KEY="your-gemini-key" \
  -e OPENAI_API_KEY="your-openai-key" \
  -e SIMILARITY_THRESHOLD="0.82" \
  aegis-gateway:latest
```

---

## 3. Full Production Docker Compose Stack (Aegis + Redis + Prometheus)

This multi-container topology provisions Aegis alongside Redis Vector Search and Prometheus telemetry scraping:

```yaml
version: "3.8"

services:
  aegis:
    image: aegis-gateway:latest
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "8000:8000"
    environment:
      - PORT=8000
      - GEMINI_API_KEY=${GEMINI_API_KEY}
      - OPENAI_API_KEY=${OPENAI_API_KEY}
      - SIMILARITY_THRESHOLD=0.82
      - CACHE_TTL_SECONDS=86400
    depends_on:
      - redis
    restart: always
    deploy:
      resources:
        limits:
          cpus: "2.0"
          memory: 2048M
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 15s
      timeout: 3s
      retries: 3

  redis:
    image: redis/redis-stack-server:latest
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    restart: always

  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    restart: always

volumes:
  redis_data:
```

### Starting the Stack
```bash
docker-compose up -d
```
All endpoints will be available:
* Aegis Gateway & Dashboard: `http://localhost:8000/dashboard`
* Prometheus Telemetry: `http://localhost:9090`
