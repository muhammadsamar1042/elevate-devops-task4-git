# Task 4: Version-Controlled DevOps Project with Git

A DevOps sample repository demonstrating structured Git version control on **CentOS Stream 9**.

## Repository Structure
- `Dockerfile` — Lightweight Nginx container image definition.
- `docker-compose.yml` — Service orchestration setup for local testing.
- `index.html` — Static web page served by Nginx.
- `healthcheck.sh` — Bash healthcheck script for container monitoring.
- `WORKFLOW.md` — Detailed documentation of branches, PRs, `.gitignore`, and tags.
- `.gitignore` — Excludes sensitive `.env` and temporary log files.

## Git Practices Applied
- **Branches:** `main`, `dev`, and `feature/docker-healthcheck`
- **Merging:** Completed via GitHub Pull Requests
- **Release Tag:** `v1.0.0`
