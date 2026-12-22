# agent-rpc

Linux Discord Rich Presence for Claude Code, Codex, and Antigravity. Displays the most recently used interactive agent, or Orchestrating when workers are active. Only agent labels, start time, and an optional worker summary are sent to Discord; project paths, arguments, profiles, branches, models, and filenames are not sent.

Requires Linux with `/proc`, Python 3 (standard library only), Discord desktop, and a graphical user session. Detection polls every five seconds and uses terminal input time to choose between interactive agents. Set `AGENT_RPC_IGNORE=1` on an agent process to exclude it.

## Setup

1. Create four Discord applications for Claude Code, Codex, Antigravity, and Orchestrating. Set their names and upload icons as desired; example images are in `assets/`. Application IDs are public identifiers, not bot tokens. Do not put tokens or client secrets in the configuration.
2. Install the script and service:

   ```sh
   mkdir -p ~/.agents/scripts ~/.config/systemd/user ~/.config/agent-rpc
   install -m 755 agent-rpc ~/.agents/scripts/agent-rpc
   install -m 644 systemd/agent-rpc.service ~/.config/systemd/user/agent-rpc.service
   ```

3. Create `~/.config/agent-rpc/config.json` with your application IDs:

   ```json
   {
     "client_ids": {
       "claude": "YOUR_CLAUDE_APPLICATION_ID",
       "codex": "YOUR_CODEX_APPLICATION_ID",
       "antigravity": "YOUR_ANTIGRAVITY_APPLICATION_ID",
       "orchestrating": "YOUR_ORCHESTRATING_APPLICATION_ID"
     }
   }
   ```

4. Start the service:

   ```sh
   systemctl --user daemon-reload
   systemctl --user enable --now agent-rpc.service
   ```

Run `~/.agents/scripts/agent-rpc status` to inspect the current selection. The payload log is `~/.cache/agent-rpc/payload.log`; `journalctl --user -u agent-rpc.service` shows service output. Restart the service after changing application icons so their URLs are fetched again.

## Claude subagent hooks

To detect native Claude subagents, merge these hooks into the appropriate Claude settings file, preserving any existing hooks:

```json
{
  "hooks": {
    "SubagentStart": [{"hooks": [{"type": "command", "command": "~/.agents/scripts/agent-rpc hook start"}]}],
    "SubagentStop": [{"hooks": [{"type": "command", "command": "~/.agents/scripts/agent-rpc hook stop"}]}]
  }
}
```

Headless workers and agents launched by another kind of agent are also detected. Markers for stale or exited owners are cleaned up automatically.
