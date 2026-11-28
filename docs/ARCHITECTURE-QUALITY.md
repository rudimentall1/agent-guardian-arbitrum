# Architecture Quality Audit

**Status:** advisory pilot enabled for pushes to `main`, pull requests targeting `main`, and manual dispatch.  
**Workflow:** `.github/workflows/architecture-audit.yml`  
**Scope:** TypeScript.

## Purpose

[deslop-please](https://github.com/Bor4brn/deslop-please) checks source structure using the principle of deep modules and narrow interfaces. It reports module cycles, tangled dependencies, exposed object fields, shallow modules, wide directories, and long files.

Treat diagnostics as architecture signals that require source review. They are not confirmed defects. Do not mechanically move code, widen abstractions, or change public interfaces simply to reduce a diagnostic count.

## Pinned toolchain

The workflow pins:

- `deslop-please` to commit `cfabfb9ee417e150d5342e8ef0d6a0fe725cc9a0`;
- Rust toolchain `1.99.0` to build the CLI;
- `@sourcegraph/scip-typescript@0.5.2` as the language indexer.

The CLI and indexer are installed on the ephemeral GitHub Actions runner. They are not added to application/runtime dependencies or lockfiles.

## Execution and reporting

The workflow runs on pushes to `main`, pull requests targeting that branch, and manual dispatch. It writes JSON diagnostics and indexer stderr to the runner's temporary directory and uploads them as a 14-day Actions artifact.

The CLI returns:

- `0`: no architectural findings;
- `1`: architectural findings were reported;
- `2`: the scan could not complete because of a tool, indexer, or configuration error.

The scan step is explicitly advisory. Findings and scan-time errors do not block the existing application CI. Toolchain/indexer installation failures still fail this separate workflow. The step summary distinguishes findings from execution errors; an execution error must never be treated as a clean scan.

No allowlist is configured, and the workflow never runs `--update-allow`.

## Local execution

On Ubuntu 24.04 with Rust 1.99.0 and Node.js 22:

```bash
cargo install --git https://github.com/Bor4brn/deslop-please --rev cfabfb9ee417e150d5342e8ef0d6a0fe725cc9a0 --locked deslop-please
npm install --global --no-audit --no-fund @sourcegraph/scip-typescript@0.5.2
deslop-please --language auto --json
```

Indexes are cached outside the repository. The tool does not rewrite source files.

## Coverage limits

- Solidity contracts are not analyzed.
- JavaScript `field-leak` coverage is partial; the upstream tool documents it as limited to class-body fields.

This is not a security audit. It does not assess authorization correctness, contract vulnerabilities, cryptography, dependency CVEs, secrets, or runtime behavior. It does not replace the repository's existing tests, threat-model review, dependency review, or live evidence requirements.

## Initial scan baseline — 2026-11-28

The completed scan is [Architecture Audit run #46113612788](https://github.com/rudimentall1/agent-guardian-arbitrum/actions/runs/46113612788). The analyzer returned exit code `1` with **1 diagnostic**, `wide-directory`: `contracts-test/` (20 entries). Solidity contracts, wallet custody, EIP-712 signature validation, and chain execution were not scanned.

The JSON report and indexer stderr are available in [artifact 15250283642](https://github.com/rudimentall1/agent-guardian-arbitrum/actions/runs/46113612788/artifacts/15250283642), retained for 14 days. No application source was changed and no diagnostic was suppressed. Keep this as a dated snapshot, not as a claim about later commits.
