# Close Session Protocol

_Run this at the end of every significant session. It takes five minutes. It's the difference between a system that compounds and one that resets._

---

## When to Run This

After any session where:
- A decision was made or reversed
- Priorities shifted
- New information changed the picture
- Meaningful work was produced

Skip it for quick lookups or minor edits that don't change the project state.

---

## The Steps

### 1. Capture Decisions
Review what happened this session:
- **Decided:** What was committed to? Add to the Decisions table in `CLAUDE.md` with date, reasoning, and who.
- **Rejected:** What was considered and explicitly rejected? Note it so it doesn't come back without new information.
- **Deferred:** What was pushed to later? Add to Open Questions or a future priority.

### 2. Update the Brain
Open `CLAUDE.md` and update:
- [ ] Current State — does the phase or status need to change?
- [ ] What's Active — add or remove items
- [ ] What's On Hold — move anything that was paused
- [ ] Priorities — reorder if they shifted
- [ ] Open Questions — add new ones, check off answered ones
- [ ] Team table — if anyone new was mentioned or roles clarified

### 3. Update via Cowork
If you're in Chat or Claude Code, hand the updates to Cowork:
> "Update CLAUDE.md with the following changes from this session: [list what changed]"

Cowork will update the files and confirm what it wrote.

### 4. Verify Consistency
Quick check:
- [ ] Do the priorities in `CLAUDE.md` still make sense together?
- [ ] Are there any contradictions between decisions?
- [ ] Is the "Last updated" date current?

### 5. Sync for Team
If working in a shared repo:
```
git add -A
git commit -m "brain update: [brief description of what changed]"
git push
```

If working solo, skip this step — your local files are the source of truth.

---

## For Chat Projects

If context files changed significantly, re-upload the updated versions to your Claude.ai Project so future Chat conversations start with current context.

---

_The protocol is the continuity. Skip it and the system degrades. Run it and the system compounds._
