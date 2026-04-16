# Tonic — Project Brain

_Last updated: 2026-04-15_

---

## What Is Tonic

Tonic is a modern, restaurant-focused POS platform built to unify front-of-house speed, back-of-house control, and payments into a single, tightly integrated system. Instead of stitching together multiple tools, Tonic gives operators one platform to manage orders, tables, menus, kitchen workflows, reporting, and payments — all designed specifically for how restaurants actually operate.

**Core value prop:** Reduce friction — make it easier for staff to serve guests, for kitchens to execute efficiently, and for operators to run smarter, more scalable businesses.

**Target users:** Restaurant operators, from single-location independents to multi-location groups.

**Competitive landscape:** Toast, Square, and other incumbent POS platforms. Deals aren't lost on philosophy — they're lost on "you don't have X" or "this flow is slower than Toast."

---

## Current State

**Phase:** Growth / Scale (Post-PMF, Pre-Enterprise Saturation)

Tonic is past MVP and product-market fit discovery. The product has deep FOH capabilities (tables, coursing, modifiers), expanding BOH V3 configuration, integrated payments, KVS, reporting, and online ordering. A formal feature analysis doc exists — a maturity signal.

The defining question of this phase is no longer "what should we build?" — it's **"how should this behave in every scenario?"**

### What's Active
- Workflow hardening across FOH + BOH
- BOH V3 configuration maturity for multi-location operators
- Competitive gap closure against Toast/Square table stakes
- Order lifecycle edge cases (voids, transfers, splits, refunds, offline)
- Permissioning model (who can do what, when)

### What's On Hold
- (Nothing flagged yet — add items here as things get deferred)

---

## Strategic Priorities

_One-line strategy: Make everything you already have work perfectly, predictably, and at scale._

### 1. Workflow Hardening (FOH + BOH Consistency)
The biggest risk isn't missing features — it's inconsistent behavior across flows.

**Focus areas:**
- Order lifecycle: open → modify → send → course → pay → close
- Edge cases: voids, transfers, splits, refunds, offline mode
- Permissioning: who can do what, when
- State management between FOH, KVS, and payments

**Success signal:** QA finds fewer "weird state" bugs. Support tickets shift from "system confusion" to "training questions."

### 2. Configuration Maturity (BOH V3 as a System of Control)
Operators don't scale on features — they scale on control and predictability. BOH V3 needs to feel like: "I can trust this to run 10+ stores without surprises."

**Focus areas:**
- Menu + modifier logic consistency
- Tax, pricing, and discount configuration
- Role-based controls
- Multi-location inheritance / overrides
- Day-to-day admin workflows (not just initial setup)

### 3. Competitive Gap Closure (Table Stakes + Differentiators)
Fill obvious gaps from the feature analysis (anything marked "No" that is table stakes). Tighten integrations (payments, online ordering, KVS sync). Win on speed + usability in FOH — that's the deal-closer.

**Meta-priority across all three:** Consistency > net-new features.

---

## Key Decisions Made

| Date | Decision | Reasoning | Who |
|------|----------|-----------|-----|
| 2026-04-15 | Adopted CLAUDE_OS pattern | Need persistent context across Claude surfaces; filesystem as shared memory | Cody |
| 2026-04-15 | Using Git repo for shared brain | Platform-agnostic, versioned, Claude Code reads CLAUDE.md automatically | Cody |
| 2026-04-15 | Prioritize consistency over net-new features | At scale phase, inconsistent behavior is the #1 risk — not missing features | Cody |

---

## Constraints

- Competing against well-funded incumbents (Toast, Square) with larger teams
- Multi-location operators demand configuration depth and reliability
- Restaurant staff need zero-friction UX — they won't tolerate slow flows during service
- Offline mode and edge case handling are non-negotiable for real-world restaurant environments

---

## Open Questions

- [ ] What specific gaps from the feature analysis are the highest-priority closures?
- [ ] What's the current multi-location operator pipeline, and what's blocking those deals?
- [ ] How is the permissioning model being designed — role-based, custom, or hybrid?
- [ ] What's the offline mode strategy for order state management?
- [ ] Who on the team should be onboarded to the brain repo first?
- [ ] What's the cadence for updating this brain file — weekly? After every major session?

---

## Team

| Name | Role | Notes |
|------|------|-------|
| Cody Jones | Product | cody.jones@versitech.com — set up the system, owns strategic direction |

---

## Skills & Tooling

### Story Writing — MANDATORY
**Always use the `tonic-story-writer` skill** for any Tonic story, epic, or JIRA artifact creation. This is the only authorized skill for Tonic product artifacts. It enforces the correct templates, checks the feature analysis, validates reporters, and outputs JIRA-ready format.

Location: `.claude/skills/tonic-story-writer/`

Other story-related skills (e.g., `user-story`, `user-story-splitting`, `epic-breakdown-advisor`) may be used as **reference frameworks only** — for thinking about splitting patterns, mapping techniques, or breakdown strategies. But the final artifact must always be produced through `tonic-story-writer` using Tonic templates and grounded in the feature analysis.

---

## Related Context Files

- `CHARACTER.md` — Cody's personal working dynamic with Claude
- `COWORK.md` — Cowork operating instructions and SOPs
- `CLOSE_SESSION.md` — End-of-session protocol for preserving continuity
- `README.md` — Team onboarding guide
