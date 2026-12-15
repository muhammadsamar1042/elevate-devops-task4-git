# Git Workflow & Task 4 Execution Log

## 1. Branching Strategy
- **`main`**: Production-ready branch containing verified releases (`v1.0.0`).
- **`dev`**: Integration branch where feature changes are tested before merging to `main`.
- **`feature/docker-healthcheck`**: Feature branch used to develop Docker and healthcheck files.

## 2. Pull Request Flow
1. Developed `Dockerfile`, `index.html`, and `healthcheck.sh` on `feature/docker-healthcheck` and merged into `main`/`dev`.
2. Added `docker-compose.yml` on `dev` and merged `dev` into `main` via GitHub Pull Request #1.

## 3. Ignore Rules & Tagging
- `.gitignore` excludes `.env`, `*.log`, `*.tmp`, and local state/cache files.
- Annotated release tag `v1.0.0` marks the stable Task 4 release on `main`.
