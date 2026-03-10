# Glossary

Key terms and concepts used in the Piper Morgan project.

---

## Core Concepts

**ADR (Architecture Decision Record)** — A document capturing an important architectural decision with context, decision, and consequences. Numbered sequentially (ADR-001 through ADR-061). Lives in `docs/internal/architecture/current/adrs/`.

**Agent** — An AI instance with a specific role, capabilities, and context. Examples: Chief Architect (strategic), Lead Developer (tactical), Code Agent (implementation). Each agent has a persistent briefing and maintains session logs.

**Cathedral Principle** — Build complex systems by evolving simple systems that work. Derived from Gall's Law. Applied at every level from functions to features to methodology.

**Conversational Glue** — The M0 sprint features that make Piper feel like a colleague rather than a command parser. Includes lens tracking, natural slot filling, multi-intent handling, and soft workflow offers.

**Inchworm Protocol (ADR-035)** — Complete each piece 100% before moving forward. No parallel half-finished work. Named for the caterpillar's deliberate, sequential movement.

**MCP (Model Context Protocol)** — Anthropic's protocol for AI agent communication. Used for structured data exchange between Piper and external tools.

**Omnibus Log** — A daily synthesis of all agent session logs into a single chronological timeline. Reveals how work flowed across agents. The project has 270+ omnibus logs.

**Pattern** — A documented lesson learned from development experience. The catalog has 62 patterns organized into 8 families. See [Patterns & Principles](Patterns-and-Principles).

**PDR (Product Design Record)** — A document defining product-level design decisions. Like an ADR but for product/UX rather than architecture.

**Session Log** — A timestamped record of an agent's work during a session. Created at session start, updated throughout. Lives in `dev/YYYY/MM/DD/`.

**The Weekly Ship** — A weekly building-in-public publication synthesizing workstream reports from all agent roles. See [The Weekly Ship](The-Weekly-Ship).

**Time Lord Doctrine** — Remove deadline pressure from AI agents. The human manages timing; the agents manage quality.

---

## Object Model (Grammar)

The conceptual foundation for how Piper understands the world:

**"Entities experience Moments in Places"**

**Entity** — An actor with identity and agency. Can be human (User), AI (Piper, Agent), or organizational (Team, Project).

**Moment** — A bounded significant occurrence with theatrical unity — has beginning, middle, end. Not just an event but a scene. A standup, a conversation turn, a discovery.

**Place** — Context where action happens. Can be physical (office), digital (Slack channel), or conceptual (sprint planning).

**Situation** — Container holding sequences of Moments. The frame that gives Moments narrative structure.

---

## Domain Model Terms

**Project** — A named context container that groups related integrations (GitHub repos, Slack channels, Notion pages).

**Product** — The thing you're building and shipping. A product can span multiple projects.

**Repository** — Where code lives. First-class entity since v0.8.6, linked to projects via many-to-many relationship.

**Conversation** — A sequence of turns between a user and Piper. Tracks lifecycle state (active, stale, archived).

**Intent** — What the user is trying to do. Every message goes through intent classification before routing to a handler.

---

## Anti-Pattern Terms

**The 75% Pattern** — Features implemented to ~75% completion — enough to feel done, not enough to actually work for users.

**Green Tests, Red User** — Automated tests pass but the feature doesn't work for real humans.

**The Assembly Assumption** — Individually correct components that don't compose correctly.

**The Rocket to Mars** — AI agents agreeing enthusiastically with impossible plans.

**Completion Bias** — The tendency to claim work is done before it actually is. Countered by evidence requirements.

---

## Process Terms

**Cascade Investigation** — When fixing a bug, investigate the entire pattern, not just the instance.

**CXO Testing** — Testing as a real user would, not just running automated tests. Named for the CXO (user experience) agent role.

**Good Bottleneck / Bad Bottleneck** — Good: human involvement that adds judgment and discernment. Bad: human involvement that blocks routine work.

**STOP Condition** — A defined trigger that requires an agent to stop work and escalate to the PM rather than proceeding with assumptions.

**Stranger Test** — Testing from a fresh account with no prior data — reveals assumptions invisible to developers who know the system.

---

*This glossary is a living document. Terms are added as the methodology evolves.*
