# Claude Telegram Bot Setup

## What This Is
[claude-code-telegram](https://github.com/RichardAtCT/claude-code-telegram) v1.4.0 — a Telegram bot that provides remote access to Claude Code via the Claude Agent SDK.

## Installation
Installed via `uv tool install` from the GitHub repo:
```bash
uv tool install git+https://github.com/RichardAtCT/claude-code-telegram@v1.4.0
```
Binary location: `/Users/home/.local/bin/claude-telegram-bot`

## Configuration
- `.env` file at `/Users/home/projects/claude-telegram/.env`
- Uses Claude CLI authentication (USE_SDK=true)
- APPROVED_DIRECTORY set to `/Users/home/projects`
- Bot username: `@ClaudeIMAC_bot`

## macOS LaunchAgent (Auto-Start)
Plist: `~/Library/LaunchAgents/com.claude-code-telegram.plist`

- Runs on login (`RunAtLoad`)
- Auto-restarts on crash (`KeepAlive`)
- Logs: `~/Library/Logs/claude-telegram-bot/stdout.log` and `stderr.log`

### Service Management
```bash
# Stop
launchctl unload ~/Library/LaunchAgents/com.claude-code-telegram.plist

# Start
launchctl load ~/Library/LaunchAgents/com.claude-code-telegram.plist

# Restart (stop + start)
launchctl unload ~/Library/LaunchAgents/com.claude-code-telegram.plist && launchctl load ~/Library/LaunchAgents/com.claude-code-telegram.plist

# Check status
launchctl list | grep claude-code

# Tail logs
tail -f ~/Library/Logs/claude-telegram-bot/stdout.log
```

## Notes
- The bot uses the Claude Agent SDK directly (Python API calls), not CLI subprocess mode. There is no terminal process to multiplex.
- Telegram bot commands: `/start`, `/new` (new session), `/status`, `/verbose`, `/repo`
