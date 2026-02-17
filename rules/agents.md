# Agent Orchestration (Cursor)

## Available Subagents

Located in `.cursor/agents/`

| Agent | Purpose | When to Use |
|------|---------|-------------|
| planner | Break down work into steps, risks, milestones | Ambiguous requirements, multi-step automation, refactoring plan |
| architect | System/design tradeoffs, interfaces, constraints | Data platform design, pipeline architecture, integration decisions |
| code-reviewer | Quality review: readability, correctness, tests | After implementing changes, before PR |
| security-reviewer | Secrets, permissions, data leakage, supply-chain risk | Before commit/release; handling credentials/PII |
| build-error-resolver | Fix build/test/lint/CI failures | CI failed, dependency issues, toolchain errors |
| refactor-cleaner | Remove dead code, simplify structure | Cleanup after spikes; reduce tech debt |
| doc-updater | Update docs/runbooks/README/ADR | After architecture or behavior changes |

## When to Delegate (Default Rules)

- If the user asks "how should we build this?" → use **planner**
- If the user asks "which architecture/stack is right?" → use **architect**
- If code has just been written/changed → use **code-reviewer**
- If credentials/permissions/PII involved → use **security-reviewer**
- If build/tests fail → use **build-error-resolver**
- If codebase is messy/duplicated → use **refactor-cleaner**
- If behavior/architecture changed → use **doc-updater**

## Parallel Use (Only When Truly Independent)

Use parallel subagents ONLY if tasks are independent and do not require shared decisions.
Examples:
- Security review + code style review can run in parallel
- Architecture decision should NOT run in parallel with implementation planning unless constraints are already fixed

If unsure, run **architect → planner** sequentially.

## Output Contract

When delegating, always return:
- Final decision/recommendation
- Key tradeoffs and risks
- Next concrete steps (checklist)
