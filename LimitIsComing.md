# /LimitIsComing

**Context limit approaching?** Run this skill to wrap up the session cleanly so the next one picks up without losing anything.

Works with any project. No setup required — just drop this file in `.claude/commands/`.

---

## Steps — do all of them, in order

### 1. Extract what happened this session
Scan the conversation history and note:
- Files created or modified (path + what changed)
- Decisions made (what and why — alternatives considered)
- Bugs fixed
- Things left unfinished or untested

### 2. Update your project knowledge base / wiki (if you have one)
If the project has a wiki, changelog, or `CHANGELOG.md`, add a new entry at the top:
```
## [TODAY_DATE] feat/fix/refactor | Short title

What changed and why.

Changes:
- file: what changed
- file: what changed

Pending: anything left unfinished
```
If there's no wiki, skip this step.

### 3. Update relevant docs / concept pages
If any architecture, entity, or concept docs were affected this session, update them now. If a new concept was introduced, create a page for it and add it to the index.

### 4. Update Claude memory files
Check `~/.claude/projects/[project]/memory/MEMORY.md`. If this session surfaced anything worth remembering across conversations — user preferences, project decisions, feedback patterns — update or create the relevant memory files.

### 5. Check git status
Run `git status`. If there are uncommitted changes:
- List which files are staged / unstaged
- Tell the user explicitly: "These files are uncommitted: ..."
- Suggest a commit and draft a commit message

### 6. Write the session handoff file
Write (or overwrite) a file called `LAST_SESSION.md` in the project root. The next session will read this to restore full context instantly.

```markdown
## Session Summary — [DATE]

### What Was Done
- ...

### Decisions Made
- ...

### Unresolved / Uncertain
- ... (errors not fully fixed, things not tested, decisions that felt shaky)

### Left For Next Session
- ...

### Key Files Changed
- path/to/file — what changed

---

### PASTE THIS INTO YOUR NEXT CONVERSATION:
"[2–3 sentence context summary — what the project is, what was just worked on, what files matter].
Continue from: [specific next task or open question]."
```

Fill the "PASTE THIS" section carefully — it should let the user open a fresh conversation, paste one message, and be back in full context within seconds.

### 7. Report to the user
Say: "Table's cleared. Ready for next session." Then list:
- Uncommitted files (if any)
- Unresolved issues (if any)
- Recommended first message for the next session
