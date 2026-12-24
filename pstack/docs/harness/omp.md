# pstack in omp (pi)

pstack skills are written with Cursor tool and model names. When running in `omp`, map them as follows:

## Tools

| Cursor | omp |
| --- | --- |
| `Task` | `task` |
| `AskQuestion` | Ask in plain text when `ask` is disabled |
| todolist | `todo` |
| Run another pstack skill (`the **name** skill`) | Read `skills/<name>/SKILL.md` in this plugin directory and follow it |

## Subagents and models

`omp`'s `task` tool has no per-call `model` parameter. Models are selected by spawning named agents defined in `agents/*.md`.

| pstack role | omp `task` agent(s) | Configured model |
| --- | --- | --- |
| `interrogate` reviewers (4-way panel) | `interrogate-neon`, `interrogate-astra`, `interrogate-opus`, `interrogate-deepseek` | `antigravity/gemini-4-neon:high`, `openai-codex/gpt-6.3-astra:high`, `anthropic/claude-opus-5-5:high`, `stencil/deepseek/deepseek-v4.1-flash:high` |
| `generalPurpose` | Omit `agent` (uses default `task`) | Inherits parent model |
| `poteto-agent`, `comment-sicko` | Same name | Agent frontmatter |

## Interrogate fan-out in omp

1. Create 4 isolated git worktrees (one per adversary) and copy any uncommitted changes from the scope into each worktree.
2. Spawn `interrogate-neon`, `interrogate-astra`, `interrogate-opus`, and `interrogate-deepseek` in a single `task` call (`tasks[]`) with `effort: "hi"` on each item, passing each its own worktree path, the scope, the restated intent, and the interrogate brief. (Note: `omp` clamps subagent thinking to `task.maxEffort` in `config.yml`, so keep `task.maxEffort: high` or higher.)
3. Verify each reported finding by rerunning its command against the code before keeping it.
4. Clean up the temporary worktrees after verification.
