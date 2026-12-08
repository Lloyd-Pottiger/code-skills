---
name: code-simplify
description: Simplify and converge an implementation—whether a feature, module, responsibility, or recent change—toward the simplest, most efficient design that satisfies the requirement from first principles. Use when code has accumulated patches, special cases, unnecessary layers, redundant representations or state transitions, displaced old implementations, duplication, hot-path waste, or obsolete tests.
---

# Code Simplify

## Overview

Use the user-specified scope to understand what the code does and why it exists, then converge the affected responsibility to the simplest, most efficient design that satisfies the requirement and real constraints—removing unnecessary structure and obsolete paths rather than adding another layer around them.

- **Success criterion:** materially reduce concepts, states, branches/special cases, representation conversions, cross-module agreements, or whole-path runtime costs needed to satisfy the contract, without merely shifting complexity or cost elsewhere. Retain the design when no justified simplification improves it.
- **Local preference:** `delete > reuse > merge > abstract`, after choosing responsibility and interface boundaries. A deeper module that removes coordination from several callers can be simpler overall.

## Required Background

Use [`codebase-design`](../codebase-design/SKILL.md) for module interfaces, responsibility boundaries, and the deletion test. Consult [`improve-codebase-architecture`](../improve-codebase-architecture/SKILL.md) if deeper architectural exploration is needed within the same scope; this does not authorize a repository-wide refactor.

When editing source code, load the matching language coder skill (`go-coder` for `.go`, `rust-coder` for `.rs`, or per file type for mixed changes) and follow repository-local rules.

## Guardrails

- **Scope guard:** simplify within the affected responsibility and design seam, including related unchanged code and consumers; avoid unrelated refactors outside that seam. If the simplest coherent design requires a large expansion beyond authorized scope, obtain user confirmation or report it separately.
- **Behavior guard:** preserve externally visible contracts, invariants, operational/performance constraints, and real compatibility guarantees unless intentionally changing them.

## Workflow

1. **Analyze the scope and trace the responsibility:**
   - Start from the user-specified scope (a feature, requirement, module/files, or a git diff/branch/PR/commit range). If none was given, infer the target from working-tree changes or earlier conversation context; ask only if unclear.
   - Read the code in scope—and any relevant diff or commit history—to understand what it does, why it exists, and what edge cases it handles.
   - Step outward to trace entrypoints, callers, data flow, and lifecycle end to end through the complete affected implementation.
2. **Establish the contract and real constraints:**
   - Pin down the real requirement, consumers, observable behavior, invariants, and natural owners. Treat the current code shape as evidence, not a constraint that must be preserved.
   - Separate real compatibility constraints (external callers, persisted data, released versions, rolling deployments) from internal contracts whose consumers move together.
3. **Run three parallel review lenses** (via subagents by default; locally if unavailable or requested):
   - **Overall design** (step 4): evaluates responsibilities, interfaces, representations, state transitions, and invariant ownership across the affected implementation.
   - **Retirement** (step 5): identifies obsolete or displaced paths, adapters, flags, fallbacks, and unmigrated consumers.
   - **Local quality** (steps 7–8): checks reuse, clarity, whole-path efficiency, and test alignment on the surviving code (provisional until design and retirement settle).
   - Give every reviewer the contract/constraints, repository instructions, the initial scope (with diff/history context when relevant), and the complete affected implementations, callers, tests, config, and docs, plus source paths for further tracing. Reviewers return evidence-backed findings without editing files.
4. **Converge the overall design:**
   - Compare the current end-to-end implementation against the simplest, most efficient design from scratch for the same contract and constraints.
   - Replace accumulated special cases, flags, adapters, or defensive workarounds with one coherent design rather than polishing them individually.
   - Consolidate each invariant at its natural owner so callers need fewer agreements, without creating a catch-all module.
   - Collapse duplicate fields, conversions, caches, and intermediate states into one authoritative representation unless real protocol, persistence, concurrency, or performance constraints justify keeping them separate.
5. **Retire obsolete and displaced implementations:**
   - For each candidate path, adapter, caller precheck, fallback/compensation hook, flag, cached state, config, or test, check whether the surviving design already satisfies its purpose.
   - Migrate affected internal consumers and delete obsolete artifacts within authorized scope. Preserve genuinely lagging consumers and required compatibility; record concrete retirement blockers.
   - Verify the surviving owner covers every required guarantee and failure path before removing any check or recovery path.
6. **Reconcile and apply:**
   - Settle design and retirement decisions before local polish, discarding local findings on code that disappears.
   - Apply justified changes within authorized scope (or report recommendations for review-only requests). Never invent churn when the current design is already sound.
7. **Optimize surviving code and reconcile tests/docs:**
   - Reuse existing capabilities, consolidate duplicate logic, and tighten interfaces only when doing so reduces caller knowledge.
   - Check whole-path costs: allocations/copies, repeated parsing or IO, scan bounds, lock contention, concurrency bounds, resource growth/cleanup, and TOCTOU existence prechecks.
   - Remove comments that restate code or narrate patch history; keep purpose, invariants, compatibility, and non-obvious rationale.
   - Preserve coverage of every distinct current guarantee (including regression, concurrency, lifecycle, and failure behavior) through supported entrypoints; remove scaffolding, implementation-shape assertions, and tests that only protected retired contracts or patch workarounds.
8. **Verify and report:**
   - Run applicable repository checks scaled to the scope, verify preserved contracts through surviving entrypoints, and confirm retired paths have no remaining consumers or stale config references.
   - Report material simplifications and any concrete retirement or scope blockers; state clearly if no changes are justified.

## Example

A user points to an execution handler that has accumulated caller prechecks, intermediate status flags, and compensation callbacks across several changes, even though one owner now has all state needed to enforce the invariant atomically.

Analyzing the given scope clarifies what guarantees those checks and callbacks protect; looking across the full operation shows they can be collapsed into the natural owner. Migrate internal callers to the smaller interface, delete the displaced flags, prechecks, callbacks, and obsolete tests, preserve any distinct recovery guarantee still required, and verify behavior through supported entrypoints.
