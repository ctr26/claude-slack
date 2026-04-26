# claude-slack

Conversational Slack bot powered by Claude Code CLI (`claude -p --resume`).

Each Slack thread gets its own persistent Claude session with full tool access (Bash, Read, Grep, Glob). Follow-up messages in a thread maintain conversation context across bot restarts.

## Requirements

- Python 3.8+
- [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code)
- `slack-bolt` and `slack-sdk` (`pip install slack-bolt`)
- Slack app with Socket Mode enabled, bot token scopes: `chat:write`, `app_mentions:read`, `im:read`, `im:write`, `im:history`, `commands`

## Setup

```bash
cp .env.example .env
# Fill in SLACK_BOT_TOKEN and SLACK_APP_TOKEN
python3 claude-slack-bot
```

## How it works

- **@mention in a channel** — starts a threaded conversation with Claude
- **DM** — same thing, direct messages maintain context per thread
- **Slash commands** — `/wandb`, `/squeue`, `/tunnel`, `/gpu` for quick cluster status (customize these for your environment)

Sessions persist via `claude -p --resume <session-id>` where the session ID is deterministically derived from the Slack thread timestamp. If a session doesn't exist yet, it falls back to `--session-id` to create one.

## Cron watchdog

```bash
*/5 * * * * pgrep -f "claude-slack-bot" >/dev/null || python3 /path/to/claude-slack-bot >> ~/claude-slack.log 2>&1 &
```
