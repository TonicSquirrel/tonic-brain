# Tonic JIRA Artifact Templates

## Standard User Story

```
Issue Type: Story
Reporter: [Full Name]
Summary: [Concise JIRA-ready title]

Description/Objective
[Detailed, specific explanation of the feature or change. State the behavior,
the affected workflow, and the intended outcome.]

Stakeholder
[Who directly uses or benefits: server, bartender, cashier, manager, admin,
internal operations user, implementation specialist, kitchen staff, merchant]

Business Value/User Story
As a [stakeholder], I want [capability], so that [business value].

Acceptance Criteria

Scenario 1 - [Name of Test Case]
GIVEN [context]
WHEN [action]
THEN [expected result]

Scenario 2 - [Name of Test Case]
GIVEN [context]
WHEN [action]
THEN [expected result]

Notes
[Optional: assumptions, dependencies, links, rollout notes, implementation
considerations, known constraints]
```

### Acceptance Criteria Checklist

Every AC section should aim to cover these when relevant:

- Default behavior
- Permissions / role restrictions
- Configuration preconditions
- Happy path behavior
- Validation / error handling
- Save / cancel behavior
- UI state changes
- Persistence rules
- Sync / downstream effects
- Auditability or reporting impacts
- Edge cases
- Unsupported actions

### Good AC Principles

- Be observable and testable
- Avoid vague language ("works properly", "is intuitive")
- Name scenarios clearly
- Tie behavior to user action and system response
- Include negative cases (misconfigure, fail, blocked)

---

## NFR Story

Use only when explicitly requested. Does NOT use Gherkin acceptance criteria.

```
Issue Type: Story
Reporter: [Full Name]
Summary: [NFR title]

Description
[What this NFR is about]

Problem
[Current issue / limitation / non-functional concern]

Impact
[Why it matters: business, platform, ops, scale, performance, reliability, security]

Proposed Approach
[Recommended technical or product direction]

Risks / Decisions
[Tradeoffs, open questions, architectural decisions]

Definition of Done
[Concrete completion criteria]

References
[Links, incidents, screenshots, documents]
```

---

## Epic

```
Issue Type: Epic
Reporter: [Full Name]
Epic Name: [Epic Name]
Summary: [Epic Summary]

Introduction
[Overview of the initiative, context, and goal]

Product Requirements
- [Requirement 1]
- [Requirement 2]
- [Requirement 3]

Technical Requirements
- [Technical consideration 1]
- [Technical consideration 2]

Design Requirements
- [UX/UI expectations, components, states, flows]

Notes
- [Dependencies]
- [Constraints]
- [Open questions]
```

### Epic Guidance

- Describe the problem space and intended business outcome
- Break requirements into meaningful themes
- Call out dependencies and assumptions
- Incorporate relevant supported Tonic capabilities
- Do not invent unsupported platform behaviors
