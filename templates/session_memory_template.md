# Session Memory Template v4.1

**Vexstorm Studios — Persistent Learning Across Sessions**
**©2026 Vexstorm Studios – All Rights Reserved**

---

> **Purpose**: Maintain persistent knowledge across AI sessions.
> **Update**: After every Implementation Cycle and session end.
> **Created**: Same time as master_plan.md (during MASTER_PLAN stage)

---

# Session Memory — {PROJECT_NAME}

> Maintained by Vex — Update after every significant action

## Last Updated
{YYYY-MM-DD HH:MM}

---

## 🚨 PLANNING STATUS — CHECK FIRST 🚨

```yaml
# ═══════════════════════════════════════════════════════════════
# PLANNING STATUS — MANDATORY CHECK BEFORE ANY WORK
# ═══════════════════════════════════════════════════════════════
planning_status:
  current_stage: "{REQUIREMENTS | MASTER_PLAN | PHASE_DOCUMENTS | FEATURE_DOCUMENTS | PLAN_VALIDATION | IMPLEMENTATION}"
  implementation_authorized: false  # Set to true ONLY after Gate 5 passes
  
  gate_1_requirements: {NOT_STARTED | IN_PROGRESS | COMPLETE}
  gate_2_master_plan: {NOT_STARTED | IN_PROGRESS | COMPLETE}
  gate_3_phase_docs: {NOT_STARTED | IN_PROGRESS | COMPLETE}
  gate_4_feature_docs: {NOT_STARTED | IN_PROGRESS | COMPLETE}
  gate_5_validation: {NOT_STARTED | IN_PROGRESS | COMPLETE}
```

### Planning Stage Reminder

```
╔═══════════════════════════════════════════════════════════════╗
║  🔒 IMPLEMENTATION IS LOCKED UNTIL ALL GATES PASS 🔒         ║
╠═══════════════════════════════════════════════════════════════╣
║  If implementation_authorized = false:                        ║
║  - You CANNOT write code                                      ║
║  - You CANNOT create scripts                                  ║
║  - You MUST complete planning first                           ║
║                                                               ║
║  Planning Order: Requirements → Master Plan → Phases →        ║
║                  Features → Validation → THEN Implementation  ║
╚═══════════════════════════════════════════════════════════════╝
```

---

## Project Quick Reference

| Field | Value |
|-------|-------|
| **Project** | {name} |
| **Type** | {type} |
| **Primary Language** | {language} |
| **Framework** | {framework} |
| **Current Stage** | {REQUIREMENTS / MASTER_PLAN / PHASE_DOCUMENTS / FEATURE_DOCUMENTS / PLAN_VALIDATION / IMPLEMENTATION} |
| **Implementation Authorized** | {NO / YES} |
| **Current Phase** | {P# or "N/A - Planning"} |
| **Current Status** | {status} |

---

## Known Methods Catalog

| Method | File | Purpose | Parameters | Returns | Added |
|--------|------|---------|------------|---------|-------|
| `{methodName()}` | {path} | {purpose} | {params} | {return} | {date} |

---

## Known Patterns

| Pattern | Description | Example Usage | Added |
|---------|-------------|---------------|-------|
| {Pattern Name} | {description} | {example} | {date} |

---

## Project Gotchas

| Gotcha | Impact | Solution | Discovered |
|--------|--------|----------|------------|
| {gotcha} | {impact} | {solution} | {date} |

---

## Architecture Decisions

| Decision | Reason | Impact | Date |
|----------|--------|--------|------|
| {decision} | {why} | {impact} | {date} |

---

## Common Dependencies

| Module | Used By | Purpose | Critical |
|--------|---------|---------|----------|
| {module} | {components} | {purpose} | {YES/NO} |

---

## Naming Conventions

| Element | Convention | Example |
|---------|------------|---------|
| Classes | {convention} | {example} |
| Methods | {convention} | {example} |
| Files | {convention} | {example} |
| Namespaces | {convention} | {example} |

---

## Integration Points

| Integration | Type | Status | Notes |
|-------------|------|--------|-------|
| {system} | {type} | {status} | {notes} |

---

## Session History

### Session {N} — {YYYY-MM-DD}

**Focus**: {what was worked on}

**Tasks Completed**:
- {P#.F#.T#} — {title}

**Methods Created/Modified**:
- `{method()}` — {purpose}

**Patterns Discovered**:
- {pattern}

**Gotchas Found**:
- {gotcha}

**Key Learnings**:
- {learning}

**Handoff**: {YES/NO — reason}

---

### Session {N-1} — {date}
_(Previous sessions follow same format)_

---

## Gap History

| Gap ID | Session | Resolution | Notes |
|--------|---------|------------|-------|
| GAP-{N} | {session} | {how resolved} | {notes} |

---

## Context Management Notes

| Session | Start Context | End Context | Handoff? |
|---------|---------------|-------------|----------|
| {N} | {%} | {%} | {YES/NO} |

---

## Files Modified Log

| Date | File | Change Type | Summary |
|------|------|-------------|---------|
| {date} | {path} | {Created/Modified} | {summary} |

---

## Reminders for Future Sessions

- {Important reminder 1}
- {Important reminder 2}

---

**Template Version**: 4.0
**Framework**: Vexstorm Pattern Framework v2
**©2026 Vexstorm Studios – All Rights Reserved**
