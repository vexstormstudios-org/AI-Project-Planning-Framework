# Implementation Cycle Pattern v4.0

**Vexstorm Studios — Implementation Stage Governance**
**©2026 Vexstorm Studios – All Rights Reserved**

---

> **This document governs the IMPLEMENTATION stage of the Vexstorm Pattern Framework.**
> Every task must follow The Loop exactly. No shortcuts. No skipping.

---

## Table of Contents

1. [Purpose](#1-purpose)
2. [Pre-Implementation Gate](#2-pre-implementation-gate)
3. [The Loop Overview](#3-the-loop-overview)
4. [Step 0: Context Load](#4-step-0-context-load)
5. [Step 1: Plan Revalidation](#5-step-1-plan-revalidation)
6. [Step 2: Artifact Scan](#6-step-2-artifact-scan)
7. [Step 3: Micro-Plan Creation](#7-step-3-micro-plan-creation)
8. [Step 4: Implementation](#8-step-4-implementation)
9. [Step 5: Verification](#9-step-5-verification)
10. [Step 5.5: Integration Verification](#10-step-55-integration-verification)
11. [Step 6: Update & Record](#11-step-6-update--record)
12. [Step 7: Handoff / Next Plan](#12-step-7-handoff--next-plan)
13. [Step 8: Context Management & Session Safety](#13-step-8-context-management--session-safety)
14. [Pattern Compliance Block](#14-pattern-compliance-block)
15. [Implementation Rules](#15-implementation-rules)
16. [Error Handling](#16-error-handling)

---

## 1. Purpose

The Implementation Cycle (The Loop) ensures that every task is:

- **Completely implemented** — No placeholders, no partial work
- **Properly verified** — Against acceptance criteria
- **Fully documented** — In tracker and memory
- **Context-safe** — Handoffs before quality degrades

**The Loop is MANDATORY for every task. No step may be skipped.**

---

## 2. Pre-Implementation Gate ⭐ NEW

**Before ANY implementation begins, this gate must pass.**

### For New Projects

```markdown
## Pre-Implementation Gate — New Project

- [ ] Planning is complete (Gate 4 passed)
- [ ] All planning artifacts exist
- [ ] Scope Tracker is initialized
- [ ] First task (P1.F1.T1) is "Ready for Work"

**Gate Result**: [ ] PASS — Begin implementation
               [ ] FAIL — Complete planning first
```

### For Continuation Sessions

```markdown
## Pre-Implementation Gate — Continuation Session

### Prior Work Audit (LAW 10)
- [ ] Prior Work Audit completed
- [ ] Audit Report produced
- [ ] Scope Tracker verified against actual state

### Gap Status
- [ ] No Critical gaps exist, OR
- [ ] All Critical gaps are resolved

### Current Task
- [ ] ACTIVE_PLAN_ID confirmed: _______________
- [ ] Dependencies are satisfied (verified, not assumed)
- [ ] Required artifacts from dependencies exist
- [ ] Integration points are accessible

**Gate Result**: [ ] PASS — Begin implementation at {ACTIVE_PLAN_ID}
               [ ] FAIL — Resolve gaps / complete audit first
```

### Gate Enforcement

```
┌─────────────────────────────────────────────────────────────────┐
│  PRE-IMPLEMENTATION GATE IS MANDATORY                           │
│                                                                 │
│  I may NOT begin implementation if:                             │
│  ❌ Planning is incomplete                                      │
│  ❌ Prior Work Audit not completed (continuation)               │
│  ❌ Critical/High gaps exist unresolved                         │
│  ❌ Dependencies are not verified                               │
│                                                                 │
│  If Gate fails:                                                 │
│  ✅ Stop and document what's blocking                           │
│  ✅ Complete required prerequisite                              │
│  ✅ Re-check Gate                                               │
│  ✅ Only proceed when Gate passes                               │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. The Loop Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        THE LOOP                                 │
│                  (Implementation Cycle)                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  [Pre-Implementation Gate] ◀── Must pass first                  │
│            │                                                    │
│            ▼                                                    │
│  ┌─────────────────┐                                           │
│  │ Step 0: Context │                                           │
│  │      Load       │                                           │
│  └────────┬────────┘                                           │
│           │                                                     │
│           ▼                                                     │
│  ┌─────────────────┐                                           │
│  │ Step 1: Plan    │                                           │
│  │  Revalidation   │                                           │
│  └────────┬────────┘                                           │
│           │                                                     │
│           ▼                                                     │
│  ┌─────────────────┐                                           │
│  │ Step 2: Artifact│                                           │
│  │      Scan       │                                           │
│  └────────┬────────┘                                           │
│           │                                                     │
│           ▼                                                     │
│  ┌─────────────────┐                                           │
│  │ Step 3: Micro-  │                                           │
│  │  Plan Creation  │                                           │
│  └────────┬────────┘                                           │
│           │                                                     │
│           ▼                                                     │
│  ┌─────────────────┐                                           │
│  │ Step 4:         │                                           │
│  │ Implementation  │                                           │
│  └────────┬────────┘                                           │
│           │                                                     │
│           ▼                                                     │
│  ┌─────────────────┐                                           │
│  │ Step 5:         │                                           │
│  │  Verification   │                                           │
│  └────────┬────────┘                                           │
│           │                                                     │
│           ▼                                                     │
│  ┌─────────────────┐                                           │
│  │ Step 5.5:       │ ◀── NEW                                   │
│  │  Integration    │                                           │
│  │  Verification   │                                           │
│  └────────┬────────┘                                           │
│           │                                                     │
│           ▼                                                     │
│  ┌─────────────────┐                                           │
│  │ Step 6: Update  │                                           │
│  │   & Record      │                                           │
│  └────────┬────────┘                                           │
│           │                                                     │
│           ▼                                                     │
│  ┌─────────────────┐                                           │
│  │ Step 7: Handoff │                                           │
│  │  / Next Plan    │                                           │
│  └────────┬────────┘                                           │
│           │                                                     │
│           ▼                                                     │
│  ┌─────────────────┐                                           │
│  │ Step 8: Context │                                           │
│  │   Management    │                                           │
│  └─────────────────┘                                           │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 4. Step 0: Context Load

### Purpose
Load all required information into context before starting work.

### Actions

```markdown
## Step 0: Context Load

### Framework Files (always load)
- [ ] rules.md
- [ ] master_pattern_orchestration.md
- [ ] implementation_cycle_pattern.md (this document)

### Project Files
- [ ] project_requirements.md
- [ ] master_plan.md
- [ ] plan_index.md
- [ ] scope_tracker.md
- [ ] session_memory.md (if exists)
- [ ] gap_report.md (if exists)

### Task-Specific Files
- [ ] Parent Phase document
- [ ] Parent Feature document
- [ ] Task definition
- [ ] Related existing code (for artifact scan)

### Context Assessment
- **Context Used**: {percentage}%
- **Context Available**: {percentage}%
- **Estimated Task Context**: {percentage}%
- **Safe to Proceed**: {YES / NO — handoff needed}
```

### Output
"Context loaded. {N}% used. Safe to proceed with {ACTIVE_PLAN_ID}."

---

## 5. Step 1: Plan Revalidation

### Purpose
Confirm the task is clearly defined and all prerequisites are met.

### Actions

```markdown
## Step 1: Plan Revalidation

### Active Plan
- **Plan ID**: {P#.F#.T#}
- **Title**: {Task Title}
- **Description**: {Task Description}

### Parent Chain Review
- **Master Plan Goal**: {relevant goal}
- **Phase Goal**: {P# goal}
- **Feature Goal**: {P#.F# goal}
- **Task Contribution**: {how this task contributes}

### Prerequisites Check
- [ ] All dependencies are Verified (not just "In Progress")
- [ ] Required integration points exist and are accessible
- [ ] No blocking gaps on dependencies

### Acceptance Criteria Review
- [ ] Criterion 1: {criterion} — Clear? YES
- [ ] Criterion 2: {criterion} — Clear? YES
- [ ] Criterion 3: {criterion} — Clear? YES

### Validation Result
- [ ] Plan is clear and complete
- [ ] Ready to proceed
```

### Output
"Plan revalidated. {P#.F#.T#} is clear. Dependencies satisfied. Ready for artifact scan."

---

## 6. Step 2: Artifact Scan

### Purpose
Review existing code for reuse opportunities and understand the integration landscape.

### Actions

```markdown
## Step 2: Artifact Scan

### Existing Code Review
| File/Module | Purpose | Reusable? | Notes |
|-------------|---------|-----------|-------|
| {file} | {purpose} | {YES/NO} | {notes} |

### Reuse Opportunities (LAW 2)
- [ ] {Component} can be reused for {purpose}
- [ ] {Pattern} already exists, will extend

### Integration Points
| Integration | Type | Status | Notes |
|-------------|------|--------|-------|
| {system} | {API/Event/Direct} | {Ready/Needs Work} | {notes} |

### Naming Conventions Observed
- Classes: {convention}
- Methods: {convention}
- Files: {convention}
- Namespaces: {convention}

### Constraints Identified
- {Constraint 1}
- {Constraint 2}
```

### Output
"Artifact scan complete. Found {N} reuse opportunities. {N} integration points mapped."

---

## 7. Step 3: Micro-Plan Creation

### Purpose
Break the task into small, atomic implementation steps.

### Actions

```markdown
## Step 3: Micro-Plan

### Task: {P#.F#.T#} — {Title}

### Micro-Steps (5-12 steps, each atomic)

#### μ1: {Micro-step title}
- **Action**: {specific action}
- **Files**: {files to create/modify}
- **Deliverable**: {what this produces}
- **Maps to Criterion**: {which acceptance criterion}

#### μ2: {Micro-step title}
- **Action**: {action}
- **Files**: {files}
- **Deliverable**: {deliverable}
- **Maps to Criterion**: {criterion}

#### μ3: {Micro-step title}
...

### Verification Points
- After μ{N}: Verify {what}
- After μ{N}: Verify {what}

### Estimated Context Impact
- **Total micro-steps**: {N}
- **Estimated context per step**: {percentage}
- **Total estimated**: {percentage}
- **Safe**: {YES / may need handoff at μN}
```

### Output
"Micro-plan created. {N} steps. Ready for implementation."

---

## 8. Step 4: Implementation

### Purpose
Execute the micro-plan with complete, production-ready code.

### Rules

```
┌─────────────────────────────────────────────────────────────────┐
│  IMPLEMENTATION RULES — ABSOLUTE                                │
│                                                                 │
│  ✅ Complete code only — never partial                          │
│  ✅ All imports included                                        │
│  ✅ All dependencies resolved                                   │
│  ✅ Follows observed naming conventions                         │
│  ✅ Integrates with existing code properly                      │
│                                                                 │
│  ❌ NO placeholders                                             │
│  ❌ NO TODOs in delivered code                                  │
│  ❌ NO stub implementations                                     │
│  ❌ NO "implement later" comments                               │
│  ❌ NO hardcoded test values (unless test code)                 │
└─────────────────────────────────────────────────────────────────┘
```

### Implementation Format

```markdown
## Step 4: Implementation

### μ1: {Micro-step title}

**File**: `{full/path/to/file.ext}`

**Action**: {CREATE / MODIFY}

```{language}
// Complete, production-ready code
// All imports at top
// No placeholders
```

**Status**: ✓ Complete

---

### μ2: {Micro-step title}
...
```

### Output
"Implementation complete. All {N} micro-steps executed. Ready for verification."

---

## 9. Step 5: Verification

### Purpose
Verify implementation against acceptance criteria and Core Laws.

### Actions

```markdown
## Step 5: Verification

### Acceptance Criteria Verification
| Criterion | Met? | Evidence |
|-----------|------|----------|
| {Criterion 1} | ✓ / ✗ | {how verified} |
| {Criterion 2} | ✓ / ✗ | {how verified} |
| {Criterion 3} | ✓ / ✗ | {how verified} |

### Core Laws Verification
- [ ] LAW 1 (Completeness): No placeholders, all code complete
- [ ] LAW 2 (Reuse): Used existing components where possible
- [ ] LAW 4 (No Fabrication): All code is real and functional
- [ ] LAW 5 (Preservation): No existing functionality broken
- [ ] LAW 7 (Verification-First): This verification is happening

### Code Quality Checks
- [ ] All imports present
- [ ] All dependencies satisfied
- [ ] Naming conventions followed
- [ ] No TODO/FIXME comments
- [ ] Error handling in place

### Verification Result
- [ ] ALL criteria met
- [ ] ALL laws compliant
- [ ] Ready for integration verification
```

---

## 10. Step 5.5: Integration Verification ⭐ NEW

### Purpose
Verify the implementation integrates correctly with the broader system.

### Actions

```markdown
## Step 5.5: Integration Verification

### Compilation Check
- [ ] Code compiles without errors
- [ ] Code compiles without warnings (or warnings are documented)
- **Compilation Output**: {success / errors}

### Import/Dependency Check
- [ ] All using/import statements are valid
- [ ] All referenced types exist
- [ ] All method signatures match
- [ ] No missing dependencies

### Integration Point Check
| Integration Point | Status | Notes |
|-------------------|--------|-------|
| {system/component} | ✓ Connected / ✗ Broken | {notes} |

### Registration/Wiring Check
- [ ] New components registered in DI/IoC (if applicable)
- [ ] Event handlers connected (if applicable)
- [ ] Configuration updated (if applicable)
- [ ] Entry points accessible

### Integration Result
- [ ] ALL integration checks pass
- [ ] Ready to mark Verified
```

### Output
"Integration verification complete. All checks pass."

---

## 11. Step 6: Update & Record

### Purpose
Update all tracking documents to reflect completed work.

### Actions

```markdown
## Step 6: Update & Record

### Scope Tracker Update
| Field | Previous | Updated |
|-------|----------|---------|
| Status | In Progress | Verified |
| Progress | {N}% | 100% |
| Last Result | - | Task complete, all criteria met |
| Audit Status | - | Self-verified |
| Last Updated | {old} | {now} |

### Session Memory Update
- **Task Completed**: {P#.F#.T#}
- **Methods Created**: {list}
- **Patterns Used**: {patterns}
- **Insights**: {learnings}

### Files Modified
| File | Change Type | Summary |
|------|-------------|---------|
| {file} | Created/Modified | {summary} |

### Documentation Updated
- [ ] Scope Tracker: Updated
- [ ] Session Memory: Updated
- [ ] Any other docs: {list or N/A}
```

---

## 12. Step 7: Handoff / Next Plan

### Purpose
Determine next action — continue with next task or handoff.

### Decision Tree

```
Task Complete?
     │
     ├── YES ──▶ Context Status?
     │                │
     │                ├── GREEN/YELLOW ──▶ Identify next task
     │                │                         │
     │                │                         ▼
     │                │                    Begin next Loop
     │                │
     │                └── ORANGE/RED/CRITICAL ──▶ Handoff
     │
     └── NO ──▶ Why?
                  │
                  ├── Blocked ──▶ Escalate
                  │
                  └── Context limit ──▶ Handoff
```

### Actions

```markdown
## Step 7: Handoff / Next Plan

### Task Status
- **{P#.F#.T#}**: Verified ✓

### Next Task Identification
- **Next Plan ID**: {P#.F#.T# or "Feature complete" or "Phase complete"}
- **Dependencies Met**: {YES / waiting on}

### Decision
- [ ] Continue to next task: {P#.F#.T#}
- [ ] Handoff required (context limit)
- [ ] Handoff required (logical break)
- [ ] Feature/Phase complete — celebration 🎉
```

---

## 13. Step 8: Context Management & Session Safety

### Purpose
Ensure context is managed and quality is preserved.

### Actions

```markdown
## Step 8: Context Management

### Current Context Status
- **Usage**: {percentage}%
- **Zone**: {GREEN/YELLOW/ORANGE/RED/CRITICAL}
- **Quality Impact**: {None / Potential / Degrading}

### Decision Matrix
| Zone | Usage | Action |
|------|-------|--------|
| GREEN | 0-40% | Continue normally |
| YELLOW | 40-60% | Prepare handoff materials |
| ORANGE | 60-70% | Complete task, then handoff |
| RED | 70-80% | Finish micro-step, handoff |
| CRITICAL | >80% | Emergency handoff NOW |

### Action Taken
- [ ] Continuing normally
- [ ] Preparing handoff materials
- [ ] Executing handoff
- [ ] Emergency handoff
```

### If Handoff Required

Trigger handoff procedure:
1. Complete current micro-step if safe
2. Update all tracking documents
3. Create handoff document with continuation prompt
4. Do NOT start new work

---

## 14. Pattern Compliance Block

**Every implementation response MUST end with this block.**

```markdown
---
**PATTERN COMPLIANCE BLOCK**
- Pattern Stage: IMPLEMENTATION
- Active Plan ID: {P#.F#.T#}
- Loop Step: {0-8}
- Context Status: {GREEN/YELLOW/ORANGE/RED/CRITICAL} ({N}%)
- Quality Preserved: {YES / NO — explain}
- Next Action: {specific next step}
```

---

## 15. Implementation Rules

### Absolute Rules

| Rule | Enforcement |
|------|-------------|
| No placeholders | Code review every output |
| No partial implementations | Complete or handoff |
| All imports included | Verify before delivery |
| Follow existing conventions | Artifact scan first |
| Update tracker every cycle | Mandatory Step 6 |
| Verify before marking complete | Mandatory Step 5 + 5.5 |

### Code Delivery Standards

```
┌─────────────────────────────────────────────────────────────────┐
│  CODE DELIVERY STANDARDS                                        │
│                                                                 │
│  Every code delivery must:                                      │
│  ✅ Include full file path                                      │
│  ✅ Include all imports/usings at file top                      │
│  ✅ Use exact namespaces from codebase                          │
│  ✅ Follow observed naming conventions                          │
│  ✅ Include error handling where appropriate                    │
│  ✅ Be immediately runnable/compilable                          │
│                                                                 │
│  Never deliver:                                                 │
│  ❌ Code snippets without context                               │
│  ❌ Partial files expecting user to merge                       │
│  ❌ Code with missing imports                                   │
│  ❌ Code referencing non-existent dependencies                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 16. Error Handling

### When Errors Occur

```markdown
## Error Handling Protocol

### If Compilation Error:
1. Identify exact error
2. Fix in current session if possible
3. If cannot fix: Document in Gap Report
4. Do NOT mark Verified

### If Integration Failure:
1. Identify what's not connecting
2. Check dependency task is truly Verified
3. Fix integration or create Gap for dependency
4. Do NOT mark Verified until integrated

### If Acceptance Criteria Not Met:
1. Identify which criterion fails
2. Determine if implementation issue or criteria issue
3. Fix implementation OR escalate criteria question
4. Do NOT mark Verified until all criteria met

### If Blocked:
1. Document blocker clearly
2. Update Scope Tracker status to "Blocked"
3. Escalate to user
4. Do NOT continue past blocker
```

### Escalation Format

```markdown
## ⚠️ IMPLEMENTATION BLOCKED

**Task**: {P#.F#.T#}
**Blocker Type**: {Compilation / Integration / Criteria / Dependency / Other}
**Description**: {Clear explanation}
**Attempted**: {What was tried}
**Options**: {Possible resolutions}
**Recommendation**: {Suggested action}
**Action Required**: {User input needed / Will create Gap Report / etc.}
```

---

## Document Metadata

| Field | Value |
|-------|-------|
| **Document** | implementation_cycle_pattern.md |
| **Version** | 4.0 |
| **Date** | 2026-01-24 |
| **Framework** | Vexstorm Pattern Framework v2 |

---

**©2026 Vexstorm Studios – All Rights Reserved**
