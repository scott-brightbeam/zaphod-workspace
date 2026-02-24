# MIGRATION.md - Windows → Mac

Everything needed to move Zaphod and SNI to the Mac cleanly.

---

## What's Moving

| Item | Location (Windows) | Method |
|---|---|---|
| Zaphod workspace | `~/.openclaw/workspace/` | git clone |
| SNI research app | `C:\Users\ScottWilkinson\Projects\sni-research\` | git clone |
| API keys | SNI `.env` | Manual (see below) |
| 3 cron jobs | OpenClaw config | Recreate (prompts below) |
| Telegram pairing | OpenClaw | Re-pair on Mac |
| gogcli | `%LOCALAPPDATA%\gogcli\` | Reinstall + re-auth |

---

## API Keys Needed

Keep these somewhere safe (password manager). Do NOT commit to git.

| Key | Used by | Where to get it |
|---|---|---|
| `BRAVE_API_KEY` | SNI fetch (web search) | console.brave.com |
| `ANTHROPIC_API_KEY` | SNI scorer (Haiku) | console.anthropic.com/settings/keys |

Both go into `~/Projects/sni-research/.env`:
```
BRAVE_API_KEY=your-key-here
ANTHROPIC_API_KEY=your-key-here
```

---

## Mac Setup - Step by Step

### 1. Install dependencies

```bash
# Homebrew (if not already)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Node.js (use nvm or direct)
brew install node

# Bun (for SNI)
curl -fsSL https://bun.sh/install | bash

# OpenClaw
npm install -g openclaw

# gogcli
brew install steipete/tap/gogcli
```

### 2. Clone the workspace

```bash
# If pushing to GitHub first (recommended):
git clone https://github.com/[your-repo]/zaphod-workspace ~/.openclaw/workspace

# Or copy directly from Windows via network/USB:
rsync -av /path/to/windows-workspace/ ~/.openclaw/workspace/
```

### 3. Clone SNI

```bash
mkdir -p ~/Projects
git clone https://github.com/[your-repo]/sni-research ~/Projects/sni-research
cd ~/Projects/sni-research
bun install
```

Create `.env`:
```bash
echo "BRAVE_API_KEY=your-key-here" > ~/Projects/sni-research/.env
echo "ANTHROPIC_API_KEY=your-key-here" >> ~/Projects/sni-research/.env
```

### 4. Start OpenClaw gateway

```bash
openclaw gateway start
openclaw gateway status  # confirm it's running
```

### 5. Re-pair Telegram

```bash
openclaw pair telegram
```

Follow the prompts - you'll need to interact with the bot from your phone.

### 6. Recreate cron jobs

See full prompts below. Run each `openclaw cron add` command.

### 7. Re-auth gogcli

```bash
gog auth
```

Follow the Google OAuth flow. The service account is scott.wilkinson@brightbeam.com.

### 8. Test everything

```bash
# Test SNI fetch (one sector, one day)
cd ~/Projects/sni-research
bun run scripts/fetch.js --sector insurance --start-date $(date +%Y-%m-%d) --end-date $(date +%Y-%m-%d)

# Trigger morning briefing manually
openclaw cron trigger [morning-briefing-id]
```

---

## Cron Jobs - Full Prompts

Replace `/Users/ScottWilkinson` with your actual Mac home path if different.

### 1. Morning Briefing (weekdays 06:30)

```bash
openclaw cron add \
  --name "Morning Briefing" \
  --cron "30 6 * * 1-5" \
  --tz "Europe/London" \
  --session isolated \
  --no-deliver \
  --timeout-seconds 600 \
  --message "Morning briefing time. Read USER.md and MEMORY.md for context. Deliver to Scott via Telegram. Split into two messages if needed (Telegram limit).

SECTION 1 - IDEAS FOR BRIGHTBEAM (2-3 ideas)
Commercial product/service ideas relevant to Brightbeam. Each must have a concrete description and a 'why now' hook tied to a real current event or trend. Find that event with web_search first.

SECTION 2 - LINKEDIN POSTS (two complete drafts)
Write two complete LinkedIn posts in Scott's voice using two different formats from SOUL.md. Follow all language rules in SOUL.md strictly. Each must end with the in-the-end-at-the-end. Ready to copy-paste.

SECTION 3 - SNI HEADLINES
Read the most recent file in /Users/ScottWilkinson/Projects/sni-research/output/ (sort by name, take last). Extract the headlines overview section. Format each as: [Title](URL) - Source, Date. Include ALL sectors. If no file exists yet, skip this section silently.

SECTION 4 - FIVE STORIES WITH LINKS
Find five stories Scott would care about. Use web_search. Each story must have: headline as a clickable hyperlink (Markdown format), source name, and ONE sentence explaining why Scott specifically should care - not a repeat of the headline, an advance on it. Industries in priority order: AI, Tech, Biopharma/Pharma, Insurance, Manufacturing. No filler. No thin one-liners."
```

### 2. SNI Evening Fetch (daily 19:00)

```bash
openclaw cron add \
  --name "SNI Evening Fetch" \
  --cron "0 19 * * *" \
  --tz "Europe/London" \
  --session isolated \
  --no-deliver \
  --timeout-seconds 2700 \
  --message "Run the SNI research tool evening pipeline. Steps in order:

1. Get today's date in YYYY-MM-DD format.

2. Run fetch: cd /Users/ScottWilkinson/Projects/sni-research then run: bun run scripts/fetch.js --start-date DATE --end-date DATE (replace DATE with today). Use pty:true. The .env file contains BRAVE_API_KEY - bun loads it automatically.

3. If fetch exits 0, run report: bun run scripts/report.js --start-date DATE --end-date DATE. Use pty:true.

4. If report exits 0, run scorer: bun run scripts/score.js --date DATE. Use pty:true. This moves irrelevant articles to data/review/ automatically.

5. Send Scott a Telegram message (channel: telegram, target: 8454135977) with:
   - Total articles fetched and saved
   - How many kept vs moved to review by the scorer
   - Sector breakdown of kept articles
   - Path to the report file

6. If any step fails, send Scott the error output via Telegram."
```

### 3. Friday Wrap-up (Fridays 17:00)

```bash
openclaw cron add \
  --name "Friday Wrap-up" \
  --cron "0 17 * * 5" \
  --tz "Europe/London" \
  --session isolated \
  --no-deliver \
  --timeout-seconds 600 \
  --message "Friday wrap-up time. Read USER.md and MEMORY.md for context. Deliver to Scott via Telegram.

Cover:
1. What's been worked on this week (reference MEMORY.md)
2. Anything open or pending that needs attention next week
3. One thing to prioritise Monday morning
4. One idea from the week worth revisiting

RELATIONSHIP CHECK: Review MEMORY.md for client and contact interactions. Flag anyone Scott hasn't been in touch with for more than two weeks who has an active engagement or open conversation. Suggest a reason to reach out if one exists. If calendar/email access is not configured, skip this silently.

Keep it tight - glance-at-your-phone summary, not a report."
```

---

## Crons Designed But Not Yet Active

These were planned in CRON-SETUP.md but never activated. Worth adding on Mac:

**Weekly Prototype (Monday 06:00)** - Zaphod builds a functional prototype tool before Scott wakes up. Single HTML file, saves to workspace, messages Scott with what was built and why. Good forcing function.

**Monthly Review (first Monday of month, 06:00)** - Deep review: prototypes built, LinkedIn performance, stale MEMORY.md items, strategic initiative for the month. Longer format, reads with coffee.

Both can be added from CRON-SETUP.md - update channel to `telegram` and delivery to `--no-deliver`.

---

## SNI Refactoring Notes (do in situ on Mac)

Priority fixes once moved:
1. Python files (`*.py`, `__pycache__/`) are dead code - delete them
2. `fetch-out.txt` is a debug artifact - delete it
3. `TASK.md` and `requirements.txt` are outdated - delete or update
4. Consider moving hardcoded paths into a `config/paths.js` for portability
5. The `.env.example` should be updated to reflect both keys

The core JS scripts (fetch.js, report.js, score.js, categorise.js, verify.js) are all cross-platform - no Windows-specific code. Bun works identically on Mac.

---

## Verification Checklist

Before considering migration complete:

- [ ] OpenClaw gateway running and stable
- [ ] Telegram paired and messages delivering
- [ ] SNI fetch runs cleanly (at least one sector test)
- [ ] SNI report generates
- [ ] SNI scorer runs in LLM mode (check for "claude-haiku" in output)
- [ ] Morning Briefing lands in Telegram at 06:30
- [ ] SNI Evening Fetch lands in Telegram at 19:00 with sector breakdown
- [ ] Friday Wrap-up confirmed active
- [ ] gogcli authenticated (run `gog calendar list` to verify)
- [ ] MEMORY.md and workspace files readable by agent

---

## Data Migration (Optional)

The SNI historical data (`data/verified/`, `data/review/`, `output/`) is excluded from git (large files). If you want historical data on Mac:

```bash
# From Windows, after Mac is set up on same network:
rsync -av /c/Users/ScottWilkinson/Projects/sni-research/data/ \
  scott@mac.local:~/Projects/sni-research/data/

rsync -av /c/Users/ScottWilkinson/Projects/sni-research/output/ \
  scott@mac.local:~/Projects/sni-research/output/
```

Or just start fresh - the daily cron will rebuild from tomorrow.
