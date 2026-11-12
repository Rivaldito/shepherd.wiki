# Practical examples

Outputs below were captured from a real Shepherd in an isolated session. Commands that start real agents (`spawn`, `run`, `pattern run`) are shown without output so you do not run them by accident.

## 1. Keep track of work with tasks

```
$ shepherd task new "Add login" --description "A login form" --criteria "tests pass"
created task 1-add-login
.shepherd/tasks/1-add-login

$ shepherd task new "Fix logout" --description "Logout leaves a cookie"
created task 2-fix-logout

$ shepherd task list
ID	STATE	TITLE	ISSUE	PR
1	new	Add login	-	-
2	new	Fix logout	-	-
```

Bring work in from GitHub instead of typing it (needs `gh`):

```bash
shepherd task import 128                    # an issue number in this repo
shepherd task import https://github.com/you/repo/issues/128
```

Put a finished one away, or remove it for good:

```
$ shepherd task archive 2
archived .shepherd/tasks/_archive/2-fix-logout

$ shepherd task delete 2 --archived --confirm
deleted task 2-fix-logout
```

Without `--confirm`, delete refuses and says it cannot be undone. In the app: **Tasks**, then the buttons on a task. In the terminal UI: tab `2`, `a` archive, `D` delete.

## 2. Run a team on a task

```bash
shepherd pattern list                                     # four built in
shepherd pattern new webteam --from orchestrator-worker   # copy one into .shepherd/patterns/
shepherd pattern validate webteam                         # "pattern is valid"
shepherd pattern run webteam --task "Task #1: Add login"  # STARTS REAL AGENTS
shepherd pattern runs                                     # state of the run
shepherd topic tail results                               # what the workers report
shepherd pattern stop <id> --confirm                      # stop it and close its agents
shepherd pattern delete-run <id> --confirm                # remove the record
shepherd pattern clean                                    # forget every finished run
```

Starting the objective with `Task #1:` links the run to the task. In the app: **Patterns**, select a node to edit an agent, then launch from the gallery; **Runs** to follow and stop it. In the terminal UI: tab `4` then tab `3`.

## 3. Let agents talk on the event bus

```
$ shepherd topic create notices --partitions 2
created topic notices (2 partitions)

$ shepherd topic publish notices "hello team" --from me
published message - to notices[0] (offset 0)

$ shepherd topic publish notices "second notice" --from me
published message - to notices[1] (offset 0)

$ shepherd topic tail notices
[2026-11-12T21:48:49Z] notices[0]:#0 from me: hello team
[2026-11-12T21:48:49Z] notices[1]:#0 from me: second notice

$ shepherd topic list
NAME	PARTITIONS	MESSAGES
notices	2	2
```

Replay from an offset with `topic replay notices --partition 0 --from 0`. Clear everything when you are done:

```
$ shepherd bus clean --force
removed 2 bus message(s)
```

In the app: **Events**, **+ Topic** and **Send message**. In the terminal UI: tab `7`, `n` for a topic, `m` for a message, `C` to clear.

## 4. Go back after a bad edit

Snapshots are copies of an agent's worktree. The server takes them when an agent goes idle or finishes; you can take one by hand.

```
$ shepherd snapshot capture coder-1
created snapshot coder-1/1 (manual, 6 file(s), +20 -0)

# ... a bad edit happens ...

$ shepherd snapshot diff coder-1/1
coder-1/1 -> current
M f.txt +1 -0
1 file(s), +1 -0

$ shepherd snapshot restore coder-1/1 --confirm
restored 6 file(s) from coder-1/1
previous state saved as coder-1/2 (pre-restore)
```

The restore saved what was there first, so you can undo the undo. To bring back one file: `snapshot restore coder-1/1 --path f.txt --confirm`. Keep only the newest ones:

```
$ shepherd snapshot prune --agent coder-1 --keep 1
pruned 1 snapshot(s): coder-1/1 (1 kept)
```

In the app: **Snapshots**, **Compare with the worktree now**, **Restore worktree**, **Prune older ones**. In the terminal UI: `t` on an agent.

## 5. Branches and worktrees

```
$ shepherd git branch feat/login
created branch feat/login

$ shepherd git worktree add ../wt-login --branch feat/login-ui
worktree /path/to/wt-login on feat/login-ui

$ shepherd git status
BRANCH          STATUS      SYNC        AGENT  PR  PATH
master          dirty (2)   up to date  -      —   /path/to/repo
feat/login-ui   clean       up to date  -      —   /path/to/wt-login

$ shepherd git worktree remove ../wt-login
removed worktree ../wt-login
```

Removing refuses the main checkout, a worktree with uncommitted changes, and one a live agent works in. Publishing a branch is a separate, deliberate step: `shepherd git publish <branch>` only works on a subtask that is waiting for your approval.

## 6. Review and approve an agent's work

```bash
shepherd run 1                              # the task workflow: plan, code, review, checks (REAL AGENTS)
shepherd approve 1 plan                     # let the plan go ahead
shepherd reject 1 2 --reason "missing tests"
shepherd approve 1 2                        # approving a subtask pushes it and opens the PR
shepherd cancel 1                           # or stop it: closes the task's agents, keeps committed work
```

In the app: **Runs**, the gate strip has **Approve** and **Reject** with a reason box. In the terminal UI: tab `3`, `a` and `d`.

## 7. Skills

```
$ shepherd skills create my-skill --description "Notes for my project"
created skill my-skill: ~/.config/shepherd/skills/my-skill/SKILL.md

$ shepherd skills global my-skill
skill my-skill is now global

$ shepherd skills global my-skill --off
skill my-skill is no longer global
```

For one agent only, and applied the next time it starts:

```bash
shepherd skills agent coder-1 my-skill off       # turn it off for this agent
shepherd skills agent coder-1 my-skill default   # back to what the role gives
```

In the app: the **Skills** card of an agent. In the terminal UI: tab `5`, `c` for by agent, `Space` and `r`.

## 8. Link an agent to a task, and recover after a restart

```bash
shepherd assign coder-1 1        # coder-1 now works on task 1
shepherd assign coder-1 none     # detach
shepherd resume                  # after a server restart: mark the agents it left behind (starts nothing)
shepherd reconcile               # check the agents against their terminals now
```

```
$ shepherd resume
resumed 0 agent(s)
```

## 9. Script it

Every command takes `--json`, and everything is available on a socket. See the [API reference](API-reference).

```bash
shepherd task list --json
shepherd topic tail notices --json
```

```python
print(call(SOCK, "shepherd.call", {"op": "publish", "args": {"topic": "notices", "content": "build done", "from": "ci"}}))
```

## The same job in the three front ends

| Job | App | Terminal UI | CLI |
|---|---|---|---|
| Make a task | Tasks, new | tab `2`, `n` | `task new` |
| Cancel a run | Runs, cancel | tab `3`, `c` | `cancel <task>` |
| Delete one pattern run | Runs, delete | tab `7`, `2`, `D` | `pattern delete-run` |
| New topic and message | Events, + Topic, Send message | tab `7`, `n`, `m` | `topic create`, `topic publish` |
| Compare a snapshot with now | Snapshots, Compare | `t` on an agent, `d` | `snapshot diff <id>` |
| New worktree | Git, + Worktree | tab `6`, `w` | `git worktree add` |
| Skill off for one agent | Agents, Skills card | tab `5`, `c`, `Space` | `skills agent ... off` |
| Link an agent to a task | Agents | tab `1`, `l` | `assign` |
