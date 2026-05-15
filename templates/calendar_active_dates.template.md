---
name: Calendar — Active dates + deadlines
description: CRITICAL file. All active commitments + deadlines + planned events in one place. Auto-load FIRST on greeting. RULE: every date mentioned in conversation → save here.
type: calendar
last_updated: {{DATE}}
update_frequency: per-session (if new dates)
auto_load_priority: 1 (FIRST)
---

# 📅 Active Dates Calendar

> **RULE for future-Claude:** On greeting → read this file FIRST. Output: "TODAY items / TOMORROW / OVERDUE / 7-day window". DO NOT answer user question before pulse-check.

---

## 🚨 CRITICAL — Hard deadlines (top priority)

| Date | Event | Status | Source |
|---|---|---|---|
| **{{YYYY-MM-DD}}** | [Critical event description] | ⏳ status | [memory file ref] |
| **{{YYYY-MM-DD}}** | [Hard regulatory date] | Hard date | [source] |

---

## 📍 NEAR-TERM (within 14 days)

### Week of {{date range}}

| Date | Event | Status | Action |
|---|---|---|---|
| **{{YYYY-MM-DD Day}}** | [Scheduled event] | ⏳ Scheduled | [action needed] |
| **{{YYYY-MM-DD Day}}** | [Planned activity] | 📅 Planned | [action] |

### Week of {{date range}}

| Date | Event | Status | Action |
|---|---|---|---|
| | | | |

---

## 🌟 MEDIUM-TERM (15-90 days)

| Date | Event | Status |
|---|---|---|
| **{{YYYY-MM-DD}}** | [Quarterly milestone] | 📋 Watch |
| **{{YYYY-MM-DD}}** | [Industry event] | 📅 Plan attend |

---

## 🔁 RECURRING / Cron schedules

| Frequency | Task | Source |
|---|---|---|
| Daily | [Morning routine] | [feedback rule ref] |
| Each greeting | Pulse check (calendar + pipeline + session logs) | feedback_memory_discipline.md |
| Mon morning | Weekly review (what shipped / what's pending) | recommended |
| Each Fri | Daily check (metrics + status) | `daily_check_YYYY-MM-DD.md` |

---

## 🚨 ACTIVE WATCHOUTS (things expected to surface)

| Date | Watch for | If happens |
|---|---|---|
| **{{date range}}** | [Expected reply from contact X] | If yes → engage. If silence → wait. |
| **{{date range}}** | [PR/issue maintainer review] | Respond if comments |

---

## ⏰ TODAY ({{TODAY_DATE}}) — remaining

| Time | Item | Status |
|---|---|---|
| **{{HH:MM}}** | [Scheduled action] | ⏳ |

---

## 📌 Sources in memory

- [List relevant memory files that this calendar references]

---

**Last refresh:** {{DATE_TIME}}
**Next required refresh:** {{NEXT_REFRESH_DATE}} (e.g., next Monday morning weekly review)

---

## How to use this template

1. **Copy** to your memory directory: `~/.claude/projects/{slug}/memory/calendar_active_dates.md`
2. **Fill in** sections with your actual dates, commitments, events
3. **Update** every session that mentions new dates
4. **Reference** in MEMORY.md index with high priority
5. **Test** by greeting future-Claude → pulse-check should auto-read this

## Customization tips

- **Time zone**: Use your local timezone consistently (CET/EST/UTC etc.)
- **Hard dates vs soft commitments**: Use 🚨 for non-negotiable, ⏳ for "scheduled but flexible"
- **Color-code with emoji**: 🎯 priority / 🔥 urgent / 📋 watching / 💰 financial / 🚨 hard deadline
- **Source references**: Always link back to the memory file where the commitment originated, so future-Claude can dig deeper
- **Sunset rule**: When event passes, mark ✅ DONE and move to bottom OR delete after 30 days
