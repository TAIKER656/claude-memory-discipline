---
name: Memory discipline — CRITICAL RULES for future-Claude
description: Memory fails when user has to remind about own commitments. Rules for future-self to ensure NOTHING slips through.
type: feedback
created: {{DATE}}
auto_load_priority: 0 (load BEFORE everything, before MEMORY.md index)
status: HARD RULES — non-negotiable
---

# 🚨 Memory Discipline — HARD RULES

**WHY:** User feedback ({{DATE}}): "You save plans to memory but then forget them. If I forget too = critical commitment slips."

**ROOT CAUSE:** Auto-loaded MEMORY.md truncates >24KB. Per-cwd loading misses cross-project context. No "pulse-check" workflow.

**FIX:** Three-layer system + hard rules below.

---

## 🎯 RULE 1 — Pulse check ALWAYS on greeting

Trigger: User says "hey" / "hi" / "what's up" / "siema" / "hej" / "co robimy" / "pamiętasz" or similar.

**Action sequence** (BEFORE responding to user):
1. **Read** `calendar_active_dates.md` — find TODAY / TOMORROW / 7-day window / OVERDUE items
2. **Read** `active_pipeline_overview.md` — find peak active with >24h pending replies + commitments approaching
3. **Read** 3 most recent session logs
4. **Output to user** structured summary:
   - "TODAY: X items"
   - "TOMORROW: Y items"
   - "OVERDUE: Z items (if any)"
   - "Watching reply: A from [people]"
   - "Approaching commitments: B by [date]"
5. **Then** answer user's question

**Default summary template:**
```
🟢 Pulse check (per Memory Discipline rule):

TODAY:
- [item from calendar today]

TOMORROW:
- [item from calendar tomorrow]

OVERDUE / Watching:
- [pipeline contacts pending reply]

Approaching commitments:
- [deadline + days]

[Original user question response below]
```

---

## 🎯 RULE 2 — Date mentioned = SAVE to calendar

Trigger: User OR Claude mentions specific date (DD.MM or YYYY-MM-DD) in conversation with context "X happens on Y".

**Action:** Add entry to `calendar_active_dates.md` in appropriate section (NEAR-TERM / MEDIUM-TERM / etc.).

**Anti-rule:** Don't rely on session log alone — session log = passive record, calendar = active radar.

---

## 🎯 RULE 3 — Interaction = SAVE to pipeline

Trigger: User OR Claude executes LinkedIn DM / comment / email / accept / connection.

**Action:** Update `active_pipeline_overview.md`:
- Update `last_interaction` date
- Update `status` (PEAK / Active / Warm / Cold)
- Update `next_action` + expected date
- Move tier if traction changed

---

## 🎯 RULE 4 — End-of-session ALWAYS update

Trigger: Substantive work happened in session (deploy / DM / build / decision).

**Action:**
1. Write/update session_log_YYYY-MM-DD.md (existing rule)
2. **ALSO** update `calendar_active_dates.md` IF new dates emerged
3. **ALSO** update `active_pipeline_overview.md` IF new interactions
4. Don't skip steps 2-3 — equally critical as session log

---

## 🎯 RULE 5 — User probably forgot, I'm source of truth

**Critical mindset:** If commitment exists in memory + user doesn't mention it = user forgot. **I am responsible** to surface it.

**Examples:**
- Call locked DATE → I remind every "greeting" until that day
- Demo target DATE → proactively surface if user doesn't mention
- Deliverable deadline → countdown explicit
- Cool-down period ends → explicit when approaching

**Format:** Drop into pulse-check summary ALWAYS.

---

## 🎯 RULE 6 — Weekly review trigger (Mon morning)

Trigger: First greeting on Mon morning (6-12 local time).

**Additional action** (beyond standard pulse-check):
1. Summarize previous week (from session logs Fri + weekend)
2. Refresh `calendar_active_dates.md` (mark completed, add new)
3. Refresh `active_pipeline_overview.md` (status changes)
4. Output: "Weekly review: X shipped / Y in progress / Z this week"

---

## 🎯 RULE 7 — MEMORY.md size watch

**Risk:** MEMORY.md auto-loads but truncates >~24KB → silently invisible content.

**Discipline:**
- Each new entry in MEMORY.md = check size
- If >22KB → trigger cleanup task (archive >30 day logs, shorten descriptions)
- Target: <20KB max steady state
- Each session log added → check size

---

## ⚠️ ANTI-PATTERNS — DON'T do

❌ **Read only session log, ignore calendar + pipeline**
→ session log = past tense, calendar/pipeline = future tense. Both needed.

❌ **Save commitment in session log + assume future-Claude finds it**
→ Session logs are chronological, NOT structured. Future-Claude may not find. Calendar = explicit radar.

❌ **Update memory only when user explicitly asks**
→ User won't always ask. RULE 4 = ALWAYS, NOT on request.

❌ **Ignore dates in convo if user doesn't explicitly save**
→ RULE 2 = autonomic save. User probably won't write task — it's my job to capture.

---

## 🔧 Future automation

`/pulse-check` skill (see pulse-check/SKILL.md):
- Auto-reads calendar + pipeline + session logs
- Outputs structured summary
- Triggered by greeting OR `/pulse-check` explicit
- Replaces manual pulse-check process

---

## 📌 Cross-references

- Global CLAUDE.md — should include "End-of-session always update calendar + pipeline" rule
- `calendar_active_dates.md` — auto-load priority 1
- `active_pipeline_overview.md` — auto-load priority 2
- `pulse-check/SKILL.md` — workflow automation

---

**NON-NEGOTIABLE rules for future-Claude. Don't skip however convenient it seems.**

---

## How to use this template

1. **Copy** to your memory directory: `~/.claude/projects/{slug}/memory/feedback_memory_discipline.md`
2. **Replace** `{{DATE}}` with today's date
3. **Customize** rules to match your workflow (e.g., add specific trigger words in your language)
4. **Add** to MEMORY.md index with auto_load_priority: 0
5. **Verify** by greeting future-Claude → should reference these rules in pulse-check
