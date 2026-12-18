# AGENTS.md

## Git workflow

Use the primary `main` checkout. Check path, branch, HEAD, index and
worktree before Git changes. Report an unexpected branch and preserve all
edits. Branch or worktree creation and switching, commits and pushes require
explicit approval. After Git operations, report the branch, remaining edits
and synchronization with GitHub.

## Ecosystem development preflight

Before substantial development, even within this checkout, follow the
[Gfactory task preflight](../gfactory/docs/task-preflight.md) and
[agent overview](../gfactory/docs/agent-overview.md). Use the Codex hook's context
when available or run `node ../gfactory/tools/reuse-preflight.cjs "task description"`
from this root. Before editing, record the prior research and maintained
implementation checked, the reuse decision, compatible downstream callers,
and a bounded check through the normal entry point. Read the applicable
`AGENTS.md` before editing each affected repository. Keep simple local tasks
local. Discovery does not expand edit authorization.
