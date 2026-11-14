# Changelog

## 0.1.0 - Unreleased

First release.

- Six review agents from Claude Code's pr-review-toolkit (upstream commit `30202c7`), adapted for pi-subagents: `code-reviewer`, `silent-failure-hunter`, `pr-test-analyzer`, `comment-analyzer`, `type-design-analyzer`, `code-simplifier`.
- `/review-pr` prompt template: the upstream `/review-pr` command rewritten for Pi and the pi-subagents `subagent` tool.
- Patches P1-P6 (see NOTICE): AGENTS.md support, read-only reviewers, project-neutral error-handling and style rules, scope taken from the task, `/review-pr` adapted to pi-subagents.
- `/review-pr` stays separate from pi-subagents' own review features (`/parallel-review`, `/review-loop`, the `review` named workflow, the builtin `reviewer`). It uses only this package's six agents, and `parallel` runs the reviewers through pi-subagents' `parallel` workflow.
- `code-simplifier` runs only when `simplify` is named, never as part of `all`, and never in a parallel batch.
- `/review-pr` accepts a review scope in its arguments (commit range, base ref, PR number, or paths), for example `/review-pr all parallel main..HEAD`, and summarizes from the agents' full reports.
- Korean README in `README.ko.md`.
- No model pinned in frontmatter. Set models with `subagents.agentOverrides`.
- Requires the unscoped npm package `pi-subagents` (nicobailon/pi-subagents) 0.84.0 or later. Checked with pi-subagents 0.84.0 and 0.88.1 and pi-coding-agent 1.5.2: agent discovery reports no diagnostics, and no agent, prompt, or command names collide. `/review-pr all parallel` was run end to end with pi-subagents 0.88.1.
