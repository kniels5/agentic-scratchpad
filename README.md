# agentic-scratchpad

A scratchpad repository with Claude Code best practices configuration.

## Claude Code Setup

This repository includes a default best practice setup for [Claude Code](https://claude.ai/code).

### File Structure

```
├── CLAUDE.md                    # Main project context (shared with team)
├── CLAUDE.local.md.example      # Template for personal preferences
├── .claude/
│   ├── settings.json            # Hooks and permissions configuration
│   └── rules/
│       ├── testing.md           # Testing conventions (loads for test files)
│       ├── api-design.md        # API design rules (loads for API files)
│       └── git-workflow.md      # Git conventions (always loads)
└── .gitignore                   # Includes CLAUDE.local.md
```

### File Hierarchy

Claude Code loads configuration files in this order (more specific takes precedence):

1. `~/.claude/CLAUDE.md` - User-level, applies to all projects
2. `./CLAUDE.md` - Project root, shared with team
3. `./CLAUDE.local.md` - Personal preferences (gitignored)
4. `./.claude/rules/*.md` - Topic-specific rules, loaded on demand
5. `./subdirectory/CLAUDE.md` - Subdirectory rules, loaded when working in that directory

### Getting Started

1. **Customize `CLAUDE.md`**: Update the tech stack, commands, and project-specific conventions
2. **Set up personal preferences**: Copy `CLAUDE.local.md.example` to `CLAUDE.local.md` and customize
3. **Add topic rules**: Create new `.md` files in `.claude/rules/` for specific domains

### Rule File Format

Rules in `.claude/rules/` use YAML frontmatter for conditional loading:

```markdown
---
alwaysApply: false
paths: src/api/**/*.ts, src/routes/**/*.ts
---

# API Design Rules

Your rules here...
```

- `alwaysApply: true` - Always loads this rule
- `alwaysApply: false` with `paths:` - Only loads when working with matching files

### Best Practices

- **Keep it concise**: Under 200 lines per file (ideally under 100)
- **Universal rules only**: If it doesn't apply to every task, don't put it in root `CLAUDE.md`
- **Progressive disclosure**: Point to docs instead of inlining everything
- **Use hooks for deterministic actions**: Things that must happen every time go in `settings.json`
- **Prune regularly**: If removing a line wouldn't cause mistakes, remove it

### Hooks

Configure hooks in `.claude/settings.json` for deterministic actions:

```json
{
  "hooks": {
    "preCommit": ["npm run lint", "npm run test"],
    "postFileEdit": ["npm run format"]
  }
}
```

## License

MIT
