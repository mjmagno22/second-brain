---
name: obsidian-second-brain
description: Obsidian vault set up as the Claude Code memory system
metadata:
  type: reference
---

# Obsidian Second Brain Setup

- **Vault location**: `C:\Users\magno\OneDrive\SecondBrain\`
- **Created**: 2026-06-18
- **Purpose**: Replaces the old memory system at `C:\Users\magno\.claude\projects\C--Users-magno\memory\`

## What goes here
- `user` type — who the user is (role, expertise, preferences)
- `feedback` type — corrections and guidance
- `project` type — ongoing work, goals, constraints
- `reference` type — links to resources

## How it works with Claude Code
The CLAUDE.md file at `C:\Users\magno\.claude\CLAUDE.md` now points here.
Memories are markdown files with YAML frontmatter:
```markdown
---
name: short-kebab-slug
description: one-line summary
metadata:
  type: user | feedback | project | reference
---
```

## Links
- [[github-profile]] — your GitHub profile
- [[index]] — vault welcome page
