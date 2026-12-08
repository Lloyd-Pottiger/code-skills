# Artifact DAG Patterns

Read only the pattern matching the current task. Adapt node count and review angles to the actual boundaries and risks; do not fill capacity for its own sake.

## Deep Or Large-Scope Review

Pin one review scope from the user request (a feature, module, file set, or change range) plus requirements or design docs. Fan out read-only reviewers by distinct risk surface, for example:

```text
pin review scope -> trace affected responsibilities
    |-- design simplicity and architecture
    |-- correctness and requirements
    |-- performance, concurrency, and failure modes
    `-- tests, rollout, and operational risk
                 |
          main-agent triage
                 |
      optional holistic re-review
```

Give every reviewer the pinned scope, the complete affected implementation, and requirements, with distinct review angles—using the scope to understand what the code does while evaluating the end-to-end design. Let the main agent deduplicate findings, verify evidence, and drop false positives. Pick angles from actual risks rather than a fixed reviewer count; if fixes alter the target, version the artifact and re-review affected areas.

## Parallel Writers

Stabilize the design, interface contracts, and base commit before creating worktrees:

```text
accepted design + base SHA
       |-- writer A worktree --|
       |-- writer B worktree --|--> inspect commits --> integrate --> verify
       `-- writer C worktree --|
```

Split by independently testable responsibility. Distinct files are insufficient when writers change opposite sides of the same interface or share an unstated invariant. For each writer, record base SHA, branch, absolute worktree, responsibility, writable scope, read-only dependencies, preserved interfaces, verification, and expected commit.

Inspect and accept each branch before integration. Integrate in declared dependency order. Run integrated tests even when every branch passed independently.

## Mixed Read/Write Pipeline

Use explicit gates between phases:

```text
parallel exploration
         |
    design synthesis
         |
parallel worktree writers
         |
 per-slice review and fixes (when warranted)
         |
      integration
         |
 holistic review and fixes (when warranted)
         |
 terminal verification
```

Exploration outputs are evidence, not automatically design decisions. The design node or main agent must resolve conflicts and publish one accepted design artifact before writers start. Choose per-slice review for local risks or holistic review for cross-slice behavior and integration risks; use both only when distinct risks warrant separate reviews. Modifications invalidate only the descendants whose inputs changed.

## General Dependency DAG

For arbitrary dependent subtasks, keep a small node ledger and schedule waves rather than forcing the entire task into serial or parallel mode:

```text
repeat until terminal artifact accepted:
    validate completed outputs
    version changed artifacts and invalidate stale descendants
    compute nodes whose dependencies and inputs are ready
    dispatch independent ready nodes up to capacity
    perform only non-conflicting local work
    wait for the next completion
```

Prefer critical-path nodes when capacity is constrained. A failed or blocked node blocks only its descendants; continue independent branches when useful. Replan the DAG when new evidence changes task boundaries, but preserve accepted artifacts that remain valid.
