# Tonic Brain — Team Onboarding

This repo is the shared brain for the Tonic project. It uses the **CLAUDE_OS** pattern: a set of markdown files that give Claude persistent context across Chat, Cowork, and Claude Code.

---

## Quick Start (5 minutes)

### 1. Clone the repo
```
git clone [repo-url]
cd tonic-brain
```

### 2. Create your character file
Copy the template and make it yours:
```
cp CHARACTER.md CHARACTER-yourname.md
```
Edit `CHARACTER-yourname.md` to define how you want Claude to work with you — your preferred style, when it should push back, how direct to be. This is personal. Make it honest.

### 3. Connect your surfaces

**Claude Code:** Open the `tonic-brain` folder as your working directory. Claude Code reads `CLAUDE.md` automatically — you'll have full context from your first session.

**Chat (claude.ai):** Create a Project called "Tonic." Upload `CLAUDE.md`, `COWORK.md`, and your personal `CHARACTER-yourname.md` as Project files. Every new conversation in that Project starts informed.

**Cowork:** Open Cowork and select the `tonic-brain` folder when prompted. Cowork reads and writes to the same files.

### 4. Read the close session protocol
Open `CLOSE_SESSION.md`. This is the ritual that keeps the system working. Run it after every meaningful session. It takes five minutes.

---

## What's in This Repo

| File | Purpose | Shared or Personal |
|------|---------|-------------------|
| `CLAUDE.md` | Master brain — current state, priorities, decisions, open questions | Shared |
| `COWORK.md` | Cowork operating instructions and standard procedures | Shared |
| `CLOSE_SESSION.md` | End-of-session protocol for preserving continuity | Shared |
| `CHARACTER.md` | Cody's personal working dynamic with Claude | Personal (template) |
| `CHARACTER-[name].md` | Your personal working dynamic with Claude | Personal |
| `README.md` | This file | Shared |

---

## How the System Works

```
You think in Chat  →  decisions get captured  →  Cowork updates the files
                                                        ↓
Claude Code picks up context automatically  ←  brain stays current
                                                        ↓
                                              next Chat session starts informed
```

The filesystem is the shared memory. What one surface produces, the others consume.

---

## Rules of the Road

1. **Run the close session protocol.** Every time. It's the tax that makes the system compound.
2. **Don't silently rewrite shared files.** If you're changing priorities or decisions in `CLAUDE.md`, flag it. The team should know.
3. **Keep your character file honest.** It's for you, not for show.
4. **Commit and push after brain updates.** Other people's next session depends on your last one.
5. **If something's stale, fix it or flag it.** A wrong brain file is worse than no brain file.

---

## Questions?

Ask Cody (cody.jones@versitech.com) or just ask Claude in any surface — it has the context.
