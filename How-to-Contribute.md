# How to Contribute

Piper Morgan is an open project and we welcome participation at every level — you don't need to write code to contribute meaningfully.

---

## Ways to Help

### Test and Report (No code required)
The most valuable contribution right now is honest feedback from real users.

- **Run Piper locally** and try things. See [Getting Started](Getting-Started).
- **Report what's confusing**, not just what's broken. UX friction is as important as bugs.
- **File issues** on [GitHub](https://github.com/mediajunkie/piper-morgan-product/issues) with clear reproduction steps.
- **Test specific features** listed in [Known Issues > Needs Testing](Known-Issues).

### Share Feedback
- What feels natural? What feels awkward?
- Where did Piper surprise you (good or bad)?
- What did you expect that didn't happen?

### Contribute Code
If you want to work on the codebase:

1. **Fork the repository** on GitHub
2. **Clone your fork** and set up locally (see [Getting Started](Getting-Started))
3. **Create a feature branch** from `main`
4. **Make your changes** with tests
5. **Submit a pull request** — branch protection requires PRs for all contributors

#### Code Conventions
- Python 3.11+, type hints encouraged
- Tests in `tests/unit/` and `tests/integration/`
- Run tests: `PYTHONPATH=. python -m pytest tests/unit/ -v`
- All business logic in `services/` (no direct DB access)
- Domain models: `services/domain/models.py`
- Enums: `services/shared_types.py`
- Server runs on port 8001, PostgreSQL on 5433

#### Before Submitting
- Run the full test suite and ensure it passes
- Check that `./scripts/fix-newlines.sh` passes (pre-commit hook enforces this)
- Write clear commit messages describing what and why

### Discuss Methodology
The multi-agent methodology is as much a deliverable as the code. If you're interested in human-AI collaboration patterns:
- Read [Multi-Agent Methodology](Multi-Agent-Methodology) and [Patterns & Principles](Patterns-and-Principles)
- Open a discussion on GitHub with your observations
- Share your own experiences building with AI agents

---

## What We're Looking For

### Right Now (March 2026)
- Alpha testers willing to run Piper and report their experience
- Feedback on conversational UX (does Piper feel like a colleague or a chatbot?)
- Platform-specific testing (especially Windows and Linux)
- Accessibility testing (keyboard navigation, screen readers)

### Coming Soon
- M1 sprint work (see [Feature Guide > What's Coming](Feature-Guide))
- Documentation improvements
- Integration testing with different Slack/Calendar setups

---

## Communication

- **Issues**: [GitHub Issues](https://github.com/mediajunkie/piper-morgan-product/issues) for bugs and feature requests
- **Pull Requests**: For code contributions
- **The Weekly Ship**: Follow our progress via [The Weekly Ship](The-Weekly-Ship) publications

---

*Next: [Release History](Release-History) — version timeline*
