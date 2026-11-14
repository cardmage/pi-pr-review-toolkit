---
# Derived from anthropics/claude-plugins-official plugins/pr-review-toolkit/commands/review-pr.md @30202c7 (Apache-2.0).
# Modified for Pi (pi-subagents): rewritten for the pi-subagents `subagent` tool and this package's six agents. See NOTICE.
description: "Comprehensive PR review using specialized agents"
argument-hint: "[review-aspects] [parallel] [scope]"
---

# Comprehensive PR Review

Run a comprehensive pull request review using this package's specialized review agents, each focusing on a different aspect of code quality. Running this command is the user's request to launch those agents as subagents.

**Review Aspects (optional):** "$ARGUMENTS"

## Review Workflow:

1. **Determine Review Scope**
   - Check git status to identify changed files
   - Parse arguments to see if user requested specific review aspects
   - Default: Run all applicable reviews
   - Anything else in the arguments is the review scope: a commit range such as `main..HEAD`, a base ref, a PR number, or paths
   - Without a scope, review the working-tree changes. If there are none, review the current branch's PR when `gh pr view` finds one. If there is nothing to review, say so and ask for a scope instead of launching agents

2. **Available Review Aspects:**

   - **comments** - Analyze code comment accuracy and maintainability
   - **tests** - Review test coverage quality and completeness
   - **errors** - Check error handling for silent failures
   - **types** - Analyze type design and invariants (if new types added)
   - **code** - General code review for project guidelines
   - **simplify** - Simplify code for clarity and maintainability (edits files)
   - **all** - Run all applicable reviews (default)

   `parallel` is a modifier, not an aspect: it runs the reviewers at the same time.

3. **Identify Changed Files**
   - Run `git diff --name-only` and `git diff --cached --name-only` to see modified files
   - Check if PR already exists: `gh pr view`
   - Identify file types and what reviews apply

4. **Determine Applicable Reviews**

   Each aspect maps to one agent of this package:

   | Aspect | Agent | Applies |
   |---|---|---|
   | code | `code-reviewer` | Always (general quality) |
   | tests | `pr-test-analyzer` | If test files changed |
   | comments | `comment-analyzer` | If comments/docs added |
   | errors | `silent-failure-hunter` | If error handling changed |
   | types | `type-design-analyzer` | If types added/modified |
   | simplify | `code-simplifier` | Only when the user names `simplify` |

   - If the user named aspects, run exactly those agents.
   - With `all` or no arguments, run the applicable agents among the five read-only reviewers. Do not run `code-simplifier`: it edits files. Suggest `/review-pr simplify` in the action plan when the review passes.

5. **Launch Review Agents**

   Launch the agents with the pi-subagents `subagent` tool, by the exact names above. If only `subagents_enable` is available, call it first.

   Use only these six agents. pi-subagents has its own review features: the builtin `reviewer` agent, the `/parallel-review` and `/review-loop` prompts, the `review` named workflow (`subagent({ workflow: "review" })`), and the review recipes in its skill. They are separate from this command. Do not run or follow them here, including when the arguments contain `parallel`, and do not add other agents or review angles.

   Each agent starts in a fresh context. State the review scope in every task: the changed files and how to see the diff (for example `git diff`, `git diff --cached`, a base ref, or the PR number).

   **Sequential approach** (default, one at a time):
   - `subagent({ agent: "<name>", task: "<brief>" })`, and launch the next agent only after the result has arrived
   - Easier to understand and act on
   - Each report is complete before next
   - Good for interactive review

   **Parallel approach** (when the arguments contain `parallel`):
   - One call: `subagent({ workflow: "parallel", args: { tasks: [{ agent: "<name>", task: "<brief>" }] } })`, with one task per reviewer
   - If the `subagent` tool description gives a different form for parallel runs, use that form with the same agents
   - Faster for comprehensive review
   - Results come back together

   **code-simplifier** edits files. Never put it in a parallel batch. When the user asked for `simplify` together with other aspects, run it alone after the reviewers have finished.

6. **Aggregate Results**

   Work from the full reports. A result can arrive as a truncated preview with the path of the agent's output artifact. Read each full report from that path before summarizing.

   After agents complete, summarize:
   - **Critical Issues** (must fix before merge)
   - **Important Issues** (should fix)
   - **Suggestions** (nice to have)
   - **Positive Observations** (what's good)

7. **Provide Action Plan**

   Organize findings in this format. Do not use P0/P1/P2 labels or a merge verdict, and do not apply fixes yourself:
   ```markdown
   # PR Review Summary

   ## Critical Issues (X found)
   - [agent-name]: Issue description [file:line]

   ## Important Issues (X found)
   - [agent-name]: Issue description [file:line]

   ## Suggestions (X found)
   - [agent-name]: Suggestion [file:line]

   ## Strengths
   - What's well-done in this PR

   ## Recommended Action
   1. Fix critical issues first
   2. Address important issues
   3. Consider suggestions
   4. Re-run review after fixes
   ```

## Usage Examples:

**Full review (default):**
```
/review-pr
```

**Specific aspects:**
```
/review-pr tests errors
# Reviews only test coverage and error handling

/review-pr comments
# Reviews only code comments

/review-pr simplify
# Simplifies code after passing review
```

**Parallel review:**
```
/review-pr all parallel
# Launches all applicable reviewers in parallel
```

**Explicit scope:**
```
/review-pr code errors main..HEAD
# Reviews the commits on this branch instead of the working tree
```

## Agent Descriptions:

**comment-analyzer**:
- Verifies comment accuracy vs code
- Identifies comment rot
- Checks documentation completeness

**pr-test-analyzer**:
- Reviews behavioral test coverage
- Identifies critical gaps
- Evaluates test quality

**silent-failure-hunter**:
- Finds silent failures
- Reviews catch blocks
- Checks error logging

**type-design-analyzer**:
- Analyzes type encapsulation
- Reviews invariant expression
- Rates type design quality

**code-reviewer**:
- Checks AGENTS.md/CLAUDE.md compliance
- Detects bugs and issues
- Reviews general code quality

**code-simplifier**:
- Simplifies complex code
- Improves clarity and readability
- Applies project standards
- Preserves functionality

## Tips:

- **Run early**: Before creating PR, not after
- **Focus on changes**: Agents analyze git diff by default
- **Address critical first**: Fix high-priority issues before lower priority
- **Re-run after fixes**: Verify issues are resolved
- **Use specific reviews**: Target specific aspects when you know the concern

## Workflow Integration:

**Before committing:**
```
1. Write code
2. Run: /review-pr code errors
3. Fix any critical issues
4. Commit
```

**Before creating PR:**
```
1. Stage all changes
2. Run: /review-pr all
3. Address all critical and important issues
4. Run specific reviews again to verify
5. Create PR
```

**After PR feedback:**
```
1. Make requested changes
2. Run targeted reviews based on feedback
3. Verify issues are resolved
4. Push updates
```

## Notes:

- Agents run autonomously and return detailed reports
- Each agent focuses on its specialty for deep analysis
- Results are actionable with specific file:line references
- The five reviewers are read-only; only code-simplifier edits files
- Agent models come from the user's pi-subagents settings (`subagents.agentOverrides`)
- All agents available in the `/subagents` list
