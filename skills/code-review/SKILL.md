---
name: code-review
description: Review a feature, module, requirement implementation, branch, commit, PR, or working-tree change with an independent reviewer subagent in a fresh context, evaluating first-principles design simplicity and efficiency alongside spec compliance, correctness, performance, and repository standards. Use when explicitly invoked, when asked for a deep or second-pass review, or as the final review phase after substantial implementation.
---

# Code Review

Dispatch one dedicated reviewer subagent in a fresh context and wait for its result. The reviewer owns evidence discovery and review; the main agent verifies and triages the result only after the reviewer returns.

## Fresh Context Rule

- Dispatch exactly one reviewer per review scope and let it finish before triage.
- Do not run a separate manual review or inspect the code/diff in parallel as a substitute for waiting.
- Do not produce findings, a review summary, or a final answer until the reviewer returns.
- While waiting, send brief progress updates only when the user asks for status.

## Fit

Use this skill when:
- The user explicitly asks for an independent or deep review.
- A feature, module, or change is non-trivial, high-risk, production-critical, or performance-sensitive.
- A substantial implementation is complete and needs a final independent pass.

Avoid this skill when:
- The request is a quick lookup handled by direct inspection.
- Code is still changing rapidly and the review would immediately go stale.
- The user wants an interactive design discussion rather than an independent review.

## Workflow

1. **Pin the review scope.**
   Derive one concrete scope from the user request and repository state—a feature, module, file/symbol set, requirement implementation, or a working-tree/branch/commit/PR change:
   ```text
   Review <feature/module/path> against <requirement/spec/goal>
   Review <feature/module/path> for <specific risk or behavior>
   Review current working-tree changes (staged, unstaged, and untracked files)
   Review changes against base branch <branch>
   Review commit <sha> (<title>) or range <sha1>..<sha2>
   ```
   Validate before dispatching:
   - Confirm target paths or symbols exist for direct scopes (no `git diff` required).
   - Resolve named refs (merge-base with `HEAD` for branches/tags; explicit endpoints for ranges) and verify the diff is non-empty when the user explicitly asked to review a change or range.
   - Stop if the scope is invalid or remains ambiguous after inspecting the repository.

2. **Attach known context.**
   Include any user-supplied requirement, issue, PRD, spec, acceptance criteria, or standards paths. Do not invent a spec when none is known; the reviewer will discover repository-backed sources and report gaps.

3. **Dispatch the reviewer subagent.**
   Read [`references/review-brief.md`](references/review-brief.md). Dispatch to the host's reviewer agent when available, otherwise a general-purpose subagent. Pass the full brief followed by a `## Review request` section holding only the pinned scope and known context—nothing else from this conversation.

4. **Wait for completion.**
   Do only non-conflicting work while waiting. Do not treat a long review of a large scope as stuck.

5. **Verify and triage before answering.**
   - Verify each finding and concern against the target implementation and surrounding callers.
   - Drop clear false positives and subjective rewrites without concrete payoff; retain evidence-backed defects, security/performance/operational risks, and concrete design simplifications.
   - Preserve defensible priority labels (`[P0]`–`[P3]`) and keep non-blocking `[Impl]` concerns separate unless evidence clearly supports upgrading one into a finding.
   - Preserve explicit Design, Spec, and Standards coverage without letting any axis mask real defects or operational risks.
   - If there are no actionable findings, say so directly along with any material `[Impl]` concerns or residual validation gaps.

## Constraints

- Run at most once per review scope unless the code changed substantially afterward.
- Do not use this as a lint replacement.
- Do not ask the delegated reviewer to edit files.
- If dispatch fails or the reviewer returns incomplete output, report the failure and visible output; never fabricate review results.
