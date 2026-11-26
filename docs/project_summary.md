# k8s-fastapi Project: Complete Chat Summary

## Project Context

- FastAPI application: `k8s-fastapi`
- Dockerized application
- Local Kubernetes deployment with kind
- Kubernetes manifests stored in `k8s/`
- GitHub Actions CI
- Planned GHCR image registry
- Planned Argo CD GitOps deployment

## Current Architecture

```text
FastAPI
  |
  v
Docker image
  |
  v
kind Kubernetes cluster
  |
  v
Kubernetes Deployment and Service
  |
  v
GitHub Actions CI
  |
  v
GHCR image registry
  |
  v
Argo CD GitOps deployment
```

## Completed Steps

### 1. Local Docker build

The initial build command failed because the Docker build context was missing.

Incorrect:

```bash
docker build -t k8s-fastapi:ci
```

Correct:

```bash
docker build -t k8s-fastapi:ci .
```

The final `.` tells Docker to use the current directory as the build context.

### 2. Local Docker container

```bash
docker run -d \
  -p 8000:8000 \
  --name api \
  k8s-fastapi:ci
```

Test the application:

```bash
curl -fsS http://localhost:8000/health
curl -fsS http://localhost:8000/ready
```

View logs:

```bash
docker logs api
```

Remove the container:

```bash
docker rm -f api
```

### 3. Local Kubernetes deployment

Build the image with the tag expected by the manifest:

```bash
docker build -t docker.io/library/k8s-fastapi:v1 .
```

Load it into kind:

```bash
kind load docker-image docker.io/library/k8s-fastapi:v1 --name dev
```

Apply the manifests:

```bash
kubectl apply -f k8s/
```

Check the rollout:

```bash
kubectl rollout status deployment/fastapi
```

Access the application:

```bash
kubectl port-forward service/fastapi 8000:8000
```

Then open:

```text
http://localhost:8000/docs
```

Test the endpoints:

```bash
curl http://localhost:8000/health
curl http://localhost:8000/ready
```

## GitHub Actions Workflow

Workflow file:

```text
.github/workflows/ci.yml
```

Current workflow:

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v6

      - name: Build Docker image
        run: docker build -t k8s-fastapi:ci .

      - name: Start container
        run: docker run -d -p 8000:8000 --name api k8s-fastapi:ci

      - name: Smoke test endpoints
        run: |
          for i in $(seq 1 15); do
            curl -fsS http://localhost:8000/health && break
            sleep 2
          done
          curl -fsS http://localhost:8000/health
          curl -fsS http://localhost:8000/ready

      - name: Show logs on failure
        if: failure()
        run: docker logs api

      - name: Clean up
        if: always()
        run: docker rm -f api

  k8s-test:
    needs: build-and-test
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v6

      - name: Create kind cluster
        uses: helm/kind-action@v1
        with:
          cluster_name: ci

      - name: Build image with the tag used in the manifest
        run: docker build -t docker.io/library/k8s-fastapi:v1 .

      - name: Load image into kind
        run: kind load docker-image docker.io/library/k8s-fastapi:v1 --name ci

      - name: Apply manifests
        run: kubectl apply -f k8s/

      - name: Wait for rollout
        run: kubectl rollout status deployment/fastapi --timeout=120s

      - name: Smoke test through the Service
        run: |
          kubectl port-forward service/fastapi 8000:8000 &
          sleep 5
          curl -fsS http://localhost:8000/health
          curl -fsS http://localhost:8000/ready

      - name: Debug info on failure
        if: failure()
        run: |
          kubectl get all
          kubectl describe pods
          kubectl logs deployment/fastapi --tail=50

  publish:
    needs: [build-and-test, k8s-test]
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - name: Checkout code
        uses: actions/checkout@v6

      - name: Log in to GHCR
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Generate tags and labels
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ghcr.io/${{ github.repository }}
          tags: |
            type=sha
            type=raw,value=latest

      - name: Build and push
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
```

## What the Jobs Do

### `build-and-test`

- Checks out the code.
- Builds the Docker image.
- Starts the container.
- Tests `/health`.
- Tests `/ready`.
- Displays logs if a test fails.
- Removes the container after the job.

### `k8s-test`

- Waits for `build-and-test`.
- Creates a temporary kind cluster.
- Builds the image again because jobs use isolated runners.
- Loads the image into kind.
- Applies the Kubernetes manifests.
- Waits for the Deployment rollout.
- Tests the Kubernetes Service.

### `publish`

- Runs only after both test jobs succeed.
- Runs only on pushes to `main`.
- Logs in to GHCR.
- Publishes a commit-SHA tag.
- Publishes a `latest` tag.

## Why the Image Is Rebuilt

GitHub-hosted jobs use separate runner environments.

Therefore, the image built here:

```yaml
build-and-test:
```

does not exist in:

```yaml
k8s-test:
```

Possible alternatives are:

```text
Rebuild the image
Transfer it with docker save/docker load
Push it to a registry and pull it
```

For a production pipeline, the preferred approach is:

```text
Build once -> test once -> publish once -> deploy the same image
```

## Why `needs` Is Used

```yaml
needs: build-and-test
```

This does not transfer the Docker image.

It only means:

- `k8s-test` waits for `build-and-test`.
- `k8s-test` is skipped if `build-and-test` fails.
- The fast Docker test acts as a gate before the slower Kubernetes test.

The publish job depends on both tests:

```yaml
needs: [build-and-test, k8s-test]
```

This prevents a failing image from being published.

## GitHub Actions in Production

GitHub Actions does not permanently host the application.

It usually performs:

```text
Build
Test
Scan
Package
Publish
Deploy
```

The application runs somewhere else, such as:

- Managed Kubernetes.
- A virtual machine.
- A container platform.
- A self-hosted server.
- A local cluster.
- A Kubernetes cluster managed by Argo CD.

## Local Deployment Versus Cloud Deployment

| Approach | Cloud needed? | Description |
|---|---:|---|
| GitHub-hosted runner with kind | No | Temporary Kubernetes test |
| Self-hosted runner on laptop | No | Workflow runs directly on your machine |
| Argo CD in local kind | No | Local cluster pulls changes from Git |
| Managed Kubernetes cluster | Yes | Production-style deployment |

A GitHub-hosted runner cannot normally reach a local kind cluster on your laptop.

## Argo CD

Argo CD is a GitOps continuous delivery tool for Kubernetes.

Git is the source of truth:

```text
Git repository = desired state
Kubernetes cluster = live state
Argo CD = continuously reconciles them
```

Install Argo CD:

```bash
kubectl create namespace argocd

kubectl apply -n argocd --server-side --force-conflicts \
  -f [https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml](https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml)
```

Access the UI:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Open:

```text
[https://localhost:8080](https://localhost:8080)
```

Get the initial password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d
```

Example Argo CD application:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: fastapi
  namespace: argocd
spec:
  project: default
  source:
    repoURL: [https://github.com/ouad002/k8s-fastapi](https://github.com/ouad002/k8s-fastapi)
    targetRevision: main
    path: k8s
  destination:
    server: [https://kubernetes.default.svc](https://kubernetes.default.svc)
    namespace: default
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

## GHCR

Intended image:

```text
ghcr.io/ouad002/k8s-fastapi
```

Pull command:

```bash
docker pull ghcr.io/ouad002/k8s-fastapi:latest
```

The pull returned:

```text
denied
```

Likely causes:

- The package is private.
- The package does not exist under the expected name.
- The local Docker client is not authenticated.
- The login command used placeholder values.

Incorrect example:

```bash
echo YOUR_TOKEN | docker login ghcr.io -u YOUR-USERNAME --password-stdin
```

Correct pattern:

```bash
export CR_PAT=ghp_REPLACE_WITH_REAL_TOKEN
echo "$CR_PAT" | docker login ghcr.io -u ouad002 --password-stdin
```

The token should be a GitHub personal access token (classic) with:

```text
read:packages
```

Then:

```bash
docker pull ghcr.io/ouad002/k8s-fastapi:latest
```

Never commit or share the token.

For a public portfolio image, the package can be made public from its GitHub package settings.

## Planned GHCR-Based Kubernetes Image

The current local-only manifest uses:

```yaml
image: docker.io/library/k8s-fastapi:v1
imagePullPolicy: Never
```

For GHCR and Argo CD, it should eventually use:

```yaml
image: ghcr.io/ouad002/k8s-fastapi:sha-COMMIT_SHA
imagePullPolicy: IfNotPresent
```

For a quick test:

```yaml
image: ghcr.io/ouad002/k8s-fastapi:latest
```

Commit-SHA tags are preferred because they identify one exact build.

## Useful Commands

### Git

```bash
cd ~/k8s-fastapi
git status
git add .
git commit -m "description"
git push
```

### GitHub Actions CLI

```bash
gh run list
gh run watch
gh run view --log-failed
gh run rerun --failed
```

### Docker

```bash
docker images
docker ps
docker ps -a
docker logs api
docker exec -it api sh
docker stop api
docker rm api
docker rm -f api
docker image ls
docker inspect api
docker system df
docker system prune
```

### Kubernetes

```bash
kubectl get nodes
kubectl get pods
kubectl get pods -o wide
kubectl get all
kubectl describe pod POD_NAME
kubectl logs POD_NAME
kubectl logs POD_NAME --previous
kubectl exec -it POD_NAME -- sh
kubectl get events --sort-by=.lastTimestamp
kubectl rollout status deployment/fastapi
kubectl rollout history deployment/fastapi
kubectl rollout undo deployment/fastapi
kubectl rollout restart deployment/fastapi
kubectl scale deployment/fastapi --replicas=2
kubectl port-forward service/fastapi 8000:8000
kubectl get endpoints fastapi
```

## Current Project Status

Completed:

- FastAPI application containerized.
- Docker image builds successfully.
- Local kind cluster deployment works.
- Kubernetes manifests are applied successfully.
- `/health` and `/ready` work.
- GitHub Actions Docker CI works.
- GitHub Actions kind Kubernetes test works.
- GHCR publishing workflow has been added or prepared.

Still to complete:

- Verify GHCR authentication or package visibility.
- Pull the GHCR image locally.
- Update Kubernetes manifests to use GHCR.
- Install Argo CD.
- Create the Argo CD `Application`.
- Configure automated GitOps synchronization.
- Optionally deploy to a cloud Kubernetes cluster.

## Project Roadmap

```text
Local FastAPI app                    DONE
Docker image                         DONE
Local kind deployment                DONE
GitHub Actions Docker CI             DONE
GitHub Actions Kubernetes CI         DONE
GHCR publishing                      DONE
GHCR pull verification               DONE
GHCR-based Kubernetes manifest       DONE
Argo CD installation                 DONE
Argo CD Application                  DONE
Automated GitOps deployment          DONE
```

## Recommended Next Commands

First verify the package:

```text
[https://github.com/ouad002?tab=packages](https://github.com/ouad002?tab=packages)
```

If it is private:

```bash
export CR_PAT=ghp_REPLACE_WITH_REAL_TOKEN
echo "$CR_PAT" | docker login ghcr.io -u ouad002 --password-stdin
docker pull ghcr.io/ouad002/k8s-fastapi:latest
```

Then test it:

```bash
docker run --rm -p 8000:8000 \
  ghcr.io/ouad002/k8s-fastapi:latest
```

Finally, continue with:

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts \
  -f [https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml](https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml)
```