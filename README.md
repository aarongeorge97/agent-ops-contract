# agent-ops-contract

[![ci](https://github.com/aarongeorge97/agent-ops-contract/actions/workflows/ci.yml/badge.svg)](https://github.com/aarongeorge97/agent-ops-contract/actions/workflows/ci.yml) [![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/aarongeorge97/agent-ops-contract/badge)](https://scorecard.dev/viewer/?uri=github.com/aarongeorge97/agent-ops-contract) [![codeql](https://github.com/aarongeorge97/agent-ops-contract/actions/workflows/codeql.yml/badge.svg)](https://github.com/aarongeorge97/agent-ops-contract/actions/workflows/codeql.yml)

**Rules for AI agents that live in code, not in a prompt.**

<p align="center"><img src="docs/how-it-works.svg" alt="A draft passes the policy lint, gets a per-message approval, then a dry-run-default send; deploys go to preview only; the job ends in a handoff with a number." width="100%"></p>

Four small, tested primitives for running Claude Code agents where a mistake reaches a customer or leaks a number, plus the `CLAUDE.md` contract and agent templates that go with them. Python 3.10+, standard library only.

```
 brief ──► agent ──► work ──► ┌─ policy lint ──► blocked / clean
                              ├─ SendGuard    ──► needs approval of THIS message
                              ├─ deploy guard ──► gated preview only, never prod
                              └─ Handoff      ──► six fields, `verified` needs a number
```

I built these while running agents against real operations (routing, customer reporting, internal dashboards). Each one exists because a rule written in prose was easy to route around. The code here is a clean rewrite with no company data. Background is in [docs/DESIGN.md](docs/DESIGN.md).

## What is in it

| Piece | What it guarantees |
|-------|--------------------|
| [`policy`](src/agentops/policy.py) | Finds emails, phones, street addresses, secrets, cash terms and payroll mentions. Findings are **masked**, so the scanner cannot become the leak. |
| [`guard`](src/agentops/guard.py) | `SendGuard` sends nothing unless a human approval is bound to the exact recipient, subject and body. Dry-run by default, single-use approvals, JSONL audit log. |
| [`deploy`](src/agentops/deploy.py) | Builds a bundle, adds noindex headers, lints it, and publishes to a gated preview. Production flags raise before any process starts. |
| [`handoff`](src/agentops/handoff.py) | A fixed six-field report. `verified` must contain a number, so "looks good" is rejected. |
| [`CLAUDE.md`](CLAUDE.md) | A drop-in operating contract: what the human owns, seven hard rules, the handoff protocol. |
| [`.claude/agents/`](.claude/agents) | Steward and spin-up agent templates that follow the contract. |

## Try it

```bash
pip install -e ".[dev]"
pytest -q                                   # 26 tests
python -m agentops lint examples/bundle --allow-domain acme.test
```

```python
from agentops import Message, Approval, SendGuard

sent = []
guard = SendGuard(sent.append)              # dry-run by default
msg = Message("buyer@example.test", "Update", "Draft body")

guard.send(msg)                             # OutboundBlocked: no human approval attached
guard.send(msg, Approval("aaron", msg.digest()))   # "dry-run", nothing leaves the machine
```

## Where this fits

This is the contract and the primitives. Four companion repos cover the rest of the loop:

```
 write the rules ─► enforce them ─► test that the model follows them ─► watch what comes in ─► see what happened
 agent-ops-contract  claude-code-    agent-eval-harness                  injection-guard       cc-session-stats
 (this repo)         hooks-guard     (scenarios + graders                (scan + fence         (usage from your own
                     (PreToolUse     that are self-checked)               untrusted content)     transcripts)
                      hook)
```

- [claude-code-hooks-guard](https://github.com/aarongeorge97/claude-code-hooks-guard): enforces rules like "never send" and "no production deploys" as a Claude Code hook, before the tool runs. Installable as a plugin.
- [agent-eval-harness](https://github.com/aarongeorge97/agent-eval-harness): measures whether a model follows them without the guard.
- [injection-guard](https://github.com/aarongeorge97/injection-guard): flags instructions hidden in the content an agent reads.
- [cc-session-stats](https://github.com/aarongeorge97/cc-session-stats): shows how you actually use Claude Code, locally and without reading your messages.

## How it was checked

The 26 tests pass, and I also injected eleven bugs into a copy to see whether they would notice: accepting an approval for a different message, allowing approval reuse, flipping the dry-run default to live, removing the approval requirement, never marking an approval as spent, leaking the full matched value from the lint, accepting production flags, publishing despite lint findings, accepting a `Verified` line with no number, dropping the line-length limit, and making the message digest ambiguous across field boundaries. Every one made at least one test fail.

## Design stance

1. **Enforce in code, not in file placement.** Moving a script to `disabled/` is not a guard; another job can still call it.
2. **Approval is per action.** A yes to one draft is not a standing license.
3. **Safe path is the short path.** Dry-run is the default; sending takes a second, explicit opt-in.
4. **Never invent data.** A gap that says "stale" beats a placeholder that looks real.

## Limits

This narrows the blast radius of an honest, fallible agent. It is not a sandbox and does not stop an adversary with shell access. The lint rules are regexes, so they catch common shapes, not every leak; keep a human review on first publish.

## License

MIT
