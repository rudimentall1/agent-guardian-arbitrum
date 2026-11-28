# Agent Guardian — Agent Instructions

- Read `README.md`, contract interfaces, threat model, and tests before changing identity, policy, execution, wallet custody, or recovery behavior.
- Preserve owner-controlled recovery, exact authorization binding, replay protection, and fail-closed execution.
- The advisory structural scan is defined in `.github/workflows/architecture-audit.yml` and documented in `docs/ARCHITECTURE-QUALITY.md`.
- The pilot scans TypeScript and JavaScript tooling only. Solidity contracts are not scanned.
- Treat findings as architecture prompts, not confirmed security defects. Never change contract behavior solely to make the architecture report smaller.
- Do not add a blanket allowlist or use `--update-allow` without a reviewed and documented exception.
- This scan is not a smart-contract audit and does not replace Hardhat, Solidity, or adversarial tests.
