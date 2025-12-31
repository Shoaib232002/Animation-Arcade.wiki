# Continuous Integration (CI)

This page explains the **Continuous Integration (CI) pipeline** used in the **Animation Arcade** project to ensure code quality, consistency, and stability before changes are merged.

## When CI Runs

CI is triggered automatically on:

- Pushes to the `main` branch
- Pull requests opened against the `main` branch
- Updates to existing pull requests

---

## CI Workflow Steps

Each CI run performs the following steps in order:

1. Check out the repository
2. Install project dependencies
3. Run **ESLint** for JavaScript linting
4. Run **Stylelint** for CSS linting
5. Execute **Jest** test suites
6. Validate commit history and messages

Any failure will mark the workflow as **failed**.

---

## Pull Request Merge Requirements

A pull request **cannot be merged** unless:

- All CI checks complete successfully
- Required code reviews are approved
- There are no merge conflicts with `main`

These rules ensure stability and consistency across the codebase.

---

## Viewing CI Results

To inspect CI results:

1. Open the pull request on GitHub
2. Navigate to the **Checks** tab
3. Click on any job to view detailed logs and error messages

---

➡️ Next: **[Contribution Guide](Contribution-Guide)**  
⬅️ Back to **[Wiki Home](Home)**
