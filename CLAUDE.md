# CLAUDE.md — AI Assistant Guide for openclaw-security-practice-guide

## Project Overview

This repository is a **documentation-only project** — there is no application code to build, test, or deploy. It contains a security practice guide designed for **high-privilege autonomous AI Agents (OpenClaw)**, shifting from traditional host-based static defense to an "Agentic Zero-Trust Architecture."

The guide is written **Agent-facing**: it is intended to be fed directly to an OpenClaw Agent in chat, which then autonomously deploys the described defense matrix on the target machine. This repository itself is the source of truth for that guide content.

---

## Repository Structure

```
.
├── README.md                        # English README — project overview, deployment flow, FAQ, disclaimer
├── README_zh-CN.md                  # Simplified Chinese README (mirrors README.md content)
├── LICENSE                          # MIT License
├── docs/
│   ├── OpenClaw-Security-Practice-Guide.md      # Stable v2.7 guide (English)
│   ├── OpenClaw极简安全实践指南.md               # Stable v2.7 guide (Chinese)
│   ├── OpenClaw-Security-Practice-Guide-v2.8.md # v2.8 Beta guide (English)
│   ├── OpenClaw极简安全实践指南v2.8.md           # v2.8 Beta guide (Chinese)
│   ├── Validation-Guide-en.md                   # Red Teaming / validation guide (English)
│   └── Validation-Guide-zh.md                   # Red Teaming / validation guide (Chinese)
└── scripts/
    ├── nightly-security-audit.sh                # Reference audit script for v2.7
    └── nightly-security-audit-v2.8.sh           # Reference audit script for v2.8 Beta
```

### Key distinctions

| Path | Purpose |
|---|---|
| `docs/` | The primary deliverable — Markdown guides the Agent reads and executes |
| `scripts/` | **Reference only** — for open-source transparency; users never need to run these manually |
| `README.md` | Human-facing entry point with deployment instructions and FAQ |

---

## Versioning Convention

| Version | Status | Files |
|---|---|---|
| v2.7 | **Stable** | `OpenClaw-Security-Practice-Guide.md`, `OpenClaw极简安全实践指南.md` |
| v2.8 | **Beta** | `OpenClaw-Security-Practice-Guide-v2.8.md`, `OpenClaw极简安全实践指南v2.8.md` |

Version bumps are tracked in commit messages (e.g., `v2.8 Beta`). There is no automated build or release pipeline — releases are manual documentation updates committed to `main`.

---

## Core Concepts (Essential Context for AI Assistants)

### The 3-Tier Defense Matrix

The entire guide is structured around three phases:

1. **Pre-action**: Behavior blacklists (Red/Yellow Lines) + Skill installation security audit
2. **In-action**: Permission narrowing + hash baselines + cross-Skill pre-flight checks
3. **Post-action**: Nightly automated audit (13 core metrics) + optional Git brain backup

### Red Lines vs. Yellow Lines

**Red Lines** — Agent must stop and request human confirmation before proceeding:
- Destructive ops: `rm -rf /`, `mkfs`, `dd if=`, `wipefs`, `shred`
- Credential tampering: modifying `openclaw.json`/`paired.json`/`sshd_config`/`authorized_keys`
- Sensitive data exfiltration via `curl/wget/nc` to unknown hosts, reverse shells
- Persistence mechanisms: `crontab -e`, `useradd`, `systemctl enable` for unknown services
- Code injection: `base64 -d | bash`, `eval "$(curl ...)"`, `curl | sh`
- Blind execution of dependency installs hidden in external docs (supply chain poisoning)
- `chmod`/`chown` targeting core `$OC/` files

**Yellow Lines** — Executable but must be recorded in daily memory:
- Any `sudo` operation
- `pip install` / `npm install -g` after human authorization
- `docker run`
- `iptables`/`ufw` rule changes
- `systemctl restart/start/stop` for known services
- `openclaw cron add/edit/rm`
- `chattr -i` / `chattr +i`

### Path Convention

`$OC` = `${OPENCLAW_STATE_DIR:-$HOME/.openclaw}` — used throughout all documentation to refer to the OpenClaw state directory.

---

## Development Conventions

### Language & Localization

- Every document has both an English and a Simplified Chinese version.
- When adding or updating content, **both language versions must be updated together**.
- The Chinese filename convention uses Chinese characters directly (e.g., `OpenClaw极简安全实践指南.md`).

### Documentation Style

- Use Markdown with GitHub-flavored syntax.
- Emoji are used intentionally for section headers and callouts — preserve this style.
- Tables are used for structured lists (e.g., Red Line command categories).
- Code blocks use `bash` fencing for all shell commands.
- Section structure mirrors the 3-tier defense matrix: Pre-action → In-action → Post-action.

### Scripts (`scripts/`)

- Scripts are reference implementations only — they document what an Agent would generate autonomously.
- v2.7 script uses `/tmp/openclaw/security-reports/` for report storage.
- v2.8 script uses `$OC/security-reports/` (persistent, survives reboots) with 30-day rotation.
- Scripts must include `set -uo pipefail`, explicit healthy-state output, and a summary line.
- Use `head`/`grep` pre-filtering in Bash before passing data to the LLM (token optimization).

---

## Git Workflow

- **Stable content** lives on `main` (or `master`).
- **Feature/AI branches** follow the pattern `claude/<description>-<session-id>`.
- Commit messages should describe the nature of the change (e.g., `v2.8 Beta`, `Revise Red Teaming test cases description`).
- No CI/CD pipeline exists — there are no tests to run, no build steps, no linting enforced via hooks.

---

## Important Warnings for AI Assistants

1. **Do not treat `scripts/` as runnable in this repository context.** They exist for human reference; the Agent on a target machine generates equivalent scripts from the guide text.
2. **The `$OC` path is a runtime variable on a target OpenClaw machine**, not a path in this repository.
3. **Never lock `exec-approvals.json` with `chattr +i`** — the engine writes metadata to it at runtime.
4. **`chattr +i` on `openclaw.json` or `paired.json` will break the OpenClaw gateway** (WebSocket handshakes fail with `EPERM`). v2.7 guide explicitly avoids recommending this; use permission narrowing + hash baselines instead.
5. **This guide cannot defend against engine-level vulnerabilities** — it assumes the OpenClaw engine itself is trustworthy.
6. The guide is intended for **single-user, personal-use Linux servers** running OpenClaw as root. Non-Linux or multi-user environments require adaptation.
7. **Weaker/smaller models should not apply the full guide directly** — behavioral self-inspection requires accurate command semantic parsing across multi-step operations.
