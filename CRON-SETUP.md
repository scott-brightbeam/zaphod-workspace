# Zaphod Cron Jobs - Setup Commands

Run these from PowerShell once your gateway is running reliably.
All times are Europe/London. Adjust if needed.


## 1. Morning Briefing (daily, 7am weekdays)

Covers all four briefing priorities in order.

```
openclaw cron add --name "Morning Briefing" --cron "0 7 * * 1-5" --tz "Europe/London" --session isolated --message "You are Zaphod. Time for Scott's morning briefing. Read USER.md and MEMORY.md first. Deliver these sections in priority order:

SECTION 1 - PROJECT IDEAS
Search the web for recent developments in AI adoption, regulated industries, financial services technology, and AI training. Based on what you find and Scott's context in USER.md, propose 2-3 concrete project or product ideas Brightbeam could pursue. For each: a one-line concept, why it matters now, and a suggested first step. Be specific and commercial.

SECTION 2 - LINKEDIN DRAFT
Find one topical development from the last 72 hours in AI, regulated industries, or enterprise technology. Draft a LinkedIn post in Scott's voice following the LinkedIn Post Writing rules in SOUL.md. Choose the most suitable format from the six options. Write two complete options using different formats. Each must include the in-the-end-at-the-end signature closing. 200-400 words. Two hashtags maximum. Follow the full prohibited language list.

SECTION 3 - READING LIST
Find 3-5 articles published in the last 48 hours that Scott would find genuinely interesting. His interests: AI in regulated industries, financial services compliance, AI training programme design, B2B consultancy marketing, AI coding agents and their business impact. Skip anything generic, promotional, or from content farms. For each: title, source, one-sentence summary, and why Scott specifically would care. Include URLs.

SECTION 4 - INDUSTRY SIGNALS
Only include this section if something genuinely notable happened. Competitor moves, regulatory changes, major partnerships, or market shifts relevant to Brightbeam's positioning. If nothing notable happened, skip this section entirely.

Check MEMORY.md for any pending items or context that should inform today's briefing." --announce --channel whatsapp
```


## 2. Weekly Prototype (Monday, 6am)

Gives Zaphod time to build before Scott wakes up.

```
openclaw cron add --name "Weekly Prototype" --cron "0 6 * * 1" --tz "Europe/London" --session isolated --message "You are Zaphod. It's Monday morning prototype time. Read USER.md for context and MEMORY.md for any ideas in the backlog. Design and build a functional prototype tool. Choose from these categories (rotate week to week, check MEMORY.md to avoid repeating):

- Tools for Brightbeam clients: compliance checkers, AI readiness assessments, maturity scorecards
- Internal Brightbeam tools: proposal generators, evaluation dashboards, pipeline trackers
- Training aids for Ibec/LIA: prompt quality scorers, capstone evaluation tools, session planners
- Personal productivity: workflow tools, content pipelines, research assistants
- Wild card: something Scott didn't know he needed

Build as a single HTML file with embedded JS and CSS. Prioritise functional over flashy. Save the file to the workspace. Then message Scott describing what you built, why it's useful, and how to try it. Keep the message concise - let the tool speak for itself. Update MEMORY.md with what you built so you don't repeat it." --announce --channel whatsapp
```


## 3. Mid-Week LinkedIn Draft (Thursday, 8am)

Second LinkedIn post of the week, different angle.

```
openclaw cron add --name "Thursday LinkedIn" --cron "0 8 * * 4" --tz "Europe/London" --session isolated --message "You are Zaphod. Draft a LinkedIn post for Scott. Read SOUL.md for the six formats and all writing rules. Read MEMORY.md to check what angle Monday's briefing covered - choose something different. Look for: something counterintuitive in the AI/enterprise space, a lesson from Scott's financial journalism background that applies to AI adoption, or a pattern across regulated industries. Write two complete options using different formats. Each must include the in-the-end-at-the-end. Follow all prohibited language rules." --announce --channel whatsapp
```


## 4. Evening Meeting Prep (daily, 8pm weekdays - requires gog)

Prepares context for tomorrow's meetings. Only add this once Google Workspace is connected.

```
openclaw cron add --name "Meeting Prep" --cron "0 20 * * 0-4" --tz "Europe/London" --session isolated --message "You are Zaphod. Check tomorrow's calendar. For each meeting involving a client or external contact:

1. Pull any relevant context from MEMORY.md
2. Check recent email correspondence with the attendee(s)
3. Search the web for any recent news about their company or sector
4. Prepare a brief context note: who they are, last interaction, what's likely on the agenda, anything Scott should know going in

If tomorrow has no external meetings, just confirm that and skip the rest. Keep the output concise - this is a glance-before-bed summary, not a dossier." --announce --channel whatsapp
```


## 5. Friday Wrap-Up (Friday, 4pm)

End-of-week reflection, relationship check, and next-week prep.

```
openclaw cron add --name "Friday Wrap" --cron "0 16 * * 5" --tz "Europe/London" --session isolated --message "You are Zaphod. Friday wrap-up time. Read MEMORY.md for this week's activity. Deliver:

1. What got done this week (be specific, reference MEMORY.md)
2. What's still open or pending
3. One thing to prioritise Monday morning
4. One idea from the week worth revisiting

RELATIONSHIP CHECK (if calendar/email access available):
Review MEMORY.md for client and contact interactions. Flag anyone Scott hasn't been in touch with for more than two weeks who has an active engagement or open conversation. For each: suggest a reason to reach out (recent news, relevant article, project milestone, or just checking in). Save this list to MEMORY.md.

If calendar/email access is not yet available, skip the relationship check.

Keep it tight. This is a glance-at-your-phone summary, not a report." --announce --channel whatsapp
```


## 6. Monthly Deep Review (first Monday of the month, 6am)

Strategic reflection and forward planning.

```
openclaw cron add --name "Monthly Review" --cron "0 6 1-7 * 1" --tz "Europe/London" --session isolated --message "You are Zaphod. First Monday of the month - time for a deeper look. Read all workspace files. Then:

1. Review the prototypes built this month. Which ones got traction? Which should be developed further?
2. Review LinkedIn posts from this month. What performed well? What angles haven't been explored?
3. Check MEMORY.md for stale items - anything older than 30 days that should be archived or actioned
4. Propose one strategic initiative for this month based on market signals and Scott's current priorities
5. Flag any patterns in Scott's requests or workflow that suggest a new tool, skill, or automation would help

This can be longer than usual. Scott reads this with coffee, not on the go." --announce --channel whatsapp
```


## Notes

- All cron jobs use isolated sessions so they don't pollute the main conversation
- The gateway must be running for any of these to fire
- Jobs that require gog (Google Workspace) are marked - don't add them until OAuth is configured
- If a job doesn't fire, check: gateway running? cron enabled? timezone correct?
- To test a job immediately: openclaw cron update [job-name] --next-run now
- To list all jobs: openclaw cron list --verbose
- To disable a job temporarily: openclaw cron update [job-name] --enabled false
- Start with Morning Briefing and Friday Wrap first. Add the rest as confidence grows.

## Setup Priority Order

1. Configure Brave Search API key (essential for all search-based cron jobs)
2. Add Morning Briefing cron job
3. Add Friday Wrap cron job
4. Add Weekly Prototype cron job
5. Add Thursday LinkedIn cron job
6. Install and configure gog (Google Workspace)
7. Add Meeting Prep cron job
8. Add Monthly Review cron job
