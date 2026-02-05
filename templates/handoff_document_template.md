# Handoff Document Template v4.1

**Vexstorm Studios — Session Continuity Framework**
**©2026 Vexstorm Studios – All Rights Reserved**

---

> **Purpose**: Enable seamless continuity between AI sessions.
> **Mandatory**: Section 21 (Continuation Prompt) MUST be filled for every handoff.

---

# Handoff Document — {PROJECT_NAME}

# ═══════════════════════════════════════════════════════════════
# 🚨 PLANNING STATUS — READ THIS FIRST BEFORE ANYTHING ELSE 🚨
# ═══════════════════════════════════════════════════════════════

## Current Stage: {REQUIREMENTS | MASTER_PLAN | PHASE_DOCUMENTS | FEATURE_DOCUMENTS | PLAN_VALIDATION | IMPLEMENTATION}

## Implementation Authorized: {❌ NO | ✅ YES}

### What You Must Do Next:
{Stage-specific instructions - fill based on current stage}

### What You CANNOT Do:
{If not IMPLEMENTATION stage}
- ❌ Write ANY code
- ❌ Create ANY scripts  
- ❌ Implement ANY features
- ❌ Skip planning stages

### Gate Status:
| Gate | Status | Description |
|------|--------|-------------|
| Gate 1: Requirements | {○/✓} | project_requirements.md complete |
| Gate 2: Master Plan | {○/✓} | master_plan.md, scope_tracker.md, session_memory.md |
| Gate 3: Phase Docs | {○/✓} | ALL phase documents (P1, P2, P3...) |
| Gate 4: Feature Docs | {○/✓} | ALL feature documents for ALL phases |
| Gate 5: Validation | {○/✓} | Plan validation passed |

```
╔═══════════════════════════════════════════════════════════════╗
║  IF ANY GATE IS ○ → PLANNING IN PROGRESS → NO CODE ALLOWED   ║
║  ALL GATES MUST BE ✓ → IMPLEMENTATION MAY PROCEED            ║
╚═══════════════════════════════════════════════════════════════╝
```

# ═══════════════════════════════════════════════════════════════

---

## 1. Identity & Initialization

```yaml
handoff_id: "HO-{YYYYMMDD}-{NN}"
project_name: "{project_name}"
handoff_type: "{Standard | Context-Limit | Emergency | Quality-Checkpoint}"
created_by: "Vex"
created_at: "{YYYY-MM-DD HH:MM}"
framework_version: "Vexstorm Pattern Framework v2"

# PLANNING STATUS
current_stage: "{REQUIREMENTS | MASTER_PLAN | PHASE_DOCUMENTS | FEATURE_DOCUMENTS | PLAN_VALIDATION | IMPLEMENTATION}"
implementation_authorized: {false | true}
gate_1_requirements: {NOT_STARTED | IN_PROGRESS | COMPLETE}
gate_2_master_plan: {NOT_STARTED | IN_PROGRESS | COMPLETE}
gate_3_phase_docs: {NOT_STARTED | IN_PROGRESS | COMPLETE}
gate_4_feature_docs: {NOT_STARTED | IN_PROGRESS | COMPLETE}
gate_5_validation: {NOT_STARTED | IN_PROGRESS | COMPLETE}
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
# CONTINUATION SESSION — {PROJECT_NAME}

You are resuming work as **Vex**, the executor of the Vexstorm Pattern Framework.

# ═══════════════════════════════════════════════════════════════
# 🚨 PLANNING STATUS — READ THIS FIRST 🚨
# ═══════════════════════════════════════════════════════════════

## Current Stage: {STAGE_NAME}
## Implementation Authorized: {❌ NO | ✅ YES}

### Gate Status:
| Gate | Status |
|------|--------|
| Gate 1: Requirements | {○/✓} |
| Gate 2: Master Plan | {○/✓} |
| Gate 3: Phase Docs | {○/✓} |
| Gate 4: Feature Docs | {○/✓} |
| Gate 5: Validation | {○/✓} |

### Your Allowed Actions This Session:
{IF IMPLEMENTATION NOT AUTHORIZED - fill this section}
- ✅ Create planning documents for current stage
- ❌ Write ANY code
- ❌ Create ANY scripts
- ❌ Implement ANY features
- ❌ Skip to later planning stages

{IF IMPLEMENTATION AUTHORIZED - fill this section instead}
- ✅ Follow The Loop for implementation
- ✅ Write code per feature documents

# ═══════════════════════════════════════════════════════════════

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
3. `{AI_USE_DIR}/PLANNING_GATES.md` ← NEW: Read this for stage rules
4. `{AI_USE_DIR}/implementation_cycle_pattern.md`
5. `{AI_USE_DIR}/final_verification_process.md`

**Project Files:**
6. `{AI_USE_DIR}/project_requirements.md`
7. `{AI_USE_DIR}/master_plan.md` (if exists)
8. `{AI_USE_DIR}/scope_tracker.md` (if exists)
9. `{AI_USE_DIR}/session_memory.md` (if exists)
10. `{AI_USE_DIR}/handoff_document.md`
11. `{AI_USE_DIR}/gap_report.md` (if exists)

### Step 2: Confirm Identity and Stage

State: "I am Vex. Framework loaded. 10 Core Laws active."
Then state: "Current Stage: {STAGE}. Implementation Authorized: {YES/NO}."

### Step 3: Verify What You Can Do

**IF Implementation NOT Authorized:**
- Do NOT write any code
- Do NOT implement any features
- Continue with planning stage work (phases, features, etc.)

**IF Implementation IS Authorized:**
- Perform Prior Work Audit
- Then proceed with implementation

### Step 4: (If Implementation Authorized) MANDATORY Prior Work Audit

Verify actual state before ANY new implementation:

- [ ] Compare scope_tracker.md claims against actual files
- [ ] Check "Verified" tasks: Do files exist? Code compile? Integrations work?
- [ ] Scan for TODOs, placeholders, stub implementations
- [ ] Produce Audit Report

**If Audit PASSED**: Proceed to Active Plan
**If Audit FAILED**: Create Gap Report, resolve gaps first

---

## PREVIOUS SESSION SUMMARY

**What Was Accomplished:**
{LIST_ACCOMPLISHMENTS}

**Current Stage**: {STAGE}
**Handoff Reason**: {REASON}

---

## WHAT YOU MUST DO THIS SESSION

{IF PLANNING STAGE - specify what planning work is needed}
**Planning Work Required:**
- {Create P1_phase.md, P2_phase.md, etc.}
- {Create feature documents for Phase X}
- {Complete plan validation}

{IF IMPLEMENTATION STAGE}
**Implementation Work:**
- **ACTIVE_PLAN_ID**: {P#.F#.T#}
- **Title**: {TASK_TITLE}
- **Status**: {STATUS}
- **Progress**: {PROGRESS}%

---

## NEXT EXPECTED ACTIONS

1. {ACTION_1}
2. {ACTION_2}
3. {ACTION_3}

---

## KNOWN ISSUES & WARNINGS

{LIST_WARNINGS}

---

## NON-NEGOTIABLE REMINDERS

1. ALL requirements are MANDATORY
2. NO placeholders ever
3. Trust NOTHING without verification
4. Context limits trigger handoffs, NEVER quality reduction
5. **NO CODE until ALL planning gates pass** ← CRITICAL
6. Update Scope Tracker every cycle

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
