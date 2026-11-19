# claude-orchestrate

Claude Code slash command for orchestrated multi-agent execution.

Decomposes a complex task into parallel work items, runs them in isolated git worktrees, and integrates the results.

## Architecture

```
User ─► Orchestrator (Fable, planning) ─► Workers (Opus, parallel) ─► Cherry-pick & Report
```

- **Orchestrator** reads the codebase, breaks the task into independent items, detects file conflicts
- **Workers** execute in git worktree isolation, each making one atomic commit
- **Integration** cherry-picks commits in dependency order, resolves conflicts

## Install

Copy `orchestrate.md` to your Claude Code commands directory:

```bash
# Global (all projects)
cp orchestrate.md ~/.claude/commands/

# Per-project
cp orchestrate.md <project>/.claude/commands/
```

## Usage

```
/orchestrate <task description>
```

### Options

| Flag | Default | Description |
|------|---------|-------------|
| `--effort <level>` | high | Worker effort: low\|medium\|high\|xhigh\|max |
| `--orchestrator <model>` | fable | Orchestrator model |
| `--workers <model>` | opus | Worker model |
| `--no-worktree` | off | Skip worktree isolation (non-code tasks) |
| `--max-workers <n>` | 6 | Max parallel workers |

### Example

```
/orchestrate Add unit tests for all API endpoints --workers opus --effort high
```

## When to use

- Large refactors spanning many files
- Adding tests across multiple modules
- Parallel code review dimensions (bugs, perf, security)
- Multi-file feature implementation with clear boundaries

For small tasks (< 3 files), direct execution is faster than orchestration overhead.
