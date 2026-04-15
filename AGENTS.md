# AGENTS.md

This repository is intentionally minimal and is used as an agentic scratchpad.

## Scope

- Make focused, reversible changes.
- Keep edits easy to review.
- Avoid introducing heavy scaffolding unless explicitly requested.

## Repository Layout

- `README.md`: short project label/description.
- `AGENTS.md`: operating guidance for autonomous contributors.

## Working Agreement for Agents

1. Read the current task carefully and implement only what is requested.
2. Prefer small commits with descriptive messages.
3. Run relevant validation for the change (if any commands or tests exist).
4. Do not add secrets, credentials, or private tokens to the repository.
5. Preserve existing behavior unless the task explicitly asks for behavior changes.

## Style

- Prefer clear, direct prose and code over cleverness.
- Keep comments brief and only where context is not obvious.
- Use ASCII by default unless the file already requires Unicode.

## Pull Requests

- Summarize what changed and why.
- Note what was validated (or why validation was not possible).
- Call out follow-up work only when it is concrete and actionable.
