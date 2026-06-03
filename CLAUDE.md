# Claude Code — AI Second Brain

## Project Goal

Build a personal "second brain" system powered by Claude, connected to:
- **GitHub** — version control for all notes, code, and agents
- **Obsidian** — knowledge base and note-taking vault
- **Claude Code** — agentic task execution from the terminal
- **Custom agents** — specialized Claude agents for recurring tasks

## Repository Structure (planned)

```
AI/
├── CLAUDE.md          # This file — Claude Code context
├── agents/            # Custom agent definitions and prompts
├── obsidian-vault/    # Obsidian notes (or symlink to vault)
├── scripts/           # Automation scripts
└── memory/            # Persistent memory for Claude
```

## Key Conventions

- **Commit often** — commit after each meaningful change with a clear message
- **Branch per feature** — use branches for new agents or experiments
- **Document agents** — each agent in `agents/` should have a README explaining its purpose and usage
- **Memory files** — store long-term context in `memory/` as markdown files

## Connected Tools

| Tool | Purpose |
|------|---------|
| Claude Code CLI | Run agents, edit files, execute tasks from terminal |
| GitHub | Version control, backup, collaboration |
| Obsidian | Personal knowledge management, linked notes |
| Cowork (this app) | GUI interface to Claude for file tasks |

## GitHub Workflow

```bash
# Start a new feature or agent
git checkout -b agents/my-new-agent

# After changes
git add .
git commit -m "feat: add [agent name] agent"
git push origin agents/my-new-agent

# Merge when ready
gh pr create --fill
```

## Running Claude Code

```bash
# From this directory
cd "C:\Users\stanl\OneDrive\Documenti\Claude\Projects\AI"
claude

# Ask Claude Code to do things like:
# - "Create a new agent that summarizes my Obsidian daily notes"
# - "Push my latest changes to GitHub"
# - "List all agents in the agents/ folder"
```

## Obsidian Integration (planned)

- Vault path: TBD — update this once vault location is confirmed
- Claude Code can read/write `.md` files in the vault directly
- Use frontmatter YAML for metadata (tags, dates, links)

## Agent Ideas

- [ ] Daily note summarizer
- [ ] Meeting notes → Obsidian formatter
- [ ] GitHub PR reviewer
- [ ] Research assistant (web search → Obsidian note)
- [ ] Task extractor from notes
