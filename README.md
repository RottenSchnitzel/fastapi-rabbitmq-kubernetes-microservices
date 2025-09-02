


# Microservices Boilerplate (Demo)

Minimal layout for a Python microservices demo with:
- Caddy (reverse proxy for API)
- api (FastAPI)
- service1
- service2
- RabbitMQ (message broker)
- PostgreSQL (database)


## Local Development (Docker Compose)

Build and run everything:

```sh
make build
make up
```

Access API docs at: http://localhost:8000/docs (proxied by Caddy)


## Kubernetes Deployment

### Single-node (e.g. Minikube)
1. Start Minikube: `minikube start`
2. Deploy: `kubectl apply -f k8s/`
3. Get Caddy port: `kubectl get svc caddy`
4. Access API at `<minikube_ip>:<nodePort>`

### Multi-node (e.g. k3s, kubeadm, cloud)
1. Set up your cluster (see provider docs)
2. Deploy: `kubectl apply -f k8s/`
3. Get Caddy port: `kubectl get svc caddy`
4. Access API at `<server_ip>:<nodePort>`

## Notes
- This is a minimal demo. No persistence for PostgreSQL.
- All manifests are in `k8s/`.
- For real projects, add secrets, storage, monitoring, etc.