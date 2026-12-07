# Orchestrated Multi-Agent Execution

Execute a complex task using a two-tier agent architecture: an orchestrator agent that plans and coordinates, and worker agents that execute in parallel with git worktree isolation.

## Arguments

The user's prompt after `/orchestrate` is the **task description**. It may include:
- `--effort <level>` — effort for workers: low|medium|high|xhigh|max (default: high)
- `--orchestrator <model>` — orchestrator model (default: fable, 무조건 Fable 5.5 사용)
- `--workers <model>` — worker model (default: opus, 무조건 Opus 5.5 사용)
- `--no-worktree` — skip worktree isolation (for non-code tasks)
- `--max-workers <n>` — cap parallel workers (default: 6)

## Execution Flow

### Phase 1: Orchestrator Launch

Spawn a **single orchestrator agent** using the Agent tool:
- `model`: "fable" (Fable 5.5 고정 — 별도 --orchestrator 지정 없는 한 항상 fable)
- `subagent_type`: 지정하지 않음 (fresh agent). **fork를 쓰면 부모 모델이 상속되어 model 파라미터가 무시되므로 절대 fork 사용 금지.**
- 대화 컨텍스트를 상속받지 못하므로, 오케스트레이터 프롬프트에 작업에 필요한 모든 정보(파일 경로, 현재 상태, 배경 지식 등)를 직접 포함해야 함.

The orchestrator's prompt must instruct it to:

1. **Analyze** the task and current codebase state (git status, relevant files, architecture)
2. **Decompose** the task into independent, parallelizable work items. Each work item needs:
   - A clear, self-contained description with enough context for a fresh agent
   - File paths it will touch (for conflict detection)
   - Dependencies on other work items (if any — minimize these)
   - Expected deliverable (commit, file, analysis report)
3. **Detect conflicts** — if two work items touch the same files, either merge them or sequence them
4. **Output a structured plan** as a JSON array, then spawn worker agents

### Phase 2: Worker Execution

The orchestrator spawns worker agents using the Agent tool:
- `model`: "opus" (Opus 5.5 고정 — 별도 --workers 지정 없는 한 항상 opus)
- `isolation`: "worktree" for code changes (unless --no-worktree)
- Each worker gets a descriptive `name` and `description`
- Independent workers launch **in a single message** (parallel execution)
- Dependent workers launch after their dependencies complete

Each worker's prompt must include:
- The specific task to accomplish
- Full file paths and relevant context
- Clear success criteria
- Instruction to make a single atomic commit with a descriptive message

### Phase 3: Integration

After all workers complete, the orchestrator:

1. Reviews each worker's result (commit hash, changed files, any issues)
2. For worktree-isolated workers: cherry-picks commits to the current branch
   - If conflicts arise: resolve them, preferring the worker's changes but ensuring consistency
   - Run cherry-picks in dependency order
3. Reports a summary: what changed, what succeeded, what failed, what needs manual review

## Orchestrator Prompt Template

When launching the orchestrator, use this structure (adapt the task-specific parts):

```
You are an orchestrator agent. Your job is to plan and coordinate parallel execution of this task:

TASK: {user's task description}

CURRENT STATE:
- Branch: {current branch}
- Recent commits: {git log --oneline -5}

INSTRUCTIONS:
1. Read the relevant code to understand the current architecture
2. Break the task into independent work items that can run in parallel
3. For each work item, spawn a worker agent using the Agent tool with:
   - model: "{worker_model}"
   - isolation: "worktree" (for code changes)
   - A self-contained prompt with ALL context the worker needs (file paths, what to change, why)
   - effort: "{effort_level}"
4. Launch independent workers in a SINGLE message (parallel)
5. After all workers complete, cherry-pick their commits to the current branch
6. Report a final summary

CONSTRAINTS:
- Workers start fresh with NO conversation context — their prompts must be fully self-contained
- Each worker should make exactly ONE atomic commit
- Minimize file overlap between workers to avoid merge conflicts
- If a worker fails, report it but continue with the others
```

## Error Handling

- If a cherry-pick conflicts: attempt resolution, if unclear ask the user
- If a worker fails: report the failure, continue with remaining workers
- If the orchestrator hits context limits: it should prioritize completing in-flight work over starting new items

## Tips for Best Results

- Fable excels at rapid analysis and planning — it reads code fast and produces clean decompositions
- Opus excels at careful, thorough implementation — it handles complex refactors and subtle bugs well
- Worktree isolation prevents workers from stepping on each other's changes
- The more context you put in each worker's prompt, the better — they have zero shared context
- For small tasks (< 3 files), orchestration overhead may not be worth it — just do it directly
