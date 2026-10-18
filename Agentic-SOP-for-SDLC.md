Welcome to the agentic-sop wiki!
# [Agentic SOP](https://imhttran.github.io/sde/)

SOP is a local-first orchestrator that runs a software development lifecycle with AI agents. Agents write the plans, code, tests and reviews. SOP decides what's allowed to happen next.

> Agents do the work. SOP controls the process.

A coding agent is good at reading requirements and writing code. It's a bad place to keep workflow state, because it can't be trusted to grade its own output. SOP splits the two jobs. The model produces content, and a deterministic, model-free orchestrator owns scheduling, state transitions, retry limits, failure classification and merge eligibility.

## How it works

You give SOP a plan (a PRD or `PLAN-*.md`). `sop run` turns it into a task graph stored in SQLite and drives each task through the same lifecycle.

```text
PLAN → SELECT TASK → PRECHECK → EXECUTE → VALIDATE → REVIEW → JEV / QUALITY → HUMAN APPROVAL → COMPLETE
```

Validation runs real commands (build, tests, acceptance checks) and its result is evidence, not a model's opinion. Review and OpenJEV add quality signals on top. Fix loops and retries are bounded, and when they run out the task stops at a human gate instead of looping forever. Approvals stay explicit wherever policy requires them.

State lives in `.agent-sdlc/` inside your project, never in Markdown, so a run can be stopped and resumed with the same command.

## Ground rules

```text
SOP owns orchestration and lifecycle state.
Agents perform bounded work.
Models are replaceable reasoning engines.
Validation provides deterministic evidence.
Review and OpenJEV provide additional quality signals.
Human approval remains explicit where policy requires it.
```

SOP isn't an unrestricted autonomous coding agent. It's provider neutral and runs fully local if you want. Tasks are routed by size (SMALL, MEDIUM, LARGE), and the smallest class runs on a local model (Ollama, llama.cpp, MLX) and only falls back to a cloud model when the local runtime can't serve it.

## Quick start

You need Go, Git, and either a local model runtime or an agent CLI such as Claude Code. SQLite comes with the Go driver.

```bash
git clone https://github.com/imhttran/agentic-sop.git
cd agentic-sop
./install.sh            # Windows: .\install.ps1
sop version
```

Then from the project you want SOP to manage:

```bash
cd ~/workspace/my-project
sop run docs/plans/PLAN-My-Feature.md
```

A new plan won't start on `main` in your primary checkout. `sop run` prints the `git worktree add` command to run instead, so plan work always happens on its own branch.

Other commands you'll use often:

```bash
sop status              # where the task graph stands
sop approvals           # pending human gates
sop task TASK-ID        # one task's state and evidence
sop prompt --capability review "Review internal/provider"   # ad-hoc work, same governance
sop controller serve    # local dashboard
```

## Agent skills

`./install.sh --skills claude` (or `--skills zed`, or `--all`) installs the `/sop*` commands for your agent. `/sop-end-to-end` takes a plan through `sop run` and reports back, and SOP still owns routing, validation and approvals for every command.

## Where to read more

The repository docs are the source of truth. This wiki points into them.

| Topic | Doc |
| --- | --- |
| Requirements and principles | [PRD](https://github.com/imhttran/agentic-sop/blob/main/docs/PRD.md) |
| Who owns what | [SOP boundary](https://github.com/imhttran/agentic-sop/blob/main/docs/architecture/SOP-BOUNDARY.md) |
| Architecture | [Overview](https://github.com/imhttran/agentic-sop/blob/main/docs/architecture/OVERVIEW.md) |
| Lifecycle | [Workflow](https://github.com/imhttran/agentic-sop/blob/main/docs/specs/WORKFLOW.md), [task lifecycle](https://github.com/imhttran/agentic-sop/blob/main/docs/specs/TASK-LIFECYCLE.md), [execution](https://github.com/imhttran/agentic-sop/blob/main/docs/specs/EXECUTION.md) |
| Models and providers | [Model routing](https://github.com/imhttran/agentic-sop/blob/main/docs/specs/MODEL-ROUTING.md), [agent provider](https://github.com/imhttran/agentic-sop/blob/main/docs/specs/AGENT-PROVIDER.md), [setup with Claude](https://github.com/imhttran/agentic-sop/blob/main/docs/guides/HOW-TO-SETUP-WITH-CLAUDE.md) |
| Using it | [Getting started](https://github.com/imhttran/agentic-sop/blob/main/docs/guides/GETTING-STARTED.md), [project setup](https://github.com/imhttran/agentic-sop/blob/main/docs/guides/PROJECT-SETUP.md), [CLI](https://github.com/imhttran/agentic-sop/blob/main/docs/reference/CLI.md), [configuration](https://github.com/imhttran/agentic-sop/blob/main/docs/reference/CONFIGURATION.md) |
| Status | [Project status](https://github.com/imhttran/agentic-sop/blob/main/docs/reference/PROJECT-STATUS.md), [backlog](https://github.com/imhttran/agentic-sop/blob/main/docs/plans/BACKLOG.md) |
| Everything else | [Docs index](https://github.com/imhttran/agentic-sop/blob/main/docs/README.md) |

Licensed under Apache 2.0.
