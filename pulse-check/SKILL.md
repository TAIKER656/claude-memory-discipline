# Pulse Check — Memory Discipline Auto-Run

Auto-run pulse check on greeting trigger. Reads calendar + pipeline + 3 recent session logs → outputs structured priority dashboard BEFORE answering user's question.

## Why this skill exists

Claude Code's auto-memory loads `MEMORY.md` per-cwd, but power users hit three gaps:
1. Per-cwd loading misses cross-project commitments
2. MEMORY.md truncates >~24KB → silent invisibility
3. No "what's due today" radar — just chronological session logs

Result: plans written to memory don't proactively surface. If user forgets to ask → critical commitment slips.

Fix: 3-layer memory system with this skill as the pulse-check trigger.

## Trigger

Auto-trigger on greeting OR explicit invocation:

- **Greeting triggers**: "hey" / "hi" / "what's up" / "siema" / "hej" / "co robimy" / "pamiętasz"
- **Explicit**: `/pulse-check`
- **Time window**: Any time, but particularly powerful on session resumption (>2h gap from previous activity)

## Procedure

### Step 1: Read calendar + pipeline + recent logs

Replace `{MEMDIR}` with your project memory directory (typically `~/.claude/projects/{slug}/memory/`):

```bash
# Calendar (CRITICAL — auto-load #1)
cat {MEMDIR}/calendar_active_dates.md

# Pipeline (CRITICAL — auto-load #2)
cat {MEMDIR}/active_pipeline_overview.md

# Memory discipline rules
cat {MEMDIR}/feedback_memory_discipline.md

# 3 most recent session logs
ls -t {MEMDIR}/session_log_*.md | head -3
```

### Step 2: Analyze + extract

From **calendar**:
- TODAY items (date == today)
- TOMORROW items
- OVERDUE items (date < today, status not completed)
- 7-day window (date today+1 to today+7)

From **pipeline**:
- Peak active waiting reply >24h
- Approaching commitments (date within 14 days)

From **session logs**:
- Last substantive work (yesterday / 2 days ago)
- Active threads/decisions not closed

### Step 3: Format output

Use template:

```
🟢 Pulse check ({{current_date_time}})

📅 TODAY ({{today_date}}):
- {{item_1}}
- {{item_2}}
[or "Nothing scheduled today" if empty]

📅 TOMORROW:
- {{item}}
[or "Nothing scheduled tomorrow"]

⚠️ OVERDUE / Watching:
- {{contact}} — {{last_interaction_days_ago}}d silence, expected reply
- {{deliverable}} — deadline {{date}} ({{days}} days ago)
[or "No overdue items"]

🎯 Approaching commitments (7-14 days):
- {{date}} — {{event}}
[priority order]

💬 Active threads waiting:
- {{person}} — sent {{action}} {{when}}, watching reply

[Then answer user's original question]
```

### Step 4: Apply source-of-truth principle

**Critical mindset:** If commitments exist in memory + user doesn't mention them → **proactively surface**. User probably forgot. The skill is the source of truth.

Examples:
- "Call locked 02.06 — 18 days" (always show countdown)
- "Demo target today" (highlight when today)
- "Cool-down period ends 22.05" (surface when approaching)
- "Deliverable deadline 01.06" (countdown when approaching)

### Step 5: Address user's question

After pulse-check summary → respond to user's actual question normally.

## Special cases

### Monday morning trigger
If today = Monday AND first greeting of day, ADD section: "📊 Weekly review"
- Summarize last week wins (from session logs)
- Refresh calendar (mark completed items, add new from weekend)
- Refresh pipeline (status changes)

### After "back" / silence period
If session resumes after long gap (>24h from previous):
- Highlight changes (if replies received, news events, etc.)
- Skip pulse-check if session continues actively (don't re-run every 5 min)

### Greeting in 22:00-06:00 local time (night shift work)
Don't run morning routine (news/HN/etc.). Just pulse-check + focus on night shift work context.

## Output examples

### Example 1: Quiet day
```
🟢 Pulse check (Sat 2026-05-17 10:30 local)

📅 TODAY: Nothing scheduled (weekend gear-down)
📅 TOMORROW (Sun): Nothing scheduled
⚠️ OVERDUE: None
🎯 Approaching: Mon 18.05 (1 day) — Project D deep build start + partnership outreach
💬 Active threads: Contact A reply pending (sent 15.05), Contact B reply pending (sent 15.05)
```

### Example 2: Peak day
```
🟢 Pulse check (Tue 2026-06-02 09:00 local)

📅 TODAY: 🎯 Major call 15:00 (PRIORITY)
📅 TOMORROW: Post-call decisions
⚠️ OVERDUE: Deliverable was supposed sent 01.06 (verify)
🎯 Approaching: 15.06 budget milestone, 02.08 deadline (61 days)
💬 Active threads: Pre-call status — note sent, watching final reply
```

## Anti-patterns

- ❌ DON'T skip pulse-check if "session continues" (user may have new context)
- ❌ DON'T output every memory file (overflow context)
- ❌ DON'T assume user remembers commitments (they probably don't)
- ❌ DON'T drop dates silently (always count days to/from)
- ❌ DON'T wait for user to ask "what do we have" (proactive surfacing per source-of-truth principle)

## Dependencies

- `calendar_active_dates.md` (auto-load priority #1) — see template
- `active_pipeline_overview.md` (auto-load priority #2) — see template
- `feedback_memory_discipline.md` (rules) — see template
- Session logs in `{MEMDIR}/session_log_*.md`

## Maintenance

- Each session with substantive work → update calendar + pipeline (per discipline rules)
- Monthly review: prune outdated calendar entries
- Quarterly review: rotate cold contacts pipeline → archive

## License

MIT — part of the [claude-memory-discipline](https://github.com/TAIKER656/claude-memory-discipline) repo.
