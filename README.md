# LimitIsComing

A Claude Code slash command that wraps up your session cleanly before the context limit hits — so the next session picks up without losing anything.

## What it does

When you run `/LimitIsComing`, Claude will:

1. **Scan the conversation** — extract all changed files, decisions made, bugs fixed, and unfinished work
2. **Update your wiki / changelog** — adds a dated entry with a full summary of changes
3. **Update relevant docs** — refreshes any architecture, entity, or concept pages affected this session
4. **Update Claude memory** — persists preferences, decisions, and feedback patterns across conversations
5. **Check git status** — lists uncommitted files and drafts a commit message
6. **Write `LAST_SESSION.md`** — a handoff file with a ready-to-paste message for your next conversation

## Installation

Drop `LimitIsComing.md` into your project's `.claude/commands/` folder:

```
your-project/
└── .claude/
    └── commands/
        └── LimitIsComing.md
```

Then type `/LimitIsComing` in any Claude Code session.

> **Global install:** Put it in `~/.claude/commands/` to use it across all projects.

## Usage

Run it when you're close to the context limit:

```
/LimitIsComing
```

Claude will wrap everything up and end with a ready-to-paste message like:

> "Working on X project. Last session we built Y and fixed Z. Continue from: [next task]."

Paste that into your next conversation and you're back in context instantly.

## Why

Long sessions accumulate decisions, file changes, and context that disappears the moment you clear. This command turns that context into durable artifacts — so you never start a session from scratch.

---

Made with [Claude Code](https://claude.ai/code)
