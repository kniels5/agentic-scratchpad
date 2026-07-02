---
alwaysApply: true
---

# Git Workflow Rules

## Commit Messages

- Use conventional commits format: `type(scope): description`
- Types: feat, fix, docs, style, refactor, test, chore
- Keep subject line under 72 characters
- Use imperative mood: "Add feature" not "Added feature"

## Examples

```
feat(auth): add password reset functionality
fix(api): handle null response from external service
docs(readme): update installation instructions
refactor(utils): extract date formatting helpers
```

## Branching

- Feature branches: `feature/description`
- Bug fixes: `fix/description`
- Keep branches focused on single changes

## Pull Requests

- Write clear PR descriptions explaining the "why"
- Link to related issues
- Keep PRs small and reviewable
