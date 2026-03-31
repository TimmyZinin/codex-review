# codex-review

Claude Code skill for independent code review using OpenAI Codex CLI.

## What it does

Runs [OpenAI Codex CLI](https://github.com/openai/codex) in **sandboxed read-only mode** to perform independent code review of your changes — right from Claude Code, without switching terminals.

**Operating model:** Claude writes code → Codex reviews it independently → Claude fixes findings.

Cross-model review catches bugs that a single model misses.

## Features

- **Read-only sandbox** by default (`-s read-only`) — Codex cannot modify your files
- **Pre/post verification** — checks `git status` before and after to confirm nothing changed
- **Structured output** — findings sorted by severity: CRITICAL → HIGH → MEDIUM → LOW
- **Flexible scope** — review staged changes, unstaged changes, specific files, or commit ranges
- **Custom focus** — security audits, architecture review, or any custom criteria

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed and configured
- [OpenAI Codex CLI](https://github.com/openai/codex) installed: `npm install -g @openai/codex`
- `OPENAI_API_KEY` environment variable set
- Inside a git repository

## Installation

Copy the skill into your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/codex-review
curl -o ~/.claude/skills/codex-review/SKILL.md \
  https://raw.githubusercontent.com/TimmyZinin/codex-review/main/SKILL.md
```

Or clone the repo:

```bash
git clone https://github.com/TimmyZinin/codex-review.git
cp codex-review/SKILL.md ~/.claude/skills/codex-review/
```

## Usage

In Claude Code:

```
/codex-review                    # review current staged/unstaged changes
/codex-review security           # security-focused review (OWASP Top 10)
/codex-review path/to/file.py    # review specific file
/codex-review "check error handling"  # custom focus
/codex-review --yolo             # bypass sandbox (use with caution)
```

## How it works

```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│ Claude Code  │────▶│  codex exec  │────▶│   Review    │
│ (writer)     │     │  -s read-only│     │   Output    │
└─────────────┘     └──────────────┘     └─────────────┘
      │                                        │
      │         ┌──────────────┐               │
      └────────▶│  Fix findings │◀──────────────┘
                └──────────────┘
```

1. **Prerequisites check** — verifies `codex` is installed and you're in a git repo
2. **Scope detection** — determines what to review (staged, unstaged, file, or commit range)
3. **State snapshot** — saves `git status` before review
4. **Prompt assembly** — builds a structured review prompt with hard constraints
5. **Codex execution** — runs `codex exec -s read-only` with the prompt (timeout: 10 min)
6. **Integrity check** — compares `git status` after to ensure nothing was modified
7. **Results** — displays findings with verdict (APPROVED / NEEDS_CHANGES)

## Output format

```
CODEX REVIEW

VERDICT: NEEDS_CHANGES (1 critical, 2 high)

FINDINGS:

[CRITICAL] SQL injection in user search
File: src/api/users.py:42
Issue: String concatenation in SQL query
Fix: Use parameterized query with %s placeholder

[HIGH] Missing auth check on admin endpoint
File: src/api/admin.py:15
Issue: No @require_admin decorator
Fix: Add authentication middleware
```

## Review criteria

| Category | What it checks |
|----------|---------------|
| **Correctness** | Logic errors, off-by-one, null/undefined, race conditions, unhandled edge cases |
| **Security** | Injection (SQL, XSS, command), hardcoded secrets, broken auth/authz, SSRF, path traversal |
| **Architecture** | Coupling, separation of concerns, naming, duplication |
| **Tests** | Missing test coverage for new code, uncovered edge cases |

## Safety

- Codex runs in **read-only sandbox** by default
- The skill explicitly prohibits Codex from modifying files, running git write commands, or installing dependencies
- Pre/post `git status` comparison detects any unauthorized changes
- If files were modified, the user is warned but **nothing is auto-reverted** — you decide

## Part of the review ecosystem

| Skill | Engine | Speed | Best for |
|-------|--------|-------|----------|
| `/codex-review` | OpenAI Codex | ~2-5 min | Security, final gate |
| `/mm-review` | MiniMax M2.5 | ~30 sec | Architecture, quick check |
| `/combo-review` | MiniMax → Codex | ~5-7 min | Full dual review before deploy |

## License

MIT
