# Changelog

## 0.1.1 (2026-12-10)

- **Supply-chain hardening.** Every GitHub Action is pinned to a commit SHA; workflows default to read-only tokens; Dependabot keeps the pins current.
- **OpenSSF Scorecard** runs weekly and on every push to `main`, and publishes its score (badge in the README).
- **CodeQL** scans the Python code and the workflows themselves (`security-extended` queries).
- **Ruff** lint in CI (`ruff.toml`): pyflakes, bugbear, pyupgrade, import order, and pylint errors.
- **Signed build provenance.** Each release builds the wheel and sdist in CI and attests them; verify with `gh attestation verify <file> --repo aarongeorge97/agent-ops-contract`.

## 0.1.0 (2026-12-10)

Send gate, policy lint, preview-only deploy guard, evidence-required handoffs; 26 tests; mutation-checked with 11 injected bugs.
