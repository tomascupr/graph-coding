# Claude Code adapter

@AGENTS.md

The imported Graph Coding Protocol is the source of truth. This file only maps
it to Claude Code.

- Treat `graph` and `workflow` as user intent, not as magic words. Build and
  show the explicit graph spec before dispatching subagents.
- Keep the main session responsible for planning, coordination, deterministic
  reduction, final synthesis, and human gates.
- When the edge test finds independent nodes and subagent tools are available,
  dispatch those nodes concurrently.
- Put the full node contract in every subagent prompt: job, inputs, allowed
  scope, output shape, anchors, and failure signal.
- Give verification nodes fresh context. Pass the artifact and its contract,
  not the producing agent's conversation.
- Use isolated worktrees for parallel writers unless their file scopes are
  provably disjoint.
- Count expected and returned node outputs before synthesis. Never hide a
  missing subagent result.
- If subagents or isolation are unavailable, preserve the same dependency plan,
  execute it safely in the available mode, and disclose that it was not
  parallel.
- Do not let a subagent publish, deploy, send, delete, expand budget, or weaken
  an anchor. Those decisions stay in the main session behind the human gate.
