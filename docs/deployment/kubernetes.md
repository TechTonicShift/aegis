# Kubernetes Production Manifests & Helm Architecture

This guide details enterprise Kubernetes deployment specifications for running Aegis as an internal high-availability reverse proxy across private VPCs.

---

## 1. Complete Production Manifest (`k8s-aegis.yaml`)

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: aegis-system

---
apiVersion: v1
kind: ConfigMap
metadata:
  name: aegis-config
  namespace: aegis-system
data:
  PORT: "8000"
  SIMILARITY_THRESHOLD: "0.82"
  EMBEDDER_TYPE: "gemini"
  CACHE_ENABLED: "true"
  CIRCUIT_BREAKER_FAILURES: "3"
  CIRCUIT_BREAKER_RECOVERY: "30"

---
apiVersion: v1
kind: Secret
metadata:
  name: aegis-secrets
  namespace: aegis-system
type: Opaque
stringData:
  GEMINI_API_KEY: "your-gemini-api-key"
  OPENAI_API_KEY: "your-openai-api-key"

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: aegis-gateway
  namespace: aegis-system
  labels:
    app.kubernetes.io/name: aegis-gateway
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app.kubernetes.io/name: aegis-gateway
  template:
    metadata:
      labels:
        app.kubernetes.io/name: aegis-gateway
    spec:
      containers:
        - name: gateway
          image: ghcr.io/techtonicshift/aegis:latest
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 8000
              name: http
          envFrom:
            - configMapRef:
                name: aegis-config
            - secretRef:
                name: aegis-secrets
          resources:
            requests:
              cpu: "250m"
              memory: "512Mi"
            limits:
              cpu: "1000m"
              memory: "1536Mi"
          livenessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 5
            periodSeconds: 10
            timeoutSeconds: 3
            failureThreshold: 3
          readinessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 3
            periodSeconds: 5
            timeoutSeconds: 2

---
apiVersion: v1
kind: Service
metadata:
  name: aegis-service
  namespace: aegis-system
spec:
  type: ClusterIP
  ports:
    - port: 80
      targetPort: 8000
      name: http
  selector:
    app.kubernetes.io/name: aegis-gateway

---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: aegis-hpa
  namespace: aegis-system
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: aegis-gateway
  minReplicas: 3
  maxReplicas: 25
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70

---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: aegis-pdb
  namespace: aegis-system
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app.kubernetes.io/name: aegis-gateway
```

---

## 2. Cluster Deployment & Internal DNS Routing

Apply the manifest:

```bash
kubectl apply -f k8s-aegis.yaml
```

Once running, internal cluster workloads (microservices, agents, LangChain workers) route traffic via the internal Kubernetes DNS address:

```text
http://aegis-service.aegis-system.svc.cluster.local/v1
```

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://aegis-service.aegis-system.svc.cluster.local/v1",
    api_key="not-needed"
)
```

---

## 3. External Ingress with Automated TLS (`cert-manager`)

To expose the control plane dashboard and gateway to developers outside the cluster:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: aegis-ingress
  namespace: aegis-system
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
    nginx.ingress.kubernetes.io/proxy-read-timeout: "120"
    nginx.ingress.kubernetes.io/proxy-send-timeout: "120"
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - aegis.internal.yourcorp.com
      secretName: aegis-tls-cert
  rules:
    - host: aegis.internal.yourcorp.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: aegis-service
                port:
                  number: 80
```
