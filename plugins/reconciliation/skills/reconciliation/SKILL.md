---
name: reconciliation
description: "General-purpose reconciliation (recon) workflow for independent acceptance between a main agent (Verifier) and an assistant/worker (Builder). Use when delegating implementation tasks, before accepting or closing any substantive or high-risk change, or when asked to run recon/reconciliation."
---

# Reconciliation (Recon)

Reconciliation establishes a shared contract between a Builder (assistant/worker) and a Verifier (main agent/reviewer) on what to hand off, how to verify independently, and when a task is actually done.

**Core rule:** The agent that made the change does not sign its own PASS. Acceptance is based on the original requirements and the actual artifact/runtime state, never on the Builder's self-reported summary alone. Project-mandated gates always take precedence over the lightweight path below.

## Roles

- **Builder (Execution):** Implements the change within agreed boundaries, runs self-checks, and delivers a verifiable handoff.
- **Verifier (Acceptance):** Evaluates the actual diff, files, and runtime behavior in an independent context against the original requirements and acceptance criteria.
- **Owner / Decision Maker:** Resolves requirement conflicts, risk trade-offs, missing access/environment blocks, or out-of-scope decisions.

## 1. Builder Handoff Contract

Before handing work back for recon, the Builder must provide:

1. **Task & Target Reference:** Original task/acceptance criteria being satisfied, artifact version/commit/branch, and target environment (if applicable).
2. **Change Scope:** Exact list of modified/added/deleted files or resources (matching actual `git diff` / system state).
3. **Reproducible Evidence:** Exact verification commands run, expected vs. observed (redacted) outputs for critical checks, and any live endpoint/runtime results.
4. **Open Issues & Side-Effect Boundaries:** Unverified paths, missing permissions/environments, skipped checks, and confirmation that no unauthorized side effects occurred (e.g., unapproved commits/pushes, out-of-scope edits, or production mutations).

## 2. Verifier Independent Check

The Verifier must check the real artifact rather than trusting the handoff narrative:

1. **Verify Scope (`diff` / Artifact Inspection)** — Inspect the actual `git diff` or changed files against the original goal and acceptance criteria. Reject silent scope creep, missing requirements, leftover debug files, or unnecessary defensive bloat.
2. **Reproduce Independently (Controlled & Authorized)** — Re-run critical build, lint, test, or runtime checks yourself. Any live/runtime verification must stay strictly within authorized, side-effect-controlled environments. For deployment scripts, configs, or live services, verify idempotency and actual runtime responses directly.
3. **Check Upstream Gates & Safety** — Code changes: Confirm required upstream code-review gates (e.g., dual-review-loop or project CI checks) have converged; reject if missing. Non-code changes (configs, deployments, ops, docs): Skip code-review gates unless mandated by the project, and verify runtime/artifact state directly. Verify rollback safety, secret hygiene (no plaintext credentials in repos/reports), and boundary conditions.
4. **Issue Verdict** —
   - **PASS:** Every requirement and acceptance criterion is met with directly observed evidence. State the verified scope and evidence briefly; the round is closed.
   - **FAIL:** One or more requirements have a concrete, observed discrepancy. Cite file/line or command evidence for each gap and send back to the Builder for targeted fixes followed by another recon round.
   - **BLOCKED:** Verification cannot complete due to missing permissions, unavailable environment, or unobtainable critical evidence (not a proven implementation defect). Escalate to the Owner to decide how to supply evidence or adjust acceptance criteria, then re-verify.

## 3. Escalation Rule

Stop and escalate to the Owner / Decision Maker whenever:

- Original requirements conflict with actual codebase/environment constraints;
- Verification is BLOCKED by missing credentials, environment access, or third-party dependencies;
- Fixing a discrepancy requires an irreversible/high-risk action or an authorization not yet granted;
- Scope or design trade-offs go beyond the agreed task boundary.

## 4. Triggering & Precedence

- **Project gates first:** If the repository or team mandates independent recon for all tasks, follow that rule.
- **Mandatory independent recon:** Substantive code changes, cross-module edits, deployment/cluster/database modifications, or high-risk changes without deterministic automated test coverage.
- **Lightweight self-verification (only when no mandatory independent gate applies):** Low-risk, reversible edits (e.g., pure documentation or trivial fixes already covered by deterministic automated tests). Closure still requires checking the actual diff/artifact, recording real verification output, and stating why independent recon was skipped.
