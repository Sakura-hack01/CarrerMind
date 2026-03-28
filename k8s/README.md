Kubernetes manifests for CareerMind

Usage

- Build and push images (replace <registry> in manifests):

```
# from repo root
docker build -t <registry>/careermind-server:latest -f server/Dockerfile ./server
docker build -t <registry>/careermind-client:latest -f client/Dockerfile ./client
docker push <registry>/careermind-server:latest
docker push <registry>/careermind-client:latest
```

- Create secret (edit `k8s/secret-example.yaml` then run):

```
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/secret-example.yaml
kubectl apply -f k8s/server-deployment.yaml
kubectl apply -f k8s/server-service.yaml
kubectl apply -f k8s/client-deployment.yaml
kubectl apply -f k8s/client-service.yaml
kubectl apply -f k8s/ingress.yaml
```

Notes
- Replace `example.com` and image registry references before applying.
- This assumes an NGINX ingress controller is present in the cluster.
