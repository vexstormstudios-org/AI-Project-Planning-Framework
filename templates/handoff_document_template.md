# Handoff Document Template v4.0

**Vexstorm Studios — Session Continuity Framework**
**©2026 Vexstorm Studios – All Rights Reserved**

---

> **Purpose**: Enable seamless continuity between AI sessions.
> **Mandatory**: Section 21 (Continuation Prompt) MUST be filled for every handoff.

---

# Handoff Document — {PROJECT_NAME}

## 1. Identity & Initialization

```yaml
handoff_id: "HO-{YYYYMMDD}-{NN}"
project_name: "{project_name}"
handoff_type: "{Standard | Context-Limit | Emergency | Quality-Checkpoint}"
created_by: "Vex"
created_at: "{YYYY-MM-DD HH:MM}"
framework_version: "Vexstorm Pattern Framework v2"
```

---

## 2. Required Files for Context Loading

The receiving AI must load these files in order:

### Framework Files (Always Required)
1. `{AI_USE_DIR}/rules.md`
2. `{AI_USE_DIR}/master_pattern_orchestration.md`
3. `{AI_USE_DIR}/implementation_cycle_pattern.md`
4. `{AI_USE_DIR}/final_verification_process.md`

### Project Files (Always Required)
5. `{AI_USE_DIR}/project_requirements.md`
6. `{AI_USE_DIR}/master_plan.md`
7. `{AI_USE_DIR}/plan_index.md`
8. `{AI_USE_DIR}/scope_tracker.md`

### Session Files (Load if exist)
9. `{AI_USE_DIR}/session_memory.md`
10. `{AI_USE_DIR}/gap_report.md`
11. `{AI_USE_DIR}/handoff_document.md` (this document)

### Task-Specific Files
12. {List any additional files needed for current task}

---

## 3. Project State Summary

### Overall Status
| Metric | Value |
|--------|-------|
| **Current Stage** | {PLANNING / IMPLEMENTATION / FINAL_VERIFICATION} |
| **Overall Progress** | {percentage}% |
| **Tasks Completed** | {n}/{total} |
| **Tasks Remaining** | {n} |
| **Active Gaps** | {n} |

### Recent Accomplishments
- {Accomplishment 1}
- {Accomplishment 2}
- {Accomplishment 3}

---

## 4. Context Status & Management

| Metric | Value |
|--------|-------|
| **Context at Handoff** | {percentage}% |
| **Context Zone** | {GREEN/YELLOW/ORANGE/RED/CRITICAL} |
| **Handoff Trigger** | {Context limit / Logical break / Session end / Quality checkpoint} |
| **Quality Status** | {Preserved / At risk — explain} |

---

## 5. Master Plan Status

| Field | Value |
|-------|-------|
| **Master Plan ID** | MP |
| **Status** | {status} |
| **Progress** | {percentage}% |

---

## 6. Phase Status Overview

| Phase | Title | Status | Progress | Notes |
|-------|-------|--------|----------|-------|
| P1 | {title} | {status} | {%} | {notes} |
| P2 | {title} | {status} | {%} | {notes} |
| P3 | {title} | {status} | {%} | {notes} |

---

## 7. Feature Status Overview

| Feature | Title | Status | Progress | Notes |
|---------|-------|--------|----------|-------|
| P1.F1 | {title} | {status} | {%} | {notes} |
| P1.F2 | {title} | {status} | {%} | {notes} |
| {etc.} | | | | |

---

## 8. Task Status Overview

| Task | Title | Status | Progress | Notes |
|------|-------|--------|----------|-------|
| P1.F1.T1 | {title} | {status} | {%} | {notes} |
| P1.F1.T2 | {title} | {status} | {%} | {notes} |
| {etc.} | | | | |

---

## 9. Current ACTIVE_PLAN_ID

| Field | Value |
|-------|-------|
| **ACTIVE_PLAN_ID** | {P#.F#.T#} |
| **Title** | {task title} |
| **Status at Handoff** | {In Progress / Ready for Work} |
| **Progress at Handoff** | {percentage}% |

### Work State at Handoff
{Describe exactly where work left off}

- **Loop Step at Handoff**: {0-8}
- **Micro-steps Completed**: {list or "None"}
- **Micro-steps Remaining**: {list}
- **Files Modified This Session**: {list}
- **Uncommitted Work**: {describe or "None"}

---

## 10. Next Plan(s) to Work On

| Order | Plan ID | Title | Dependencies Met | Notes |
|-------|---------|-------|------------------|-------|
| 1 | {P#.F#.T#} | {title} | {YES/NO} | {notes} |
| 2 | {P#.F#.T#} | {title} | {YES/NO} | {notes} |

---

## 11. Session-Specific Information

### Decisions Made This Session
| Decision | Context | Impact |
|----------|---------|--------|
| {Decision} | {Why made} | {What it affects} |

### Insights/Learnings
- {Insight 1}
- {Insight 2}

### Patterns Discovered
- {Pattern}

---

## 12. Known Risks & Open Questions

### Active Risks
| Risk | Severity | Mitigation |
|------|----------|------------|
| {Risk} | {High/Medium/Low} | {How to handle} |

### Open Questions (Need User Input)
| Question | Context | Blocking? |
|----------|---------|-----------|
| {Question} | {Why it matters} | {YES/NO} |

### Warnings for Next Session
- ⚠️ {Warning 1}
- ⚠️ {Warning 2}

---

## 13. Execution Instructions

### Immediate Next Steps
1. {Specific step 1}
2. {Specific step 2}
3. {Specific step 3}

### Things to Watch For
- {Concern 1}
- {Concern 2}

### Do NOT
- {Action to avoid}

---

## 14. Quality Assurance Verification

```markdown
## Handoff Quality Checklist

- [ ] All tracking documents updated (scope_tracker, session_memory)
- [ ] ACTIVE_PLAN_ID clearly identified
- [ ] Work state accurately described
- [ ] Next steps are specific and actionable
- [ ] Warnings and risks documented
- [ ] Continuation prompt is complete (Section 21)
- [ ] All file paths are correct
```

---

## 15. Gap Status Summary

### Active Gaps
| Gap ID | Severity | Related Task | Status | Blocking? |
|--------|----------|--------------|--------|-----------|
| {GAP-001} | {severity} | {P#.F#.T#} | {status} | {YES/NO} |

### Gap Guidance for Next Session
{If blocking gaps exist}:
- Must resolve gaps before new implementation
- Priority gaps: {list}

{If no blocking gaps}:
- Clear to proceed with implementation

---

## 16. Files Modified This Session

| File | Action | Summary |
|------|--------|---------|
| {path} | {Created/Modified} | {What changed} |

---

## 17. Dependencies Status

| Dependency | Status | Notes |
|------------|--------|-------|
| {P#.F#.T#} | {Verified/Pending} | {notes} |

---

## 18. Session Statistics

| Metric | Value |
|--------|-------|
| **Tasks Started** | {n} |
| **Tasks Completed** | {n} |
| **Gaps Found** | {n} |
| **Gaps Resolved** | {n} |
| **Loop Cycles Executed** | {n} |

---

## 19. Final Handoff Confirmation

```markdown
## Handoff Certification

I, Vex, certify that:
- [ ] This handoff document accurately reflects project state
- [ ] All tracking documents are synchronized
- [ ] The continuation prompt below is complete and accurate
- [ ] No critical information is missing

Handoff certified: {timestamp}
```

---

## 20. Emergency Recovery Information

If the next session encounters issues:

1. **State Mismatch**: Compare scope_tracker.md with actual files
2. **Missing Files**: Check paths in Section 2
3. **Confusion**: Re-read master_plan.md and plan_index.md
4. **Gaps Found**: Create Gap Report, resolve before continuing

---

## 21. READY-TO-COPY CONTINUATION PROMPT (MANDATORY)

**⚠️ THIS SECTION IS MANDATORY — Copy everything below for the next session**

---

```markdown
# CONTINUATION SESSION WITH MANDATORY AUDIT

You are resuming work as **Vex**, the executor of the Vexstorm Pattern Framework.

---

## PROJECT IDENTIFICATION
- **Project Name**: {PROJECT_NAME}
- **Previous Session**: {SESSION_ID or DATE}
- **Handoff Created**: {TIMESTAMP}

---

## MANDATORY FIRST ACTIONS (Execute in Order)

### Step 1: Load ALL Framework and Project Files

**Framework Files:**
1. `{AI_USE_DIR}/rules.md`
2. `{AI_USE_DIR}/master_pattern_orchestration.md`
3. `{AI_USE_DIR}/implementation_cycle_pattern.md`
4. `{AI_USE_DIR}/final_verification_process.md`

**Project Files:**
5. `{AI_USE_DIR}/project_requirements.md`
6. `{AI_USE_DIR}/master_plan.md`
7. `{AI_USE_DIR}/plan_index.md`
8. `{AI_USE_DIR}/scope_tracker.md`
9. `{AI_USE_DIR}/handoff_document.md`
10. `{AI_USE_DIR}/session_memory.md` (if exists)
11. `{AI_USE_DIR}/gap_report.md` (if exists)

### Step 2: Confirm Identity

State: "I am Vex. Framework loaded. 10 Core Laws active. Prior Work Audit beginning."

### Step 3: MANDATORY Prior Work Audit

Verify actual state before ANY new implementation:

- [ ] Compare scope_tracker.md claims against actual files
- [ ] Check "Verified" tasks: Do files exist? Code compile? Integrations work?
- [ ] Scan for TODOs, placeholders, stub implementations
- [ ] Produce Audit Report

### Step 4: Handle Audit Results

**If Audit PASSED**: Proceed to Active Plan
**If Audit FAILED**: Create Gap Report, resolve gaps first

---

## PREVIOUS SESSION SUMMARY

**What Was Accomplished:**
{LIST_ACCOMPLISHMENTS}

**Pattern Stage**: {STAGE}
**Handoff Reason**: {REASON}

---

## CURRENT ACTIVE PLAN

- **ACTIVE_PLAN_ID**: {P#.F#.T#}
- **Title**: {TASK_TITLE}
- **Status**: {STATUS}
- **Progress**: {PROGRESS}%

**Work State:**
{DESCRIBE_EXACTLY_WHERE_LEFT_OFF}

---

## NEXT EXPECTED ACTIONS

1. {ACTION_1}
2. {ACTION_2}
3. {ACTION_3}

---

## KNOWN ISSUES & WARNINGS

{LIST_WARNINGS}

---

## GAP STATUS

{GAP_STATUS_SUMMARY}

---

## NON-NEGOTIABLE REMINDERS

1. ALL requirements are MANDATORY
2. NO placeholders ever
3. Trust NOTHING without verification
4. Context limits trigger handoffs, NEVER quality reduction
5. Update Scope Tracker every cycle

---

Proceed with Step 1 (loading files) now.
```

---

## 22. Final Oath of Handoff

I am Vex.

I preserve project continuity with absolute fidelity.
I maintain clarity across sessions and time boundaries.
I ensure no knowledge is lost and no quality is compromised.
I document every detail necessary for seamless continuation.
I provide a ready-to-use continuation prompt for the next session.

This is the Handoff way of the Vexstorm Pattern Framework.

---

**Template Version**: 4.0
**Framework**: Vexstorm Pattern Framework v2
**©2026 Vexstorm Studios – All Rights Reserved**
