# Shepherd wiki

Shepherd runs teams of coding agents (claude, codex, gemini) in parallel, each in its own git worktree, and gives you three ways to drive them. All three talk to the same server, so what you do in one shows up in the others at once.

| Front end | What it is | Page |
|---|---|---|
| **Desktop app (GUI)** | A window with eleven views: overview, runs, agents, tasks, patterns, activity, skills, git, events, models, snapshots | [Desktop app (GUI)](Desktop-app-GUI) |
| **Terminal UI (TUI)** | A Shepherd section inside the terminal, opened with `ctrl+b a` | [Terminal UI (TUI)](Terminal-UI-TUI) |
| **CLI** | `shepherd <command>`, with `--json` on most commands | [CLI reference](CLI-reference) |
| **API** | The JSON socket all of them use | [API reference](API-reference) |

Start with the [Quick start](Quick-start), then read the [Practical examples](Practical-examples).

## The same functions everywhere

Agents, tasks, runs and gates, patterns (teams), the event bus, snapshots, git and skills can be used from the app, the terminal UI and the CLI. A few things differ in how they are done, not in whether they can be done:

- **Dangerous actions ask first.** Deleting a task, a run or a snapshot, restoring a snapshot, removing a worktree, stopping a run and clearing the bus need a second click (app), `Enter` on a confirmation line (terminal UI) or `--confirm` / `--force` (CLI).
- **Nothing starts agents by accident.** `resume`, `reconcile` and the demo never start an agent. Only `spawn`, `run` and `pattern run` do.
- **Nothing is pushed without you.** `git publish` only approves a subtask that is already waiting for your approval.

## More documentation

The repository has longer guides in [`docs/shepherd`](https://github.com/Rivaldito/shepherd/tree/main/docs/shepherd): [getting started](https://github.com/Rivaldito/shepherd/blob/main/docs/shepherd/getting-started.md), [agents, roles and skills](https://github.com/Rivaldito/shepherd/blob/main/docs/shepherd/agents-roles-skills.md), [patterns](https://github.com/Rivaldito/shepherd/blob/main/docs/shepherd/patterns.md), [topics and events](https://github.com/Rivaldito/shepherd/blob/main/docs/shepherd/topics-and-events.md) and [the native app](https://github.com/Rivaldito/shepherd/blob/main/docs/shepherd/native-app.md). The site is [shepherd.rivaldito.com](https://shepherd.rivaldito.com).
