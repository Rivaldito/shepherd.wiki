# Quick start

## Install

Download `shepherd` (the server, the CLI and the terminal UI) and, if you want the window, `shepherd-native` from the [latest release](https://github.com/Rivaldito/shepherd/releases). Each file has a `.sha256` next to it. Releases are built for Linux and macOS, x86_64 and aarch64.

```bash
curl -fsSL .../install.sh | sh                       # installs both into ~/.local/bin
curl -fsSL .../install.sh | SHEPHERD_NO_GUI=1 sh     # only the first one, for a server without a screen
```

`shepherd --version` prints the version and the herdr base it is built on.

## Start it

```bash
cd ~/your-repo
shepherd                  # the terminal; ctrl+b a opens the Shepherd section, ctrl+b q detaches
```

In a second terminal, in the same folder:

```bash
shepherd-native           # the desktop app; it finds the running server by itself
shepherd status server    # is the server up, which version, and where its socket is
```

## Your first minutes

1. **Make a task:** `shepherd task new "Add login" --description "A login form" --criteria "tests pass"`
2. **See the teams you can use:** `shepherd pattern list` (four built in: orchestrator-worker, hierarchical, blackboard, market).
3. **Copy one and check it:** `shepherd pattern new webteam --from orchestrator-worker`, then `shepherd pattern validate webteam`.
4. **Run it:** `shepherd pattern run webteam --task "Task #1: Add login"`. This starts real agents.
5. **Watch it:** `shepherd pattern runs`, `shepherd topic tail results`, or the Runs and Events views of the app and the terminal UI.
6. **Stop it:** `shepherd pattern stop <id> --confirm`.

## Try it without touching your setup

The repository has an isolated session that uses its own temporary home, configuration and state:

```bash
BIN=target/debug/shepherd scripts/shepherd-iso.sh start    # isolated session
scripts/shepherd-iso.sh screen                             # what the UI shows
scripts/shepherd-iso.sh stop
```

For the app there is a demo with a throwaway server and stand-in agents that never run anything real:

```bash
MODE=shepherd TAB=agents \
SERVER=$PWD/target/debug/shepherd APP=$PWD/native/target/debug/shepherd-native \
bash native/dev/demo.sh
```

Agents you start in the isolated session (not in the demo) are still real, so spawn only what you mean to run.
