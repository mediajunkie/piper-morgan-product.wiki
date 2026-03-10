# Getting Started

Set up Piper Morgan locally in 20-50 minutes. Subsequent runs take 5-10 minutes.

---

## Prerequisites

- **Python 3.11 or 3.12** (3.13 not yet supported)
- **Docker** (for PostgreSQL, Redis, ChromaDB)
- **Git**
- **An AI API key**: OpenAI or Anthropic (Anthropic recommended)

## Storage Requirements

| Component | Size |
|-----------|------|
| Docker images | ~4 GB |
| Python packages | ~1 GB |
| Database | ~100 MB (grows with usage) |
| **Total recommended** | **~6 GB free** |

---

## Quick Setup

### macOS / Linux / WSL2

```bash
# Clone the production branch (stable alpha releases)
git clone --depth 1 -b production https://github.com/mediajunkie/piper-morgan-product.git
cd piper-morgan-product

# Run the automated setup
./scripts/alpha-setup.sh
```

The setup script will:
1. Check your prerequisites
2. Create a Python virtual environment
3. Install dependencies (~216 packages)
4. Generate a JWT secret
5. Start Docker containers (PostgreSQL, Redis, ChromaDB)
6. Open the setup wizard at http://localhost:8001/setup

### Windows

```cmd
git clone --depth 1 -b production https://github.com/mediajunkie/piper-morgan-product.git
cd piper-morgan-product
.\scripts\alpha-setup.bat
```

---

## Setup Wizard

Once the server is running, visit **http://localhost:8001/setup** in your browser.

The wizard walks you through:
1. **System health check** — verifies Docker, Python, ports, and database
2. **API key configuration** — enter your OpenAI or Anthropic key
3. **User account creation** — set up your login
4. **Integration connections** — optionally connect Slack (OAuth), Google Calendar (OAuth), GitHub (PAT), or Notion (API key)
5. **Repository linking** — connect a GitHub repository to your project

You can skip integrations and add them later in Settings.

---

## Your First Conversation

After setup, visit **http://localhost:8001** and log in. Then just talk to Piper:

- **"Hello!"** — Piper will introduce herself and offer to help set up your portfolio
- **"What can you do?"** — Get an overview of capabilities
- **"What's on my calendar this week?"** — If you connected Google Calendar
- **"Let's write a standup"** — Start an interactive standup report

Piper converses naturally. You don't need special commands — just type what you need.

---

## Subsequent Runs

```bash
cd piper-morgan-product

# Start Docker services (if not already running)
docker compose up -d

# Activate your virtual environment
source .venv/bin/activate  # macOS/Linux
# or: .venv\Scripts\activate  # Windows

# Start Piper
python main.py
```

Visit http://localhost:8001 — you're back in business.

---

## Common Setup Issues

| Problem | Solution |
|---------|----------|
| Port 8001 already in use | Check for existing Piper process: `lsof -i :8001` |
| Docker containers won't start | Make sure Docker Desktop is running |
| Database migration errors | Run `alembic upgrade head` manually |
| Can't connect to PostgreSQL | Piper uses port **5433** (not the default 5432) |
| Python version mismatch | Ensure `python --version` shows 3.11.x or 3.12.x |
| Git branch confusion | Make sure you're on `production` branch: `git checkout production` |

For more detailed troubleshooting, see the [Alpha Testing Guide](https://github.com/mediajunkie/piper-morgan-product/blob/production/docs/ALPHA_TESTING_GUIDE.md) in the repository.

---

## Updating to a New Version

```bash
cd piper-morgan-product
git pull origin production
pip install -r requirements.txt  # if dependencies changed
alembic upgrade head             # apply database migrations
python main.py                   # start the updated version
```

Check the [Release History](Release-History) for what's new in each version.

---

*Next: [Feature Guide](Feature-Guide) — see what Piper can do*
