# Kanban Dashboard – CI/CD with Docker, Jenkins & AWS EC2

## Architecture
GitHub (push) → Webhook → Jenkins (EC2) → Docker build → Docker Hub → Deploy on EC2 (blue-green via nginx) → Health check

- **App URL:** http://65.0.10.135
- **Jenkins:** http://65.0.10.135:8080
- **Docker Hub:** https://hub.docker.com/r/monishasridhar/docker-repo
- **GitHub:** https://github.com/moni15sha/kanban-dashboard

## 1. Application
- Vite + React Kanban Task Manager
- Dev: `npm install && npm run dev` (port 5173)
- Build: `npm run build` → `dist/`
- No environment variables required

## 2. Dockerfile
- Multi-stage: `node:20-alpine` (build) → `nginxinc/nginx-unprivileged:1.27-alpine` (runtime)
- Only `dist/` copied to the final image (~74 MB)
- `EXPOSE 8080` only, `HEALTHCHECK` with wget on 127.0.0.1:8080

## 3. Docker Security
- Minimal alpine base images
- Non-root user (`USER nginx`), verified with `docker inspect`
- No secrets in the image; `.dockerignore` excludes .env, .git, node_modules
- Trivy secret scan: no secrets found

## 4. Registry & Versioning
- Docker Hub repo: `monishasridhar/docker-repo`
- Tags: `<BUILD_NUMBER>-<GIT_SHA>` (e.g. `7-a1b2c3d`), never `latest` only

## 5. AWS Infrastructure
- EC2 Ubuntu 24.04, region ap-south-1
- Docker, Jenkins, host nginx on the same instance
- Security Group: 22 (SSH), 80 (app), 8080 (Jenkins) only

## 6. Jenkins Configuration
- Plugins: Git, Pipeline, Docker Pipeline, GitHub Integration, Credentials Binding, Stage View
- Credential ID `dockerhub-creds` (Docker Hub token), stored in Jenkins only, never in code
- Pipeline job `jenkins-cicd` → Pipeline script from SCM → `Jenkinsfile`

## 7. Pipeline Stages
1. Checkout
2. Docker Build & Tag
3. Registry Login & Push
4. Deploy to EC2 (Blue-Green)
5. Health Check (Docker health = healthy AND HTTP 200)
6. Switch Traffic (nginx reload, remove old container)
7. Post: success message / failure → rollback

## 8. GitHub Webhook
- `http://65.0.10.135:8080/github-webhook/` (push events)
- Every push triggers a build automatically ("Started by GitHub push")

## 9. Health Check & Validation
Deployment succeeds only if the container is running, Docker health is `healthy`, and curl returns HTTP 200.

## 10. Logging & Monitoring
- Build #4 = intentional failure (broken healthcheck) → Health Check failed, traffic not switched, old version kept serving
- Debug commands: `docker ps`, `docker logs <name>`, `docker inspect --format '{{json .State.Health}}' <name>`

## 11. Resource Limits
`--memory=256m --memory-swap=256m --cpus=0.5`
- Instance has 2 vCPU / 4 GB, shared with Jenkins (~1.5 GB) and Docker builds (~1 GB)
- App (static nginx) uses ~5–20 MB, so 256 MB gives plenty of headroom and can never starve Jenkins
- During blue-green, 2 containers = 512 MB / 1 CPU, still safe

## 12. Zero-Downtime Deployment (Blue-Green)
- Blue = port 8081, Green = port 8082, host nginx on port 80 routes to the live one
- New container starts alongside the old → health check → nginx reload → old removed
- Failure = no switch = automatic rollback
- Verified with a curl loop: continuous HTTP 200 during deploys

## Screenshots
See the `screenshots/` folder.
