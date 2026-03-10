# Project Overview

## The Problem

Product managers live in fragmented tools. Your calendar is in one place, your issues in another, your standups in a third, your notes in a fourth. AI assistants can answer questions, but they don't know *you* — your projects, your priorities, your communication style, your current context.

We want software that learns you, not the other way around.

## What Piper Morgan Is

Piper Morgan is an intelligent PM assistant — a web application you run locally that connects to your existing tools (Slack, GitHub, Google Calendar, Notion) and becomes a conversational colleague who understands your work.

Piper is designed around three principles:

1. **Attunement** — Piper learns your style, preferences, and patterns over time. Not through configuration forms, but through working together.
2. **Context** — Piper knows what you're working on, what happened yesterday, what's coming next week. Context flows naturally from conversation, not from manual input.
3. **Conversation** — Workflows emerge from dialogue. "Sounds like you might want to set up a meeting" is better than "COMMAND: CREATE_MEETING".

## How It's Being Built

This is also an experiment in human-AI collaboration.

One human product manager (xian) is building Piper Morgan with AI agents as the entire development team. Not as autocomplete or suggestion engines, but as role-based team members: a Chief Architect who reviews designs, a Lead Developer who coordinates implementation, a Chief of Staff who tracks threads, a Communications Director who writes about the work.

This isn't theoretical. The project has:
- **6,100+ automated tests** passing
- **62 architectural patterns** documented
- **61 architecture decision records** (ADRs)
- **270+ daily omnibus logs** capturing the full development narrative
- A methodology refined over hundreds of sessions since August 2025

The methodology itself — how to coordinate multiple AI agents, how to maintain quality without a human engineering team, how to prevent the patterns that cause AI-assisted code to degrade — is as much a deliverable as the product.

## Design Philosophy

### "The Colleague Test"
Every feature is evaluated by asking: *Does it respond the way a good colleague would?* A good colleague doesn't interrogate you for parameters. They don't forget what you said five minutes ago. They offer help when they notice you need it.

### The Cathedral Principle
Inspired by Gall's Law: complex systems that work evolve from simple systems that work. We build incrementally, verifying each piece before adding the next. The Inchworm Protocol formalizes this — complete each step 100% before moving forward.

### Privacy First
Piper runs locally. Your data stays on your machine. The only external calls are to AI APIs (for language understanding) and your connected integrations (Slack, Calendar, etc.). There's no cloud service, no telemetry, no data collection.

---

## Technical Foundation

- **Python 3.11+** with AsyncIO
- **FastAPI** web framework
- **PostgreSQL** for persistent storage
- **Redis** for caching
- **ChromaDB** for vector embeddings (knowledge/RAG)
- **Domain-Driven Design** architecture
- **Plugin architecture** for integrations

For more, see [Architecture Overview](Architecture-Overview).

---

*Next: [Architecture Overview](Architecture-Overview) — how the system is built*
