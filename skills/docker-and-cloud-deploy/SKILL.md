---
name: docker-and-cloud-deploy
description: Containerize applications and design reliable CI/CD and cloud deployment workflows. Use when writing Dockerfiles, docker-compose configs, Kubernetes manifests, or deploy scripts.
---

# Docker & Cloud Deploy

## Checklist
1. Multi-stage Dockerfiles: minimal runtime base image, pinned versions, non-root user, clean layer caching.
2. `.dockerignore` excluding `.git`, `node_modules`, build artifacts, and secrets.
3. Health/readiness probes, graceful shutdown (`SIGTERM`), and explicit resource limits.
4. Externalized config via env vars/secret manager; never bake secrets into images.
5. CI/CD: build once, scan, run tests, deploy with rollback strategy and post-deploy smoke checks.
