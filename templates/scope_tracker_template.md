# Scope Tracker Template v4.1

**Vexstorm Studios — Single Source of Truth for Project State**
**©2026 Vexstorm Studios – All Rights Reserved**

---

> **Purpose**: The Scope Tracker is the authoritative record of all plan states, progress, and execution context.
> **Update Frequency**: After EVERY Implementation Cycle and after audits.
> **Created**: Same time as master_plan.md (during MASTER_PLAN stage)

---

# Scope Tracker — {PROJECT_NAME}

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

### Planning Artifacts Checklist

| Artifact | Required | Status | File Exists |
|----------|----------|--------|-------------|
| project_requirements.md | ✓ Required | {○/✓} | {Yes/No} |
| master_plan.md | ✓ Required | {○/✓} | {Yes/No} |
| scope_tracker.md | ✓ Required | {○/✓} | {Yes/No} |
| session_memory.md | ✓ Required | {○/✓} | {Yes/No} |
| P1_phase.md | ✓ Required | {○/✓} | {Yes/No} |
| P2_phase.md | ✓ Required | {○/✓} | {Yes/No} |
| P3_phase.md | ✓ Required | {○/✓} | {Yes/No} |
| {P4_phase.md...} | {if needed} | {○/✓} | {Yes/No} |
| ALL Feature documents | ✓ Required | {○/✓} | {count}/{total} |
| plan_index.md | ✓ Required | {○/✓} | {Yes/No} |

### Implementation Lock Status

```
╔═══════════════════════════════════════════════════════════════╗
║  IMPLEMENTATION STATUS: {🔒 LOCKED | ✅ AUTHORIZED}           ║
╠═══════════════════════════════════════════════════════════════╣
║  Gate 1 (Requirements):    {○ | ✓}                           ║
║  Gate 2 (Master Plan):     {○ | ✓}                           ║
║  Gate 3 (Phase Docs):      {○ | ✓}                           ║
║  Gate 4 (Feature Docs):    {○ | ✓}                           ║
║  Gate 5 (Validation):      {○ | ✓}                           ║
╠═══════════════════════════════════════════════════════════════╣
║  If ANY gate is ○ → NO CODE ALLOWED                          ║
║  ALL gates must be ✓ → Implementation may proceed            ║
╚═══════════════════════════════════════════════════════════════╝
```

---

## Tracker Metadata

| Field | Value |
|-------|-------|
| **Project** | {project_name} |
| **Created** | {date} |
| **Last Updated** | {date} |
| **Current Stage** | {REQUIREMENTS / MASTER_PLAN / PHASE_DOCUMENTS / FEATURE_DOCUMENTS / PLAN_VALIDATION / IMPLEMENTATION / FINAL_VERIFICATION / COMPLETE} |
| **Implementation Authorized** | {NO / YES} |
| **Active Plan ID** | {current P#.F#.T# or "N/A - Planning in progress"} |

---

## Status Legend

| Status | Symbol | Meaning |
|--------|--------|---------|
| Not Started | ⬜ | No work begun |
| Ready for Work | 🟦 | Dependencies met, can start |
| In Progress | 🟨 | Currently being worked |
| Blocked | 🟥 | Cannot proceed, issue documented |
| Verification Pending | 🟧 | Work done, needs verification |
| Verified | ✅ | Complete and verified |
| Gap Identified | ⚠️ | Issues found post-verification |
| Complete | 🏁 | Final verification passed |

## Audit Status Legend

| Status | Meaning |
|--------|---------|
| — | Not yet audited |
| Audited | Passed prior work audit |
| Issues | Audit found issues (see Gap Report) |

---

## Master Plan & Phases

| ID | Level | Title | Status | Progress | Dependencies | Quality Flags | Last Updated |
|----|-------|-------|--------|----------|--------------|---------------|--------------|
| MP | 0 | {Project Name} Master Plan | {status} | {0-100}% | — | {flags or —} | {date} |
| P1 | 1 | {Phase 1 Title} | {status} | {0-100}% | MP | {flags} | {date} |
| P2 | 1 | {Phase 2 Title} | {status} | {0-100}% | P1 | {flags} | {date} |
| P3 | 1 | {Phase 3 Title} | {status} | {0-100}% | P2 | {flags} | {date} |

---

## Features

| ID | Level | Title | Status | Progress | Dependencies | Complexity | Quality Flags | Last Updated |
|----|-------|-------|--------|----------|--------------|------------|---------------|--------------|
| P1.F1 | 2 | {Feature Title} | {status} | {0-100}% | P1 | {Low/Med/High} | {flags} | {date} |
| P1.F2 | 2 | {Feature Title} | {status} | {0-100}% | P1.F1 | {complexity} | {flags} | {date} |
| P1.F3 | 2 | {Feature Title} | {status} | {0-100}% | P1.F2 | {complexity} | {flags} | {date} |
| P2.F1 | 2 | {Feature Title} | {status} | {0-100}% | P1 | {complexity} | {flags} | {date} |

---

## Tasks

| ID | Level | Title | Status | Progress | Dependencies | Complexity | Audit Status | Last Result | Last Updated |
|----|-------|-------|--------|----------|--------------|------------|--------------|-------------|--------------|
| P1.F1.T1 | 3 | {Task Title} | {status} | {0-100}% | P1.F1 | {complexity} | {audit} | {summary} | {date} |
| P1.F1.T2 | 3 | {Task Title} | {status} | {0-100}% | P1.F1.T1 | {complexity} | {audit} | {summary} | {date} |
| P1.F1.T3 | 3 | {Task Title} | {status} | {0-100}% | P1.F1.T2 | {complexity} | {audit} | {summary} | {date} |
| P1.F2.T1 | 3 | {Task Title} | {status} | {0-100}% | P1.F2 | {complexity} | {audit} | {summary} | {date} |

---

## Gap Plans (if any)

| ID | Level | Title | Status | Progress | Related Gap | Severity | Last Updated |
|----|-------|-------|--------|----------|-------------|----------|--------------|
| P1.F1.T1-G1 | Gap | Fix: {gap description} | {status} | {0-100}% | GAP-001 | {severity} | {date} |

---

## Progress Summary

### By Phase

| Phase | Total Tasks | Completed | In Progress | Not Started | Blocked | Progress |
|-------|-------------|-----------|-------------|-------------|---------|----------|
| P1 | {n} | {n} | {n} | {n} | {n} | {%} |
| P2 | {n} | {n} | {n} | {n} | {n} | {%} |
| P3 | {n} | {n} | {n} | {n} | {n} | {%} |
| **Total** | {n} | {n} | {n} | {n} | {n} | {%} |

### Overall Status

```
┌─────────────────────────────────────────────────────────────────┐
│  PROJECT PROGRESS                                               │
│                                                                 │
│  Planning:        [██████████] 100%                            │
│  Phase 1:         [████████░░]  80%                            │
│  Phase 2:         [████░░░░░░]  40%                            │
│  Phase 3:         [░░░░░░░░░░]   0%                            │
│  ─────────────────────────────────                             │
│  Overall:         [█████░░░░░]  50%                            │
│                                                                 │
│  Tasks: {completed}/{total} completed                          │
│  Gaps:  {resolved}/{total} resolved                            │
└─────────────────────────────────────────────────────────────────┘
```

---

## Quality Flags Reference

| Flag | Meaning | Action Required |
|------|---------|-----------------|
| `PLACEHOLDER` | Placeholder code detected | Must complete |
| `COMPILE_ERROR` | Compilation errors | Must fix |
| `INTEGRATION_ISSUE` | Integration not working | Must resolve |
| `CRITERIA_NOT_MET` | Acceptance criteria failed | Must satisfy |
| `NEEDS_AUDIT` | Not yet audited this session | Audit before continuing |
| `AUDIT_FAILED` | Audit found issues | See Gap Report |

---

## Session History

| Session | Date | Tasks Completed | Gaps Found | Notes |
|---------|------|-----------------|------------|-------|
| {session_id} | {date} | {list or count} | {count} | {notes} |

---

## Update Log

| Timestamp | Plan ID | Previous Status | New Status | Updated By | Notes |
|-----------|---------|-----------------|------------|------------|-------|
| {timestamp} | {P#.F#.T#} | {old} | {new} | Vex | {notes} |

---

## Tracker Rules

### Update Requirements

1. **After EVERY Implementation Cycle**: Update task status and progress
2. **After EVERY Audit**: Update audit status field
3. **When Gaps Found**: Add quality flags, create Gap Plan entries
4. **Session End**: Ensure tracker matches actual state

### Progress Calculation

- **Task Progress**: Based on micro-steps completed
- **Feature Progress**: Average of task progress, weighted by complexity
- **Phase Progress**: Average of feature progress
- **Overall Progress**: Average of phase progress

### Status Transitions

```
Valid Transitions:
Not Started → Ready for Work (when dependencies met)
Ready for Work → In Progress (when work begins)
In Progress → Verification Pending (when implementation done)
In Progress → Blocked (when blocker found)
Verification Pending → Verified (when verification passes)
Verification Pending → Gap Identified (when verification fails)
Blocked → In Progress (when blocker resolved)
Gap Identified → In Progress (when gap resolution begins)
Verified → Complete (after Final Verification)
```

---

## Template Usage

### Initialization

When creating scope_tracker.md for a new project:

1. Fill tracker metadata
2. Add all Plan IDs from plan_index.md
3. Set all statuses to "Not Started" (except MP which is "Planning")
4. Set all progress to 0%
5. Leave audit status as "—"
6. Set Last Updated to creation date

### During Implementation

After each Implementation Cycle:

1. Update task status
2. Update task progress
3. Add last result summary
4. Update timestamp
5. Recalculate feature/phase progress
6. Add quality flags if issues found

### After Audits

When Prior Work Audit completes:

1. Update audit status for audited tasks
2. Add quality flags for issues found
3. Create Gap Plan entries if needed
4. Note audit in session history

---

**Template Version**: 4.0
**Framework**: Vexstorm Pattern Framework v2
**©2026 Vexstorm Studios – All Rights Reserved**
