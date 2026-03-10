# Known Issues

**Version**: 0.8.6
**Last Updated**: March 2026

This page helps you avoid wasting time on things we already know about.

---

## Blocking Issues

_None currently. All P0 issues are resolved._

---

## Known Bugs

| Issue | Description | Impact | Workaround |
|-------|-------------|--------|------------|
| [#696](https://github.com/mediajunkie/piper-morgan-product/issues/696) | Settings uses hardcoded user ID | Audit trail accuracy | Functionally fine for single-user alpha testing |
| [#697](https://github.com/mediajunkie/piper-morgan-product/issues/697) | Intent service uses hardcoded user ID | User context not fully preserved | Same — single-user testing unaffected |

---

## Partially Complete Features

| Feature | What Works | What Doesn't Yet |
|---------|------------|------------------|
| **Data Encryption** | API keys encrypted in keychain, passwords bcrypt-hashed | Data at rest not fully encrypted — use test data only |
| **GitHub OAuth** | PAT token auth works | OAuth connect flow planned for future |
| **Advanced Privacy** | Owner-based access, sharing | Granular controls planned for beta |

---

## Needs Testing

We'd especially appreciate feedback on these features:

| Feature | What to Test | How to Access |
|---------|--------------|---------------|
| **Portfolio Onboarding** | Does the conversational project setup make sense? | Say "Hello!" as a new user |
| **Interactive Standup** | Does iterative refinement feel natural? | Say "let's write a standup" |
| **Learning System** | Does Piper adapt to your style over time? | Use for a few days |
| **Soft Workflow Offers** | Do workflow suggestions feel natural or annoying? | Chat naturally about work tasks |
| **Accessibility** | Keyboard navigation, screen reader support | Tab through UI, test with VoiceOver |

---

## Platform Notes

### macOS
- Primary development platform. Most thoroughly tested.

### Windows
- Setup script (`alpha-setup.bat`) available but less tested
- WSL2 recommended for best experience
- See [Ted Nadeau's setup experience](https://github.com/mediajunkie/piper-morgan-product/issues?q=windows) for Windows-specific issues

### Linux
- Should work similarly to macOS
- Docker required (Podman not tested)

---

## How to Report a Bug

### Before Reporting
1. Check this page — is it already known?
2. Gather system info: `python main.py status > status.txt`

### What to Include
```
WHAT I TRIED: [specific action]
WHAT I EXPECTED: [expected result]
WHAT HAPPENED: [actual result]
SYSTEM: [OS, Python version, browser]
```

### Where to Report
[Open an issue on GitHub](https://github.com/mediajunkie/piper-morgan-product/issues/new) with the above information.

---

*Next: [How to Contribute](How-to-Contribute) — ways to help*
