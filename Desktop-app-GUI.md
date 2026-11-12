# Desktop app (GUI)

`shepherd-native` is a window over the same server the terminal UI and the CLI use. It finds the running server by itself (it asks `shepherd status server`) and keeps trying if you open it first.

To point it somewhere else set `SHEPHERD_CLIENT_SOCKET_PATH` (the client socket) or `SHEPHERD_SOCKET_PATH` (the API socket). The sessions row at the top switches between named sessions.

## The window

| Keys | Action |
|---|---|
| `Ctrl+Shift+S` | Switch between Terminal and Shepherd |
| `Ctrl+Shift+P` | Command palette |
| `Ctrl+B` | Show or hide the sidebar |
| `Ctrl+1`..`Ctrl+5` | Workspace views: Overview, Runs, Agents, Tasks, Patterns |
| `Ctrl+6`..`Ctrl+9` | Inspect views |

**Terminal mode** shows the agents' panes. Block and box-drawing characters (borders, tables, the Claude logo) are drawn as shapes so they join up, and the grid is repainted only when the server changes it.

**Two clicks for the dangerous things.** A button that deletes, stops, restores or removes turns red and asks for a second click on the same button. Anything else you do disarms it.

## The eleven views

### Workspace

| View | What you can do |
|---|---|
| **Overview** | See what is running, what is blocked, and a message when nothing needs you |
| **Runs** | Every pattern run with state, agents and topics. Stop a run, delete one, clean finished runs. Approve or reject a gate (rejecting can carry a reason) and cancel a task's run |
| **Agents** | Each agent with role, vendor, model and state. **Terminal** jumps to its pane. **+ New agent** launches one (role, workspace, vendor, model, task, optional worktree). **Resume idle** and **Clean finished**. The **Skills** card turns each skill on or off for that agent |
| **Tasks** | Create, edit and delete tasks (title, specification, acceptance criteria), import a GitHub issue, archive finished ones, run a task with an agent or a pattern |
| **Patterns** | A gallery and a **graph editor** for the topology: select a node to edit an agent, read the validation messages, launch a run |

### Inspect

| View | What you can do |
|---|---|
| **Activity** | Live state of the agents with lag bars per consumer group |
| **Skills** | A text editor with line numbers to create, edit and delete skills; assign skills to roles; make a skill global |
| **Git** | Branches and worktrees with their agents. **+ Branch**, **+ Worktree**, and remove a worktree. The main checkout, a worktree with uncommitted changes and one an agent works in are refused |
| **Events** | The event bus as a feed: time, sender, a colour per emitter. **+ Topic** creates a topic (name and partitions) and **Send message** sends one to the open topic |
| **Models** | The agents and models installed on this computer, grouped by vendor; pick a vendor and model for each role from lists |
| **Snapshots** | The saved copies of each agent's worktree: **Capture now**, see the files each one changed, **Compare with the worktree now**, **Restore worktree**, **Delete snapshot**, **Prune older ones** |

## Things worth knowing

- **Per-agent skills apply at the next start.** Changing an agent's skills saves the change; the skills installed for a running agent are not touched.
- **Restore keeps a copy.** Restoring a snapshot first saves what is there as a `pre-restore` snapshot, and files the snapshot does not have are kept.
- **A reason when rejecting.** The gate strip on a run has a text box; a blank one sends no reason.
- **Everything goes through the server.** What you change here appears in the terminal UI and the CLI at once, and the other way around.

See [Practical examples](Practical-examples) for complete flows and the [terminal UI](Terminal-UI-TUI) for the same functions on the keyboard.
