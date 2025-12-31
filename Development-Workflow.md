# Development Workflow

This page describes the **standard development workflow** followed in the **Animation Arcade** project, from making changes locally to submitting a pull request.

---

## Workflow Overview

The project follows an **automation-first workflow**:

1. Create a feature branch
2. Make code changes
3. Run automated checks locally
4. Commit using Conventional Commits
5. Push changes to GitHub
6. Open a pull request
7. CI validates before merge

---

## Branching Strategy

- `main` → Stable production-ready branch
- `feature/*` → New features
- `fix/*` → Bug fixes
- `chore/*` → Maintenance tasks
- `docs/*` → Documentation updates

### Create a New Branch

```bash
git checkout -b feature/your-feature-name
```
➡️ Next: **[Testing Strategy](Testing-Strategy)**   
⬅️ Back to **[Wiki Home](Home)**