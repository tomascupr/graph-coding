# Graph Coding Protocol

Use this protocol to decide whether a task should run as one line of work or as
a dependency graph.

The goal is not to maximize the number of agents. The goal is to minimize the
critical path while keeping every result reviewable, bounded, and grounded in
evidence.

## 1. Decide whether a graph is justified

Use a graph only when the task contains at least two jobs that can run
independently.

Apply the edge test to every proposed dependency:

> Does the downstream job consume an artifact from the upstream job, require
> its decision, or contend for the same mutable resource?

- If yes, keep the edge.
- If no, remove the edge and run the jobs in parallel when tooling permits.
- If two jobs write the same file, database record, branch, or external object,
  they are not independent unless they are isolated.

Stay single-lane when the task is small, exploratory, tightly sequential, or
requires human approval after every step. A graph adds coordination cost and
does not improve judgment by itself.

## 2. Define success before execution

Write down the goal and the anchors that can prove it was achieved.

Prefer anchors that do not depend on another model's opinion:

- code: tests, typecheck, lint, build, runtime behavior, and the reviewed diff
- research: primary sources, working URLs, publication dates, and quoted data
- data: row counts, constraints, reconciliations, and dry-run output
- external systems: returned IDs plus a read-back of the resulting state
- user intent: explicit requirements, forbidden changes, and approval gates

Never weaken, replace, or remove an anchor to make a run pass.

## 3. Publish a graph spec

Before starting a graph, show a compact plan in this shape:

```yaml
goal: <observable outcome>
anchors: [<checks that prove success>]
budget:
  max_concurrency: 4
  max_nodes: 12
human_gates: [<actions that require approval>]
nodes:
  - id: <unique name>
    job: <one bounded responsibility>
    depends_on: [<node ids, empty if independent>]
    input: <exact artifacts and context>
    output: <exact schema or file>
    write_scope: <files or external objects it may change>
    success: <node-level checks>
merge: <how outputs become one result>
```

Use the smallest graph that covers the task. Default to at most four concurrent
workers and twelve total nodes. Exceed those caps only when the user authorizes
a wider run or provides a different budget.

## 4. Give every node a contract

Each node gets:

1. One job.
2. Only the context and inputs required for that job.
3. A bounded read and write scope.
4. A machine-checkable or tightly structured output.
5. A success check and a failure signal.

Good node outputs look like records, lists with fixed fields, patches, or named
files. Avoid unbounded free-form reports when another node must consume the
result.

Do not pass a worker's hidden reasoning or full conversation to another node.
Pass the artifact, its evidence, and the contract.

## 5. Use the default diamond

For broad work, prefer this shape:

1. **Plan:** define the graph, contracts, anchors, caps, and gates.
2. **Fan out:** run independent workers concurrently.
3. **Reduce:** normalize, count, sort, and deduplicate with deterministic code
   where possible.
4. **Verify:** give each material finding or change to an independent verifier
   with fresh context.
5. **Synthesize:** build one answer from verified artifacts only.
6. **Gate:** pause before destructive, external, expensive, or irreversible
   actions.

The worker that produced an artifact must not be its only verifier. A verifier
receives the artifact, requirements, and anchors, but not the worker's
conversation. If fresh verification is unavailable, say so and rely more
heavily on executable anchors.

## 6. Isolate parallel writes

Read-only jobs may share a workspace. Parallel write jobs must have disjoint
write scopes or isolated workspaces such as separate git worktrees.

- Two nodes that edit the same file need an edge or a single owner.
- Merge parallel changes in a deliberate order.
- Run repository-level validation after the merge, not only inside each worker.
- Preserve user changes and do not clean or rewrite unrelated work.

## 7. Fail closed at fan-in

Every merge must know how many outputs it expected and how many it received.

- Do not silently drop a failed or empty node.
- Retry once only when the failure is plausibly transient.
- If a required node is still missing, stop synthesis or mark the result
  explicitly partial.
- For large fan-ins, merge in layers so the final node receives summaries or
  normalized records instead of an unbounded raw pile.

## 8. Keep human control

Require approval before:

- destructive or irreversible actions
- publishing, deploying, sending, purchasing, or changing external state
- expanding scope or budget beyond the graph spec
- changing requirements or weakening an anchor
- resolving a material product or policy ambiguity by guesswork

An explicit request for the exact action already satisfies its gate; do not ask
twice. Approval applies to the named action only and does not carry forward to
later actions.

## 9. Report the run

End with a concise execution report:

- whether a graph was used and why
- nodes completed versus expected
- anchors run and their actual results
- files or external state changed
- anything partial, unverified, or awaiting a human gate

Never claim success from worker consensus alone. Claim it from the anchors.
