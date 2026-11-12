# CLI reference

`shepherd <command> [--json]`. `--json` prints the raw answer and is what scripts should use. `--session <name>` talks to a named session instead of the default. `shepherd --help` lists everything below, and `shepherd snapshot --help` has the snapshot options.

Commands that destroy something ask for `--confirm` or `--force`. An unknown agent or task answers `shepherd: unknown agent "x"` with exit code 1.

## Agents

| Command | What it does |
|---|---|
| `agents` | List agents |
| `spawn <role> <task...> [--task-id <id>] [--vendor <name>] [--model <name>] [--mcp-url <url>]` | Start an agent (this is real) |
| `attach [agent-or-pane] [--takeover]` | Open an agent's terminal |
| `focus <agent>` | Focus an agent's pane |
| `kill <agent>` | Close an agent |
| `clean [<agent>...] [--workspace <name>]` | Remove finished or killed agents |
| `assign <agent> <task-id\|none>` | Link an agent to a task, or detach it |
| `resume` | Mark the agents a server restart left behind. Starts nothing |
| `reconcile` | Check the agents against their terminals now |

## Tasks and runs

| Command | What it does |
|---|---|
| `task new <title> [--description <text>] [--criteria <text>]... [--id <n>]` | Create a task in `.shepherd/tasks/` |
| `task list [--archived]`, `task show <id> [section]`, `task path <id>` | Read tasks |
| `task plan <id> [--save]` | Have the planner split a task into subtasks |
| `task edit <id> [section]` | Edit in your editor |
| `task archive <id>` | Hide a task (keeps it) |
| `task delete <id> [--archived] --confirm` | Remove a task's folder for good |
| `task import <issue-number-or-url>` | Create a task from a GitHub issue (needs `gh`) |
| `run <task-id> [--mcp-url <url>] [--auto-push] [--wait]` | Start the task workflow: plan, code, review, checks |
| `runs list` | The workflow's runs |
| `cancel <task-id>` | Stop a task's run: closes its agents, marks it cancelled; committed work stays on its branches |
| `approve <task-id> plan\|<subtask>` | Approve a gate |
| `reject <task-id> plan\|<subtask> [--reason <text>]` | Reject a gate |

## Patterns (teams)

| Command | What it does |
|---|---|
| `pattern list`, `show <name>`, `edit <name>`, `delete <name>` | Manage patterns |
| `pattern new <name> --from <template\|name> [--global]` | Copy a template or a pattern |
| `pattern validate <name\|--file path>` | Check it before running |
| `pattern run <name> [--task <task>] [--worktree <path>] [--confirm-over-limit]` | Start a run (starts real agents) |
| `pattern runs`, `pause <id>`, `resume <id>`, `stop <id> [--confirm]` | Watch and control runs |
| `pattern clean` | Forget finished runs |
| `pattern delete-run <id> [--confirm]` | Remove one run (an active one is stopped first, which needs `--confirm`) |

## Event bus

| Command | What it does |
|---|---|
| `topic list`, `topic groups [topic]` | Topics and their consumer groups |
| `topic create <name> [--partitions <n>]` | Create a topic |
| `topic publish <topic> <content> [--key <key>] [--partition <p>] [--from <from>]` | Publish a message |
| `topic tail <topic> [--partition <p>] [--limit <n>]` | Follow a topic |
| `topic replay <topic> [--partition <p>] [--from <offset>] [--limit <n>]` | Read from an offset |
| `bus clean [--force]` | Delete every message of the bus |

## Snapshots

| Command | What it does |
|---|---|
| `snapshot capture <agent> [--reason ...]` | Take one now |
| `snapshot list [--agent <agent>] [--all]`, `show <id> [--full]` | Read them |
| `snapshot diff <id> [<id>] [--full]` | Against the previous, a second one, or the current worktree |
| `snapshot restore <id> [--path <file>]... [--confirm] [--delete-extra]` | Put it back (saves `pre-restore` first) |
| `snapshot delete <id>` | Delete one |
| `snapshot prune [--agent <agent>] [--keep <n>]` | Keep the newest ones |

Ids look like `<agent>/<n>`. Add `--no-server` to run without a server.

## Git

| Command | What it does |
|---|---|
| `git status` | Worktrees, their state and agents |
| `git branch <name> [--base <ref>]` | Create a branch without switching to it |
| `git worktree add <path> --branch <name>` | Add a worktree (the branch is created if it does not exist) |
| `git worktree remove <path>` | Remove one; refuses the main checkout, a dirty worktree and one a live agent works in |
| `git publish <branch>` | Push and open the PR of a subtask that waits for your approval; refuses a branch with no gate waiting |

## Skills, roles, config

| Command | What it does |
|---|---|
| `skills list` | The catalog |
| `skills create <name> [--description <text>] [--repo] [--global]` | New skill (for you, or for the project with `--repo`) |
| `skills delete <name>` | A built-in skill cannot be deleted |
| `skills global <name> [--off]` | Send a skill to every agent, or stop |
| `skills agent <agent> <skill> on\|off\|default` | Change one agent's skills; applies at its next start |
| `roles list`, `vendors list` | Roles and vendors |
| `config path`, `config validate`, `config enable` | The config file |
| `mcp serve [port]` | Serve the MCP tools |

See [Practical examples](Practical-examples) for these in use.
