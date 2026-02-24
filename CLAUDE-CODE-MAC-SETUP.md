# Mac Setup Instructions for Claude Code

This file is the complete setup guide for migrating Zaphod and SNI to a new Mac.
Follow every step in order. Do not skip steps or reorder them.

At several points you will need to pause and ask Scott to provide information
(API keys, repo URLs) or complete an authorisation flow. These are clearly marked
with **→ SCOTT ACTION REQUIRED**.

---

## Phase 0 - Discover the environment

Before doing anything else, run these commands and record the outputs:

```bash
echo "Home: $HOME"
echo "User: $(whoami)"
node --version 2>/dev/null || echo "Node: not installed"
bun --version 2>/dev/null || echo "Bun: not installed"
brew --version 2>/dev/null || echo "Homebrew: not installed"
which openclaw 2>/dev/null || echo "OpenClaw: not installed"
git --version
```

Use the actual `$HOME` path (e.g. `/Users/scott`) throughout all subsequent steps.
Do not hardcode `/Users/ScottWilkinson` - use the real value from `echo $HOME`.

---

## Phase 1 - Install dependencies

### 1.1 Homebrew

```bash
if ! command -v brew &>/dev/null; then
  /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
  # Add brew to PATH for Apple Silicon Macs
  echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
  eval "$(/opt/homebrew/bin/brew shellenv)"
fi
brew --version
```

### 1.2 Node.js

Need v18 or higher. Check first:

```bash
if command -v node &>/dev/null && [ $(node -e "process.exit(parseInt(process.version.slice(1)) < 18 ? 1 : 0)") ]; then
  echo "Node already installed: $(node --version)"
else
  brew install node
fi
node --version
```

### 1.3 Bun

```bash
if ! command -v bun &>/dev/null; then
  curl -fsSL https://bun.sh/install | bash
  source ~/.zshrc 2>/dev/null || source ~/.bashrc 2>/dev/null || true
fi
bun --version
```

### 1.4 OpenClaw

```bash
npm install -g openclaw
openclaw --version
```

### 1.5 gogcli (Google Workspace CLI)

```bash
brew install steipete/tap/gogcli
gog --version
```

---

## Phase 2 - Clone the repos

**→ SCOTT ACTION REQUIRED: Provide the GitHub URLs for both repos before proceeding.**

Ask Scott for:
- Workspace repo URL (e.g. `https://github.com/[user]/zaphod-workspace`)
- SNI repo URL (e.g. `https://github.com/[user]/sni-research`)

Once you have the URLs:

```bash
# Workspace
mkdir -p "$HOME/.openclaw"
git clone [WORKSPACE_REPO_URL] "$HOME/.openclaw/workspace"
ls "$HOME/.openclaw/workspace"

# SNI
mkdir -p "$HOME/Projects"
git clone [SNI_REPO_URL] "$HOME/Projects/sni-research"
ls "$HOME/Projects/sni-research"
```

Confirm both directories exist and contain the expected files before continuing.

---

## Phase 3 - SNI dependencies and environment

### 3.1 Install bun packages

```bash
cd "$HOME/Projects/sni-research"
bun install
```

### 3.2 Create .env

**→ SCOTT ACTION REQUIRED: Provide both API keys before running this step.**

Ask Scott for:
- `BRAVE_API_KEY` (from console.brave.com)
- `ANTHROPIC_API_KEY` (from console.anthropic.com/settings/keys)

Once you have the keys, create the .env file:

```bash
cat > "$HOME/Projects/sni-research/.env" << 'EOF'
BRAVE_API_KEY=REPLACE_WITH_BRAVE_KEY
ANTHROPIC_API_KEY=REPLACE_WITH_ANTHROPIC_KEY
EOF
```

Replace the placeholder values with the real keys Scott provides.

### 3.3 Smoke test SNI fetch

```bash
cd "$HOME/Projects/sni-research"
TODAY=$(date +%Y-%m-%d)
bun run scripts/fetch.js --sector insurance --start-date $TODAY --end-date $TODAY
echo "Fetch exit code: $?"
```

Expected: some articles fetched, exit code 0. A handful of 403s from paywalled
sites is normal. If exit code is 1, stop and report the full output.

### 3.4 Smoke test SNI scorer

```bash
cd "$HOME/Projects/sni-research"
bun run scripts/score.js --date $TODAY --dry-run
echo "Score exit code: $?"
```

Expected: scorer runs in LLM mode (output shows `claude-haiku`), dry run completes,
exit code 0.

---

## Phase 4 - OpenClaw gateway

### 4.1 Start gateway

```bash
openclaw gateway start
sleep 3
openclaw gateway status
```

Confirm the gateway is running. If it shows `stopped`, try:

```bash
openclaw gateway restart
openclaw gateway status
```

NOTE: Do NOT pair Telegram yet. Telegram pairing is the final cutover step (Phase 8).
The Windows instance remains active on Telegram until everything on Mac is verified.
All other setup proceeds without it.

---

## Phase 5 - Cron jobs

Create all three cron jobs. The prompts are long - copy them exactly including
all whitespace and newlines.

Before running, set the SNI path variable:
```bash
SNI_PATH="$HOME/Projects/sni-research"
echo "SNI path: $SNI_PATH"
```

### 5.1 Morning Briefing (weekdays 06:30)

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
Read the most recent file in $SNI_PATH/output/ (sort by name, take last). Extract the headlines overview section. Format each as: [Title](URL) - Source, Date. Include ALL sectors. If no file exists yet, skip this section silently.

SECTION 4 - FIVE STORIES WITH LINKS
Find five stories Scott would care about. Use web_search. Each story must have: headline as a clickable hyperlink (Markdown format), source name, and ONE sentence explaining why Scott specifically should care - not a repeat of the headline, an advance on it. Industries in priority order: AI, Tech, Biopharma/Pharma, Insurance, Manufacturing. No filler. No thin one-liners."
```

### 5.2 SNI Evening Fetch (daily 19:00)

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

2. Run fetch: cd $SNI_PATH then run: bun run scripts/fetch.js --start-date DATE --end-date DATE (replace DATE with today). Use pty:true. The .env file contains BRAVE_API_KEY - bun loads it automatically.

3. If fetch exits 0, run report: bun run scripts/report.js --start-date DATE --end-date DATE. Use pty:true.

4. If report exits 0, run scorer: bun run scripts/score.js --date DATE. Use pty:true. This moves irrelevant articles to data/review/ automatically.

5. Send Scott a Telegram message (channel: telegram, target: 8454135977) with:
   - Total articles fetched and saved
   - How many kept vs moved to review by the scorer
   - Sector breakdown of kept articles
   - Path to the report file

6. If any step fails, send Scott the error output via Telegram."
```

### 5.3 Friday Wrap-up (Fridays 17:00)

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
1. What has been worked on this week (reference MEMORY.md)
2. Anything open or pending that needs attention next week
3. One thing to prioritise Monday morning
4. One idea from the week worth revisiting

RELATIONSHIP CHECK: Review MEMORY.md for client and contact interactions. Flag anyone Scott has not been in touch with for more than two weeks who has an active engagement or open conversation. Suggest a reason to reach out if one exists. If calendar or email access is not configured, skip this silently.

Keep it tight - glance-at-your-phone summary, not a report."
```

### 5.4 Confirm all three crons are registered

```bash
openclaw cron list
```

Expected output: three jobs listed, all enabled.

---

## Phase 6 - gogcli authorisation

**→ SCOTT ACTION REQUIRED: Google OAuth requires browser interaction.**

```bash
gog auth
```

Follow the browser OAuth flow. The account is scott.wilkinson@brightbeam.com.

Verify it worked:

```bash
gog calendar list --max-results 3
```

Should return upcoming calendar events without errors.

---

## Phase 7 - Pre-cutover verification

Run through this checklist before touching Telegram. Report the output of each
command to Scott before proceeding to Phase 8.

```bash
# 1. Gateway running
openclaw gateway status

# 2. All three crons registered
openclaw cron list

# 3. SNI fetch works end-to-end
cd "$HOME/Projects/sni-research"
TODAY=$(date +%Y-%m-%d)
bun run scripts/fetch.js --sector insurance --start-date $TODAY --end-date $TODAY
echo "Fetch exit: $?"

# 4. SNI scorer running in LLM mode
bun run scripts/score.js --date $TODAY --dry-run 2>&1 | head -8

# 5. Workspace files all present
ls "$HOME/.openclaw/workspace/"

# 6. gogcli authenticated
gog calendar list --max-results 3
```

All six must pass cleanly. If anything fails, stop and report to Scott before
continuing. The Windows instance is still live and can advise.

---

## Phase 8 - Cutover (Telegram)

**This is the point of no return. Once Telegram is paired on Mac, the Windows
instance goes quiet. Only proceed when Scott explicitly confirms he's ready.**

**→ SCOTT ACTION REQUIRED: Confirm you are ready to cut over.**

```bash
openclaw pair telegram
```

Follow the on-screen instructions. Scott interacts with the bot from his phone.

Once pairing is confirmed, trigger the morning briefing to verify end-to-end
delivery from the Mac instance:

```bash
# Get the morning briefing ID
openclaw cron list

# Trigger it (replace ID with actual value)
openclaw cron trigger [MORNING-BRIEFING-ID]
```

Wait for a Telegram message to arrive. If it does, migration is complete.
If not, report the full `openclaw cron list` output.

---

## What You Do Not Need to Do

- Do not configure WhatsApp (removed)
- Do not set up the Weekly Prototype or Monthly Review crons unless Scott asks
- Do not transfer historical SNI data - the nightly cron will rebuild from today
- Do not modify SOUL.md, USER.md, or MEMORY.md - they travel in the repo

---

## Done

Report to Scott:
- Which phases completed successfully
- Any errors encountered
- The output of `openclaw cron list`
- Confirmation that the Telegram test message arrived (or did not)
