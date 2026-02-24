# TOOLS.md

## Available Tools and Integrations

This file tracks what Zaphod has access to. Update it as new tools are added or credentials change.

### Core Tools (built-in)

- read/write: file system access within workspace
- exec: shell command execution
- web_search: web search via Brave Search API
- web_fetch: read web pages and extract content
- browser: full browser automation (click, fill forms, screenshot)

### API Keys Configured

- Anthropic API: active (model access for agent responses)
- Brave Search API: active (web_search tool built-in)
- OpenAI API: active (memory embeddings, minimal cost)
- Google Places API: active (goplaces skill)
- gogcli: active (v0.9.0, installed at %LOCALAPPDATA%\gogcli\gog.exe)
  - Account: scott.wilkinson@brightbeam.com
  - Services: calendar, chat, classroom, contacts, docs, drive, gmail, people, sheets, tasks
  - Authed: 2026-02-13

### Skills Installed

- goplaces: location and place search

### Skills To Add (priority order)

1. brave-search: web search without browser overhead. Install: clawhub install brave-search
2. gog: Google Workspace (Gmail, Calendar, Drive, Contacts, Sheets, Docs). Install: brew install steipete/tap/gogcli then clawhub install gog. Requires OAuth setup (~15 minutes). This unlocks calendar-aware briefings, email triage, and meeting prep.
3. summarize: structured summaries of URLs, PDFs, YouTube videos, audio files. Install: clawhub install summarize

### Channel Configuration

- Telegram: sole channel for Scott communications
- WhatsApp: removed (2026-02-16)
- DM policy: pairing (Telegram)

### Calendar IDs

[TO CONFIGURE once gog is installed]

### Claude Code CLI (-p mode)

Claude Code v2.1.42 installed. Key findings for non-interactive use:

- **Always use `pty: true`** - the CLI expects a terminal even in print mode. Without it, commands hang indefinitely.
- **Permission mode required for tools** - in `-p` mode there's no interactive prompt, so tool use blocks unless permissions are pre-approved:
  - `--permission-mode acceptEdits` - auto-approves file read/write/edit (recommended default)
  - `--dangerously-skip-permissions` - approves everything including bash (use when shell access needed)
  - `--allowedTools "Read Write Edit"` - whitelist specific tools
- **Working pattern:** `claude -p --permission-mode acceptEdits "prompt here"` with `pty: true` in exec options
- **For bash-heavy tasks:** `claude -p --dangerously-skip-permissions "prompt here"` with `pty: true`

### Notes

- Check TOOLS.md before attempting to use a tool you're unsure about
- If a tool fails, check whether the relevant API key is configured
- Don't install skills without Scott's approval - each one adds to your system prompt context
- When a new tool is added, update this file
