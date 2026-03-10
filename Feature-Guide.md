# Feature Guide

What Piper Morgan can do in the current alpha release (v0.8.6).

---

## Chat with Piper

The main interface. Type naturally and Piper responds as a conversational colleague.

### What Piper Understands

| Category | Examples |
|----------|----------|
| **Identity** | "What's your name?" · "What can you do?" · "Are you working?" |
| **Time** | "What day is it?" · "What did we do yesterday?" · "What's on my agenda?" |
| **Projects** | "What projects am I working on?" · "Status of [project]?" |
| **Actions** | "Create a GitHub issue about X" · "Give me a status report" |
| **Calendar** | "What's on my calendar this week?" · "Am I free Friday afternoon?" |
| **Follow-ups** | "What about next week?" · "And the one after that?" |

### Conversational Glue (v0.8.6)

The M0 sprint added five features that make Piper feel like a colleague, not a command line:

- **Narrative System** — Piper adapts tone based on your relationship stage. First meeting gets a warm introduction; returning users get concise, direct responses.
- **Conversational Lens Tracking** — Piper remembers what you're talking about. "What about next week?" resolves correctly based on context.
- **Natural Slot Filling** — When Piper needs information, she asks naturally instead of interrogating.
- **Multi-Intent Handling** — Compound queries like "check my calendar and create an issue" are handled coherently.
- **Soft Workflow Offers** — Piper suggests workflows conversationally ("Sounds like you might want to set up a meeting...") instead of requiring explicit commands.

---

## Interactive Standup

Create standup reports through conversation:

1. Say **"let's write a standup"** or type `/standup`
2. Piper asks what you accomplished, what's next, and any blockers
3. Review and refine iteratively
4. Piper learns your preferences over time (verbosity, format, focus areas)

---

## Portfolio & Project Management

### Portfolio Onboarding
Say "Hello!" as a new user and Piper guides you through setting up your projects conversationally. Describe what you're working on in your own words.

### Lists, Todos, Projects
All three support full CRUD with sharing:
- **View** via "Your Stuff" in the navigation
- **Create, Edit, Delete** through the UI
- **Share** with other users (viewer, editor, admin roles)

---

## Integrations

| Integration | Status | Authentication | What It Does |
|-------------|--------|----------------|--------------|
| **Slack** | Working | OAuth | Send/receive messages, channel management |
| **Google Calendar** | Working | OAuth | View events, check availability |
| **GitHub** | Working | Personal Access Token | Create issues, view repositories |
| **Notion** | Working | API Key | Access pages and databases |

Connect integrations through the setup wizard or Settings > Integrations.

### Repository Management (v0.8.6)
Link GitHub repositories to projects during setup or in Settings. Piper understands repo context when you ask questions about your work.

---

## System Health

Run `python main.py status` anytime to verify:
- Database connection
- API key validity
- Integration health
- Performance metrics

---

## What's Coming Next

| Milestone | Focus |
|-----------|-------|
| **M1: Foundation** | Encryption at rest, auth context, WebSocket infrastructure |
| **M2: Activation** | Wiring gaps, Notion activation, lifecycle UI |
| **M3: Skills** | Core skills library, multi-agent coordinator |
| **M4: Documents** | Unified document processing, file browser |
| **M5: Polish** | Registration flow, priority engine |

---

*Next: [Known Issues](Known-Issues) — what to watch out for*
