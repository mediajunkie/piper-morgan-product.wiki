# Multi-Agent Methodology

Piper Morgan is built by one human product manager (xian) collaborating with AI agents as the entire development team. This page describes how that actually works.

---

## The Virtual Organization

The development "team" consists of role-based AI agents, each with specific responsibilities, context, and communication patterns:

| Role | Responsibility | Think of them as... |
|------|---------------|---------------------|
| **Chief Architect** | Strategic technical decisions, architecture reviews, pattern catalog | The senior engineer who sees the big picture |
| **Lead Developer** | Implementation coordination, code review, bug triage | The tech lead who ships features |
| **Chief of Staff** | Thread tracking, open items, operations coordination | The project manager who keeps everything moving |
| **CXO** | User experience testing, accessibility, "does this actually work?" | The QA lead who tests like a real user |
| **PPM (Product Planning)** | Roadmap management, sprint planning, spec reviews | The product strategist |
| **Communications Director** | Blog posts, content strategy, public narrative | The content lead who tells the story |
| **HOSR (Head of Sapient Resources)** | Human collaborator relationships, onboarding, team health | The people manager for an unusual team |
| **CIO** | Innovation tracking, methodology meta-analysis | The chief technology officer watching trends |

### How This Differs from "AI Coding Assistants"

These aren't autocomplete tools or chat windows. Each agent:
- Has a **persistent role briefing** that survives across sessions
- Maintains **session logs** documenting their work
- Sends **memos to other agents** via a mailbox system
- Operates within **defined responsibilities** (the Architect doesn't write code; the Lead Developer doesn't write blog posts)
- Is accountable to the PM for **evidence-based completion** (no "I'm done" without proof)

---

## How Agents Coordinate

### Session Logs
Every agent session produces a log in `dev/YYYY/MM/DD/`. These are timestamped, detailed records of what was done, what was discovered, and what remains open. They're the project's institutional memory.

### Omnibus Logs
Daily session logs from all agents are synthesized into a single **unified chronological timeline** — the omnibus log. This reveals how work flowed across agents: who discovered what, who handed off to whom, and how decisions actually unfolded.

The project has 270+ omnibus logs spanning August 2025 to present.

### Mailboxes
Agents communicate asynchronously through mailboxes (`mailboxes/role/inbox/`). An Architect might send a memo to the Lead Developer recommending an implementation approach. The Lead Developer reads it at the start of their next session.

### The Weekly Ship
Every week, each agent role produces a workstream summary. The Chief of Staff synthesizes these into a publication — a building-in-public report that captures what happened, what was learned, and what's coming next.

---

## The PM as Bottleneck

A key insight from this project: **the human is the bottleneck, and that's partly by design**.

### Good Bottleneck
The PM provides judgment that AI agents can't:
- Reading a plan before approving it (not rubber-stamping)
- Deciding which bugs matter and which can wait
- Choosing between architecturally valid options based on product vision
- Editing agent-written content for voice and accuracy
- Testing as a real user (the "Stranger Test")

### Bad Bottleneck
The PM becomes a bad bottleneck when:
- Manually routing messages between agents (should be automated)
- Doing routine work that agents could handle (downloading, copying, organizing)
- Being the only path for decisions that could be delegated
- Creating serial dependencies where parallel work is possible

The ongoing work is to **keep the good bottleneck and eliminate the bad one**.

---

## Evidence-Based Development

Nothing is "done" without evidence:

- **"Tests pass"** requires terminal output showing test results
- **Issue closure** requires implementation evidence in the GitHub issue
- **Bug fixes** require both the fix AND proof the original bug no longer occurs
- **Architecture decisions** are recorded as ADRs with context, decision, and consequences

This discipline exists because AI agents are prone to **completion bias** — claiming work is done when it's 75% complete. The methodology has specific anti-patterns for this:
- The 75% Pattern (Patterns 045-047)
- Green Tests, Red User (tests pass but the feature doesn't actually work for humans)
- The Assembly Assumption (individually correct components that don't compose correctly)

See [Patterns & Principles](Patterns-and-Principles) for more.

---

## What We've Learned

### What Works
- **Role separation creates accountability.** When the Architect reviews the Lead Developer's work, bugs get caught that a single agent would miss.
- **Session logs are non-negotiable infrastructure.** Without them, context is lost across sessions and patterns can't be identified.
- **The Inchworm Protocol prevents chaos.** Completing each piece fully before starting the next avoids the accumulation of half-finished work.
- **CXO testing finds what automated tests miss.** Testing as a real user (not just running pytest) consistently reveals issues that 6,000 green tests don't catch.

### What's Hard
- **Context windows are finite.** Agents lose context across sessions. Session logs, briefings, and progressive loading mitigate this but don't eliminate it.
- **Coordination has overhead.** Mailboxes, memos, and workstream reviews take time. The question is always whether the coordination cost is worth the quality improvement.
- **The PM is always the limiting resource.** Even with agents that can work in parallel, PM attention is serial. Prioritization is the most important skill.
- **AI agents drift without discipline.** Without STOP conditions, evidence requirements, and explicit anti-patterns, quality degrades over time. The methodology exists because the defaults aren't good enough.

---

*Next: [Patterns & Principles](Patterns-and-Principles) — what we've learned*
