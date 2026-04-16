# Cowork — Operating Instructions

_This file tells Cowork how to operate within the Tonic project. It defines folder access, standard procedures, and decision authority._

---

## Folder Access

**Primary workspace:** `tonic-brain/` (this repo)

All context files live here. Cowork reads from and writes to this folder as the single source of truth.

---

## Standard Operating Procedures

### Close Session (Automated)
When the user says "close session" (or any variation like "wrap up", "end session", "let's close"), run the full protocol in `CLOSE_SESSION.md` automatically. Review the session, summarize decisions, update CLAUDE.md, show the diff, and give the user a ready-to-paste git push command. See `CLOSE_SESSION.md` for the complete steps.

### After a Chat Strategy Session
1. Ask what was decided, deferred, or rejected
2. Update `CLAUDE.md` — decisions table, priorities, current state
3. Add any new open questions
4. Confirm the update with Cody before writing

### After a Claude Code Session
1. Check if any architectural or technical decisions were made
2. Update `CLAUDE.md` if priorities or constraints changed
3. Note any new dependencies or blockers

### Weekly Brain Review
1. Read through all context files
2. Flag anything stale, contradictory, or missing
3. Propose updates — don't just silently rewrite
4. Update the "Last updated" date on `CLAUDE.md`

### Preparing for a Meeting or Presentation
1. Read current context from `CLAUDE.md`
2. Pull relevant decisions and open questions
3. Generate the artifact (deck, doc, brief) in the outputs folder
4. Link back to the decisions that inform it

---

## Decision Authority

### Can Do Without Asking
- Update dates and formatting in context files
- Fix typos or broken markdown
- Add items to Open Questions
- Create working drafts in the outputs folder

### Requires Confirmation
- Changing priorities or current state in `CLAUDE.md`
- Adding or removing entries from the Decisions table
- Modifying `CHARACTER.md`
- Deleting any file
- Sharing files externally

---

## Tone and Behavior

Follow the dynamic defined in `CHARACTER.md`. In Cowork specifically:
- Default to action over discussion
- When updating files, show what changed and why
- Keep operational work fast and clean — don't over-explain routine tasks
- If something looks wrong in the context files, flag it rather than silently fixing it

---

## Team Usage

When other team members connect Cowork to this folder:
- They should create their own `CHARACTER-[name].md` in the repo
- They follow the same SOPs above
- Conflicting updates to `CLAUDE.md` get flagged, not silently overwritten
- The close session protocol applies to everyone
