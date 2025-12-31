# Testing Strategy

This page explains the **testing approach and standards** used in the **Animation Arcade** project to ensure reliability and maintainability.

---

## Testing Goals

- Prevent regressions
- Ensure consistent behavior
- Catch issues early in development
- Maintain confidence in code changes

All tests are **automatically executed** during pre-commit and CI runs.

---

## Writing Tests with Jest

- Use descriptive test names
- Follow `describe` and `it` blocks
- Test expected behavior and edge cases
- Keep tests isolated and deterministic

Example:

```js
describe('sum utility', () => {
  it('adds two numbers correctly', () => {
    expect(sum(2, 3)).toBe(5);
  });
});

```

➡️ Next: **[Commit Message Guidelines](Commit-Message-Guidelines)**     
⬅️ Back to **[Wiki Home](Home)**
