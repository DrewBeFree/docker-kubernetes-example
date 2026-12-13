# Docker + Kubernetes Example

Minimal self-contained example using Python/Flask.

## Prerequisites
- Docker
- Minikube or kind (for local K8s)
- kubectl

## Docker

Build and run locally:

```bash
docker build -t flask-k8s-example:latest .
docker run -p 5000:5000 flask-k8s-example:latest
```

Visit http://localhost:5000

## Kubernetes (Minikube)

```bash
minikube start
docker build -t flask-k8s-example:latest .
minikube image load flask-k8s-example:latest
kubectl apply -f k8s/
minikube service flask-app-service
```

## Verification
- `docker ps` shows container
- `kubectl get pods` shows 2 replicas
- `kubectl get svc` shows service

## Files
- app.py: Flask app
- Dockerfile
- requirements.txt
- k8s/deployment.yaml
- k8s/service.yaml
- .gitignore
