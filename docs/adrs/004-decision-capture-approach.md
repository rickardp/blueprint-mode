---
status: Active
date: 2026-01-31
---

# ADR-004: Decision Capture over Spec-Driven Development

## Decision

Use **Decision Capture (ADR-based)**: code exists, capture decisions, then validate consistency.

**Applies to:** Repository-wide Blueprint documentation and workflows for capturing and validating architectural intent.

**Constraints:** Capture human architectural choices and their rationale. Keep humans in control of architecture; code records implementation state rather than detailed specifications generating the code. Capture never interrupts the agent: a decision stated in chat is noted once at the end of the reply and recorded only when the user asks; a choice the agent introduces is recorded as a Proposed ADR for human review. A request that contradicts an Active decision is raised as a conflict before the conflicting part is built, unless the request already makes the resolution clear; naming the ADR alone does not. A lasting exception the user decided goes in the ADR; an experiment or pilot leaves the ADR unchanged and is marked with a comment at the deviating code. Blueprint supplies information at the right time and does not change how agents work with a repo: it neither adds nor removes points where the agent stops or asks, and the repo's own instructions decide that. Its own steps work without a human answer, since skills may run implicitly or with no human in the loop; unanswered items remain as files or PR notes for review.

**Exceptions:** No exceptions recorded.

## Context

AI-assisted development has changed how code is written. Tools like Claude, Cursor, and Copilot can generate large amounts of code quickly, but this creates a problem: when code IS the spec, AI rewrites your source of truth at will.

We needed to choose between traditional spec-driven development (detailed specifications that generate code) and a lighter-weight approach focused on capturing decisions.

We chose **Decision Capture (ADR-based)** because rationale is stable while code is volatile.

In an era of AI-assisted development:
- Code is rewritten constantly by AI agents
- Detailed specs require constant maintenance to stay current
- But WHY decisions were made rarely changes
- "We use PostgreSQL because the team knows it" survives any refactor

Blueprint Mode inverts SDD: **Code exists -> Capture decisions -> Validate consistency**

Capture must be a conscious act. From 2.1.1 the recording skills were described as triggering whenever a user stated a choice, so a passing remark could become an Active ADR unasked (seen once in testing with Codex on 2.2.0); one user disabled the plugin after an agent told them it writes rules and decisions automatically. Asking before every capture would instead interrupt normal work. A one-line note at the end of the reply acknowledges the decision without blocking, and conversation capture lets the user save noted items later.

## Options Considered

### Option 1: Spec-Driven Development (SDD)
- Pro: Detailed specifications ensure completeness
- Pro: Code can be generated from specs
- Pro: Clear contract between design and implementation
- Con: High friction to update specs
- Con: Specs become stale as code evolves (spec drift)
- Con: Premature detail focus
- Con: Specs say WHAT but not WHY

### Option 2: Decision Capture (ADR-based)
- Pro: Captures WHY, which rarely changes
- Pro: Low friction to document decisions
- Pro: Works across multiple AI tools
- Pro: Validates consistency, not spec compliance
- Con: Less detailed than full specifications
- Con: Requires discipline to capture decisions

## Consequences

**Positive:**
- Low friction documentation (just the WHY)
- Works across Claude, Cursor, Copilot
- No spec drift - decisions don't detail implementation
- Humans stay in control of architecture

**Negative:**
- Less prescriptive than full specs
- Teams expecting detailed specs may find it insufficient
- Requires cultural shift from "spec everything" mindset

## Related

- Feature spec: [docs/specs/features/decision-capture.md](../specs/features/decision-capture.md)
- Feature spec: [docs/specs/features/ai-agent-readability.md](../specs/features/ai-agent-readability.md)
