---
name: Active Pipeline — All warm/active contacts
description: CRITICAL file. Centralized dashboard of all active LinkedIn/email/etc. relationships. Per-person: status + last interaction + next action + expected date. Auto-load SECOND after calendar.
type: pipeline_dashboard
last_updated: {{DATE_TIME}}
update_frequency: per-session (if new interactions)
auto_load_priority: 2 (after calendar)
---

# 🤝 Active Pipeline Overview

> **RULE for future-Claude:** After calendar pulse-check → read this file SECOND. Output: "Who's waiting reply >24h / who's warm-active / who's cold". Don't respond to user question about specific person without this context.

---

## 🔥 TIER 1 — PEAK active (response expected within 72h)

### **[Contact Name]** ⭐⭐⭐⭐⭐
- **Status:** PEAK — [key context, e.g., "call locked YYYY-MM-DD"]
- **Last interaction:** {{YYYY-MM-DD}} {{HH:MM}} — [What you sent/did]
- **Recent signals:** [Endorsements, public mentions, peer signals]
- **Next action:** WATCH for reply. [If reply X → action Y; if silence → action Z]
- **Hard commitment:** [Any deadline you owe them]
- **Files:** [References to relevant memory files]
- **Partnership scope:** [How relationship fits broader strategy]

### **[Contact Name]** ⭐⭐⭐⭐⭐
[Same structure]

---

## 🌡 TIER 2 — Warm (active engagement, NOT waiting reply)

### **[Contact Name]** — [Role/relationship type]
- **Status:** Active — [Type of interaction pattern]
- **Last interaction:** [Date + type]
- **Cumulative:** [Pattern of historical engagement]
- **Next action:** [What to watch for, or scheduled future action]
- **Partnership scope:** [Future possibility]

---

## 📋 TIER 3 — Monitoring / dormant

### **[Contact Name]** — STATUS
- **Status:** [COLD / DORMANT / WATCHING]
- **Last engagement:** [Date + context]
- **Last nudge:** [Date + outcome]
- **Next action:** [Re-engage after when, with what angle, or skip indefinitely]

---

## 🆕 SPOTTED — Future engagement candidates

(Note: don't rush engage. Build context first via passive watch.)

| Person | Source | Why interesting | Action |
|---|---|---|---|
| **[Name]** | [Where you spotted them] | [Tagline + relevance] | [Plan / when] |

---

## 📊 Pipeline metrics ({{DATE}})

| Tier | Count | Note |
|---|---|---|
| Peak active (waiting reply >24h) | {{N}} | [Context] |
| Active engagement | {{N}} | [Who] |
| Warm watch | {{N}} | [Who] |
| Cold/dormant | {{N}}+ | [Who] |
| Future candidates | {{N}} | [Why interesting] |

---

## 📌 Action protocol — when to re-engage

**Each warm contact:**
- **Reply received** → respond in <6h substantive (NOT generic)
- **Silence >72h** → mark "watching"
- **Silence >2 weeks** → cold (re-engage with fresh angle)
- **Silence >1 month** → dormant (skip until natural trigger)

**Each TIER 1 PEAK contact:**
- Review status per session start (after calendar)
- If commitment date approaching → priority reminder

---

## 🔁 Update workflow

**After every session with substantive interaction:**
1. Update `last_interaction` date
2. Update `status` (PEAK / Active / Warm / Cold / Dormant)
3. Add `next_action` with expected date
4. Move contact between tiers if traction changed

**Auto-trigger:** When saving anything related to a person (DM/comment/email) → update here.

---

**Last refresh:** {{DATE_TIME}}
**Next required refresh:** End of next substantive session

---

## How to use this template

1. **Copy** to memory directory: `~/.claude/projects/{slug}/memory/active_pipeline_overview.md`
2. **Fill in** with your actual contacts, tiered by current engagement level
3. **Update** every session with new interactions
4. **Reference** in MEMORY.md index with high priority
5. **Prune** quarterly — move dormant contacts to archive

## Tiering guide

- **TIER 1 PEAK ⭐⭐⭐⭐⭐**: Active deal flow, call scheduled, deliverable owed, response expected <72h
- **TIER 2 Warm ⭐⭐⭐**: Recent positive interaction, no immediate action but active relationship
- **TIER 3 Monitoring**: Cold/dormant, surface only on natural re-engagement trigger
- **Spotted**: New people you've noticed but haven't engaged yet
