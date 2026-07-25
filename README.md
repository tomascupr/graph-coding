# Graph Coding

*A two-file protocol for turning coding agents from a queue into a dependency
graph.*

> If two jobs do not exchange data or compete for the same mutable resource,
> they should not wait for each other.

Most agent instructions describe a list: do A, then B, then C. That is a valid
graph, but usually the slowest and most fragile one possible.

Graph Coding teaches the agent to expose the real dependencies, run independent
work concurrently, verify results in fresh contexts, and stop at human gates.
It is deliberately boring infrastructure: no framework, no SDK, and no
orchestration server. Copy two Markdown files into a repository.

```mermaid
flowchart LR
    P["Plan + anchors"] --> A["Worker A"]
    P --> B["Worker B"]
    P --> C["Worker C"]
    A --> R["Deterministic reduce"]
    B --> R
    C --> R
    R --> V["Fresh verification"]
    V --> S["Synthesis"]
    S --> H{"Human gate"}
```

## What you get

- **An edge test:** a concrete way to distinguish real dependencies from
  accidental sequencing.
- **Typed nodes:** every worker has one job, bounded context, a write scope, a
  defined output, and a success check.
- **A safe default graph:** plan, fan out, reduce, verify, synthesize, gate.
- **Fresh verification:** the author of a result is never its only reviewer.
- **Failure accounting:** merges count expected and returned outputs instead of
  hiding dead workers.
- **Cost control:** conservative concurrency and node caps by default.
- **Human control:** publishing, deployment, destructive work, and scope
  expansion remain explicit approvals.

## Install in 60 seconds

From the root of the project where you use your coding agent:

```bash
for file in AGENTS.md CLAUDE.md; do
  if [ -e "$file" ]; then
    printf 'skip %s (already exists)\n' "$file"
  else
    curl -fsSLO \
      "https://raw.githubusercontent.com/tomascupr/graph-coding/main/$file"
  fi
done
```

If the destination already has either file, merge the Graph Coding sections
into it. Do not overwrite project-specific instructions.

- Agents that read `AGENTS.md` use the core protocol directly.
- Claude Code loads `CLAUDE.md`, which imports `AGENTS.md` and adds a thin
  Claude-specific adapter.

Then ask for the work normally. For a first run, make the scope and the safety
boundary obvious:

```text
Audit every API route for missing authorization checks.
Use the graph protocol. Read only.
Cap the first run at 4 route files and 12 total nodes.
Every finding needs the file, line, violated rule, and executable evidence.
Report how many nodes were expected and how many returned.
```

The agent should show the graph before it runs. You should see independent route
checks fan out, structured findings merge, and a fresh verifier challenge each
finding before the final report.

## The one test that matters

For every arrow between two jobs, ask:

> Does the second job consume an artifact from the first, require its decision,
> or touch the same mutable resource?

If the answer is no, the arrow is probably fake. Remove it.

```mermaid
flowchart TB
    Q{"Does B need A's output or resource?"}
    Q -- "Yes" --> E["Keep the edge: A → B"]
    Q -- "No" --> F["Remove the edge: A ∥ B"]
```

This does not mean "parallelize everything." Shared files, rate-limited APIs,
human decisions, and genuine data dependencies are edges too.

## Graph or no graph?

| Use a graph when | Stay single-lane when |
| --- | --- |
| Jobs are genuinely independent | The task is one bounded change |
| Breadth is the bottleneck | Judgment or exploration is the bottleneck |
| Work spans many files or sources | Each step needs the last result |
| Outputs can use a stable schema | The output shape is still being discovered |
| Workers can be isolated | You want to steer every step |

A graph buys width, not wisdom. If you cannot find two jobs that pass the edge
test, do not build one.

## The default diamond

The protocol uses one reusable pattern:

1. **Plan** the observable goal, anchors, graph, caps, and approval gates.
2. **Fan out** independent work with one bounded contract per worker.
3. **Reduce** with code where possible: count, normalize, sort, and deduplicate.
4. **Verify** material outputs in fresh contexts against real evidence.
5. **Synthesize** only from artifacts that survived verification.
6. **Gate** external, destructive, expensive, or irreversible actions.

The important detail is the middle. Asking a worker whether its own result is
good is not independent verification. A verifier should see the artifact and
the requirements, not the worker's conversation.

## A node is a contract

Every node should be replaceable without redesigning the graph:

```yaml
id: inspect-route
job: determine whether one route enforces the repository's authorization rule
depends_on: []
input:
  route_file: src/routes/account.ts
  policy_file: docs/security/auth.md
output:
  status: pass | fail | uncertain
  evidence:
    file: <path>
    line: <number>
    rule: <policy section>
write_scope: []
success:
  - route and policy were both read
  - every fail result includes executable or line-level evidence
```

Free-form prose is fine for a person. It is a weak interface between nodes. A
fixed output shape makes results easy to validate, deduplicate, and merge.

## Example graph spec

This is what an agent should propose before a multi-agent run:

```yaml
goal: identify API routes that do not enforce the documented authorization rule
anchors:
  - docs/security/auth.md
  - existing authorization tests
budget:
  max_concurrency: 4
  max_nodes: 12
  max_route_files: 4
human_gates:
  - no code changes without approval
nodes:
  - id: inventory
    job: list in-scope route files
    depends_on: []
    output: sorted file list
  - id: inspect-*
    job: inspect one route against the policy
    depends_on: [inventory]
    output: structured finding
  - id: verify-*
    job: try to disprove one failing finding in fresh context
    depends_on: [inspect-*]
    output: keep | drop | uncertain plus evidence
merge: deduplicate surviving findings and report returned/expected node counts
```

Notice what is absent: agents chatting with each other, one giant shared
context, and a final model guessing whether the run was complete.

## Safety properties

Graph Coding is intentionally strict about the failure modes that polished
demos tend to hide:

- **Shared writes:** parallel writers use disjoint scopes or isolated
  worktrees. Same-file edits are serialized.
- **Silent failures:** fan-in checks expected versus returned outputs.
- **Context overflow:** large merges happen in layers, not as one raw dump.
- **Self-approval:** independent verifiers get fresh contexts.
- **Circular confidence:** executable tests and primary sources outrank agent
  agreement.
- **Runaway cost:** the default is four concurrent workers and twelve total
  nodes.
- **Unauthorized action:** deployment, publication, destructive changes, and
  scope expansion stop at a human gate.

## Why both files?

`AGENTS.md` holds the provider-neutral protocol so it can live with the code and
be scoped by the repository hierarchy.

`CLAUDE.md` imports that file with `@AGENTS.md` and contains only the Claude Code
adapter. One protocol stays authoritative, so the two instruction files do not
drift.

## Good first graphs

Start with bounded, read-heavy work:

- audit every route, migration, or configuration file against one rule
- review independent files and merge only evidence-backed findings
- inventory a large refactor before changing code
- compare several primary sources and verify each material claim
- triage independent test failures before choosing a fix order

Avoid using your first graph for a production deployment, an open-ended rewrite,
or a fleet of agents editing the same subsystem.

## What this is not

- It is not a promise that more agents produce a better answer.
- It is not a replacement for tests, review, observability, or product judgment.
- It is not tied to a hidden trigger word or proprietary orchestration feature.
- It is not a reason to graph a task whose correct shape is a simple line.

## Origin

This repository was prompted by
[Anatoli Kopadze's graph engineering explainer](https://x.com/AnatoliKopadze/status/2080668775796314331)
and the current conversation around agent graphs. The underlying ideas are older
and durable: dependency graphs, critical paths, map-reduce, typed interfaces,
isolation, independent verification, and fail-closed systems.

The contribution here is packaging those ideas as two files a coding agent can
actually follow.

## Contribute

The most useful contribution is a measured example:

1. Show the original sequential workflow.
2. Show the dependency graph after the edge test.
3. Report critical-path time, node count, cost, and failures.
4. Include the anchors that determined whether the result was correct.

If Graph Coding turns a long queue into a smaller, safer graph, share the
before-and-after. That evidence is how this protocol should evolve.
