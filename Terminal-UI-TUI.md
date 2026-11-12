# Terminal UI (TUI)

Run `shepherd` in your repository, then press `ctrl+b a` to open the Shepherd section. `ctrl+b q` detaches and `shepherd` reattaches. `Esc` leaves the section.

Digits `1` to `7` switch tabs: **Agents**, **Tasks**, **Runs**, **Patterns**, **Skills**, **Git**, **Events**. The bottom line always shows the keys of the tab you are on. Actions that destroy something show a confirmation line: `Enter` confirms, `Esc` cancels.

## Keys by tab

### 1 Agents

| Key | Action |
|---|---|
| `↑` `↓` | Select an agent |
| `Enter` | Open its terminal |
| `s` | New agent (a form: role, task, vendor/model, worktree, extra skills) |
| `l` | Link the agent to a task (a number), or detach it (empty) |
| `t` | Snapshots of the agent |
| `K` | Kill (asks first) |
| `x` / `X` | Clean this finished agent / clean all finished ones (asks first) |
| `r` | Refresh |
| `u` | Resume: mark the agents a server restart left behind (starts nothing) |

**Snapshots** (after `t`): `c` capture, `d` / `D` diff against the previous snapshot or the current worktree, `f` restore one file, `R` restore everything (saves a `pre-restore` first), `x` delete, `p` prune, `Tab` finished agents, `Esc` back.

### 2 Tasks

`n` new, `e` edit (opens your editor), `i` import a GitHub issue, `a` archive, `D` delete for good (asks first; refuses a task with a live agent).

### 3 Runs

`l` start a run for the selected task, `c` cancel it, `a` approve the waiting gate, `d` reject it.

### 4 Patterns

`n` new, `e` edit, `c` duplicate, `v` validate, `d` delete.

### 5 Skills

`c` switches between the **catalog** and **by agent**.

- Catalog: `n` new, `g` make global, `d` delete.
- By agent: `Space` turns the skill on or off for that agent, `r` restores it. Changes apply the next time the agent starts.

### 6 Git

`w` new worktree, `b` new branch, `p` publish (approves the subtask waiting on that branch), `t` snapshots, `x` delete a worktree, `c` copy the path.

### 7 Events

`Tab` switches between two sub-views.

- **Topics and flow:** `Space` pause, `r` replay from an offset, `/` filter, `n` new topic (`name` or `name:partitions`), `m` message for the selected topic, `C` clear the bus (asks first).
- **Pattern runs:** `p` pause or resume, `x` stop, `D` delete the selected run (an active one is stopped first), `C` forget finished runs.

## Tips

- The typed prompts (`n`, `m`, `l`) take `Enter` to send and `Esc` to drop.
- Every key calls the same server operation as the CLI command and the app button; see the [API reference](API-reference).
