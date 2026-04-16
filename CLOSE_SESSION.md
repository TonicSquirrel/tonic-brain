# Close Session Protocol

_When the user says "close session" (or any variation like "wrap up", "end session", "let's close"), Claude runs this protocol automatically. No prompting needed beyond the trigger phrase._

---

## Trigger

Any of: "close session", "wrap up", "end session", "let's close", "session end", "close it out"

---

## What Claude Does Automatically

### Step 1 — Review the Session
Look back through the full conversation and identify:
- **Decisions made** — what was committed to, with reasoning
- **Decisions rejected** — what was considered and explicitly ruled out
- **Decisions deferred** — what was pushed to later
- **New information** — anything that changes the picture
- **Action items** — anything that needs to happen next

Present this summary to the user for confirmation before writing anything.

### Step 2 — Update CLAUDE.md
Once confirmed, update the brain file:
- Add new entries to the **Decisions table** (date, decision, reasoning, who)
- Update **Current State** if the phase or status changed
- Update **What's Active** and **What's On Hold**
- Reorder **Priorities** if they shifted
- Add new **Open Questions**, check off any that were answered
- Update **Constraints** if new ones surfaced
- Set **Last updated** to today's date

### Step 3 — Verify Consistency
Run a self-check:
- Do the priorities still make sense together?
- Are there contradictions between any decisions?
- Does the current state accurately reflect where things are?
- Are any context files now stale or in conflict?

Flag anything that looks off. Fix it or ask the user.

### Step 4 — Show the Diff
Show the user exactly what changed in CLAUDE.md — before and after — so they can see and approve the updates.

### Step 5 — Prompt the Push
Tell the user to push to the team repo:

```
cd ~/Documents/tonic-brain && git add -A && git commit -m "brain update: [summary]" && git push
```

Provide the actual commit message pre-written based on what changed, so they can just paste it.

---

## When to Skip

If the session was a quick lookup or minor edit that didn't change any project state, Claude should say so:

> "Nothing to close out — no decisions or state changes this session."

---

## Example

**User:** "close session"

**Claude:**
> Here's what happened this session:
>
> **Decided:** Prioritize offline mode for order state management over multi-location inheritance. Reasoning: operators are hitting real failures during service when connectivity drops.
>
> **Deferred:** Multi-location config inheritance — moved to Q3 backlog.
>
> **New open question:** What's the fallback UX when sync fails after reconnect?
>
> Want me to update CLAUDE.md with this?

**User:** "yes"

**Claude:** _(updates the file, shows the diff, gives the git command with a pre-written commit message)_

---

_The user says two words. Claude does the rest. That's the point._
