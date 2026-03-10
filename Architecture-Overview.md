# Architecture Overview

A high-level look at how Piper Morgan is built.

---

## System Architecture

```
┌─────────────────────────────────────────────────┐
│                  Browser (UI)                    │
│         http://localhost:8001                     │
└──────────────────┬──────────────────────────────┘
                   │
┌──────────────────▼──────────────────────────────┐
│              FastAPI (web/app.py)                 │
│         Routes, middleware, templates             │
└──────────────────┬──────────────────────────────┘
                   │
┌──────────────────▼──────────────────────────────┐
│           Intent Classification                   │
│      services/intent_service/                     │
│  "What is the user trying to do?"                │
└──────────────────┬──────────────────────────────┘
                   │
        ┌──────────┼──────────┐
        ▼          ▼          ▼
   ┌─────────┐ ┌────────┐ ┌────────────┐
   │ Domain  │ │ Integ- │ │ Orchestr-  │
   │ Services│ │ rations│ │ ation      │
   │         │ │        │ │            │
   │ models  │ │ Slack  │ │ Workflows  │
   │ learning│ │ GitHub │ │ Multi-step │
   │ prefs   │ │ Cal    │ │ planning   │
   │ context │ │ Notion │ │            │
   └────┬────┘ └───┬────┘ └─────┬──────┘
        │          │             │
        ▼          ▼             ▼
   ┌─────────────────────────────────┐
   │   PostgreSQL  │  Redis  │ Chroma│
   │   port 5433   │  6379   │ 8000  │
   └─────────────────────────────────┘
```

---

## Key Components

### Intent Service
The universal entry point for all user requests. Every message goes through intent classification before routing to the appropriate handler. There are 27+ handlers covering identity queries, temporal queries, project management, integration actions, and more.

### Domain Model
The heart of the system. Defined in `services/domain/models.py`.

**Core entities**: User, Project, Repository, Todo, TodoList, List, Conversation, ConversationTurn

**Object Model Grammar**: "Entities experience Moments in Places"
- **Entity** = an actor with identity (User, Piper, Team)
- **Moment** = a bounded significant occurrence (a standup, a conversation turn)
- **Place** = where action happens (Slack channel, web chat, calendar)

See [Glossary](Glossary) for detailed definitions.

### Entity Concept Model (PDR-003)
The relationship between core business concepts:

| Relationship | Cardinality | Example |
|-------------|-------------|---------|
| Product ↔ Project | Many-to-many | A platform project serves multiple products |
| Project ↔ Repository | Many-to-many | Monorepos, shared libraries |
| Product ↔ Repository | Derived | Product → Projects → Repositories |

### Integrations
Plugin architecture for connecting external services:
- **Slack**: OAuth-based, send/receive messages
- **Google Calendar**: OAuth-based, event queries
- **GitHub**: PAT-based, issue management, repository linking
- **Notion**: API key, page/database access
- **MCP**: Model Context Protocol for agent communication

Each integration follows the Plugin Wrapper pattern (Pattern-031): a thin adapter that translates between Piper's domain model and the external API.

### Learning System
Piper adapts to users over time:
- **Preference detection**: Learns communication style, verbosity, format preferences
- **Pattern learning**: Identifies recurring workflows and habits
- **Knowledge system**: RAG-based retrieval using ChromaDB embeddings

---

## Key Design Decisions

The project maintains 61 Architecture Decision Records (ADRs). Some highlights:

| ADR | Decision |
|-----|----------|
| ADR-035 | Inchworm Protocol — sequential completion, no parallel half-done work |
| ADR-040 | CODE ≠ DATA — never hardcode what should be configurable |
| ADR-045 | Object Model Grammar — "Entities experience Moments in Places" |
| ADR-055 | Object Model Implementation — technical spec for the grammar |

Full ADR catalog is in [`docs/internal/architecture/current/adrs/`](https://github.com/mediajunkie/piper-morgan-product/tree/main/docs/internal/architecture/current/adrs).

---

## Code Structure

```
main.py                    # Entry point (start here)
web/app.py                 # FastAPI application
services/
  ├── domain/models.py     # Domain model definitions
  ├── intent_service/      # Intent classification + handlers
  ├── integrations/        # Slack, GitHub, Calendar, Notion, MCP
  ├── orchestration/       # Workflow coordination
  ├── learning/            # Preference and pattern learning
  ├── knowledge/           # RAG system with embeddings
  └── shared_types.py      # All enums
config/
  └── PIPER.user.md        # User configuration
tests/
  ├── unit/                # 6,100+ unit tests
  └── integration/         # Integration tests
```

---

*Next: [Multi-Agent Methodology](Multi-Agent-Methodology) — how the team works*
