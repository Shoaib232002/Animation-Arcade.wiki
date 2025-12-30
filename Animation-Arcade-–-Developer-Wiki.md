# Animation Arcade – Developer Wiki

This document serves as the single source of truth for development workflows, automation, testing strategy, CI/CD processes, and contribution guidelines for the **Animation Arcade** project.

---

## Table of Contents

* Development Workflow
* Testing Strategy
* Commit Message Guidelines
* Pre-commit Validation
* Continuous Integration
* Contribution Guide
* Troubleshooting
* Environment Requirements

---

## Development Workflow

### Standard Automated Workflow

The project is designed to be fully automated and requires minimal manual intervention.

#### Workflow Steps

1. Make changes to the codebase
2. Save files
3. Stage and commit changes:

```bash
git add .
git commit -m "feat: your change description"
```

4. The following validations run automatically on commit:

   * ESLint for JavaScript validation
   * Stylelint for CSS validation
   * Jest tests (only for changed files)
   * Commitlint for commit message validation

5. If all checks pass, the commit succeeds

6. Push changes to the remote repository:

```bash
git push
```

---

### Optional Watch Mode

For continuous feedback during development:

```bash
npm run test:watch
```

* Tests automatically rerun on every file save
* Recommended for rapid iteration
* Optional, as pre-commit hooks already enforce validation

---

## Testing Strategy

### Test Directory Structure

```text
Animation-Arcade/
├── __tests__/
│   └── add.test.js
├── js/
│   └── add.js
└── ...
```

* All tests reside inside the `__tests__` directory
* Each source file should have a corresponding test file
* Naming convention: `filename.test.js`

---

### Writing Tests

Example Jest test:

```javascript
import { yourFunction } from "../js/yourFile.js";

describe("yourFunction()", () => {
  test("should return expected output", () => {
    expect(yourFunction(input)).toBe(expectedOutput);
  });
});
```

---

### Running Tests

```bash
npm test
npm run test:watch
```

Tests are automatically executed during the commit process and in CI pipelines.

---

## Commit Message Guidelines

This project follows the **Conventional Commits** specification.

### Format

```text
<type>(<scope>): <subject>
```

### Allowed Types

* `feat` – New features
* `fix` – Bug fixes
* `docs` – Documentation changes
* `style` – Formatting and style changes
* `refactor` – Code refactoring
* `test` – Test additions or updates
* `chore` – Maintenance tasks

### Examples

Valid:

```bash
feat: add animation carousel
fix: resolve hover animation bug
docs: update setup instructions
```

Invalid:

```bash
Added new feature
fixed bug
```

Invalid commit messages are blocked automatically.

---

## Pre-commit Validation

All commits trigger automated validation using Husky.

### Checks Performed

1. ESLint – JavaScript code quality
2. Stylelint – CSS code quality
3. Jest – Tests for modified files
4. Commitlint – Commit message validation

If any check fails, the commit is rejected.

### Restoring Hooks

If pre-commit hooks are not running:

```bash
npm run prepare
```

---

## Continuous Integration

### CI Triggers

* Pushes to the `main` branch
* Pull requests targeting the `main` branch

### CI Pipeline Actions

* ESLint validation
* Stylelint validation
* Full Jest test suite execution
* Build verification

All checks must pass before a pull request can be merged.

---

## Contribution Guide

### Contribution Steps

1. Fork the repository
2. Clone the fork:

```bash
git clone https://github.com/YOUR_USERNAME/Animation-Arcade.git
cd Animation-Arcade
nvm use
npm install
```

3. Create a feature branch:

```bash
git checkout -b feature/your-feature-name
```

4. Implement changes and add tests
5. Commit changes using conventional commits:

```bash
git commit -m "feat: add new animation feature"
```

6. Push changes:

```bash
git push origin feature/your-feature-name
```

7. Open a pull request targeting the `main` branch

---

### Contribution Rules

* Follow conventional commit format
* Add tests for new functionality
* Ensure all automated checks pass
* Keep commits focused and well-scoped

---

## Troubleshooting

### Commit Rejected by Tests

* Review the error output in the terminal
* Fix failing tests
* Run `npm test` locally
* Commit again

---

### ESLint or Stylelint Errors

```bash
npm run lint
npm run lint:css
```

Fix reported issues and recommit.

---

### Invalid Commit Message

Use the required format:

```bash
feat: concise change description
```

---

### Husky Hooks Not Executing

```bash
npm run prepare
```

---

### Node or npm Version Issues

```bash
nvm use
node -v
npm -v
```

Ensure versions align with project requirements.

---

## Environment Requirements

* Node.js v24.11.1 (defined in `.nvmrc`)
* npm v10 or higher
* Git

---

This document is intended to be maintained as a single comprehensive reference for developers working on Animation Arcade.
