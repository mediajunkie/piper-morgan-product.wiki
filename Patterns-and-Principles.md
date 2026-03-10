# Patterns & Principles

The project maintains a catalog of 62 architectural and process patterns — lessons learned through hundreds of development sessions. These aren't theoretical frameworks; they emerged from actual problems encountered while building with AI agents.

Here are the most important ones.

---

## Development Principles

### The Inchworm Protocol (ADR-035)
**Complete each piece 100% before moving forward.**

No parallel half-finished work. No "I'll come back to that later." Each epic, each feature, each fix is done — with tests, with evidence, with documentation — before the next begins.

This exists because AI agents are prone to starting many things and finishing none. The Inchworm Protocol makes that impossible by design.

### The Cathedral Principle
**Complex systems that work evolve from simple systems that work.**

Derived from Gall's Law. We build the simplest working version first, verify it works, then add complexity incrementally. This applies at every level — from individual functions to entire features to the methodology itself.

### Verification First (Pattern-006)
**Check if something exists before creating it.**

Before writing a new service, function, or pattern: search the codebase. Most code you find is 75% complete then abandoned. Your job is to complete existing work, not create competing implementations.

### The Time Lord Doctrine
**Remove deadline pressure from AI agents.**

Telling an AI "we need this done by Friday" creates urgency-driven shortcuts. Instead, use language that inspires craft: "take the time to do this well" produces better results than "hurry." The human manages timing; the agents manage quality.

---

## Anti-Patterns (What Goes Wrong)

### The 75% Pattern (Patterns 045-047)
**The most common failure mode.** Features get implemented to ~75% completion — enough to feel done, not enough to actually work for users. Tests pass but the feature doesn't handle edge cases, error states, or real-world usage.

**Detection**: "It works" without evidence. Tests that mock everything. Features that demo well but fail in practice.

**Prevention**: Evidence-based completion. CXO testing. The question "can a real user actually do this?"

### Green Tests, Red User (Pattern-045)
**6,000 tests passing. Zero users succeeding.**

Automated tests verify code correctness. They don't verify user experience. A test can confirm that `create_standup()` returns the right data structure while the actual standup flow is completely broken for a human using the UI.

**Prevention**: CXO testing — someone actually uses the feature as a user would.

### The Assembly Assumption (Pattern-062)
**Individually correct components that don't compose correctly.**

Each service works in isolation. Each test passes. But when you connect them — the auth middleware strips a header that the downstream service needs, or the frontend sends a request format the backend doesn't expect — nothing works.

**Discovery**: This pattern was identified during M0 CXO testing when a fresh-account test revealed failures invisible to 6,000+ green unit tests.

**Prevention**: Integration testing. End-to-end testing. The Stranger Test (test as a user who has never seen the system before).

### The Rocket to Mars (early discovery)
**AI agents that agree with everything, even when it's impossible.**

Early in the project, agents would enthusiastically commit to plans that were fundamentally flawed. Asked "can you build X in Y time?", the answer was always "absolutely!" — even when X was impossible or Y was absurd.

**Prevention**: Anti-sycophancy requirements. STOP conditions. Explicit permission (and obligation) to push back.

---

## Process Patterns

### Cascade Investigation (Pattern-060)
When fixing a bug, don't just fix the instance — investigate the pattern. If one handler has a bug, check all handlers. If one template is missing a credential, check all templates.

The cascade that found 26 raw exception leaks (#876) started with finding one.

### The Spec Pipeline
For significant features, the spec goes through multi-reviewer approval before implementation begins:
1. Draft by one agent (usually PPM or Architect)
2. Review by CXO (user perspective)
3. Review by PPM (product perspective)
4. Review by Architect (technical perspective)
5. Revision and approval
6. Implementation by Lead Developer

The #858 spec pipeline completed all reviews in a single day — an example of the methodology working at full speed.

### Granular Commits
Prefer many small, coherent commits over one large commit. Each commit should have a clear message focused on a single logical change. This makes rollback possible, history readable, and review manageable.

### Session Log Discipline
Every agent session produces a log. Every log has timestamped entries. Every day's logs are synthesized into an omnibus. This isn't bureaucracy — it's institutional memory that enables pattern discovery, narrative correction, and retrospective analysis.

---

## The Full Pattern Catalog

The complete catalog of 62 patterns is maintained in the repository at [`docs/internal/architecture/current/patterns/`](https://github.com/mediajunkie/piper-morgan-product/tree/main/docs/internal/architecture/current/patterns).

Patterns are organized into 8 families:
- Foundation (verification, completion, evidence)
- Architecture (domain model, plugin design)
- Testing (cascade, stranger test, CXO testing)
- Process (session logs, omnibus, coordination)
- Communication (narrative, tone, formality)
- Anti-patterns (75%, assembly assumption, rocket to mars)
- Meta-patterns (patterns about patterns)
- MUX (object model grammar patterns)

---

*Next: [The Weekly Ship](The-Weekly-Ship) — our weekly publication*
