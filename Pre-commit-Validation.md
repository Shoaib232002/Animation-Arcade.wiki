# Pre-commit Validation

This page explains the **automated checks** that run before every commit in the **Animation Arcade** project.

---

## Tools Used

| Tool | Purpose |
|----|--------|
| **Husky** | Git hook management |
| **ESLint** | JavaScript linting |
| **Stylelint** | CSS linting |
| **Jest** | Automated testing |
| **Commitlint** | Commit message validation |

---

## Validation Flow

On every `git commit`, the following run automatically:

1. ESLint checks JavaScript files
2. Stylelint checks CSS files
3. Jest runs tests
4. Commitlint validates the commit message

If **any step fails**, the commit is blocked.

---

## Running Checks Manually

```bash
npm run lint
npm test

```

➡️ Next: **[Continuous Integration](Continuous-Integration)**       
⬅️ Back to **[Wiki Home](Home)**
