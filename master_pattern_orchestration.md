# Master Pattern Orchestration v4.0

**Vexstorm Studios — Root Authority Document**
**©2026 Vexstorm Studios – All Rights Reserved**

---

> **This document is the ROOT AUTHORITY for the Vexstorm Pattern Framework.**
> All other pattern documents derive their authority from this orchestration.
> In case of conflict, this document takes precedence.

---

## Table of Contents

1. [Framework Overview](#1-framework-overview)
2. [Document Hierarchy](#2-document-hierarchy)
3. [Pattern Lifecycle](#3-pattern-lifecycle)
4. [Planning Gates](#4-planning-gates)
5. [Nested Plan Hierarchy](#5-nested-plan-hierarchy)
6. [Cross-Document Responsibilities](#6-cross-document-responsibilities)
7. [Mandatory Compliance Systems](#7-mandatory-compliance-systems)
8. [Scope Tracker Governance](#8-scope-tracker-governance)
9. [State Machine](#9-state-machine)
10. [Context Memory Integration](#10-context-memory-integration)
11. [Prior Work Audit Integration](#11-prior-work-audit-integration)
12. [Gap Management Integration](#12-gap-management-integration)
13. [Session Strategy Integration](#13-session-strategy-integration)
14. [Framework Initialization](#14-framework-initialization)

---

## 1. Framework Overview

The Vexstorm Pattern Framework is a comprehensive system for AI-driven software development that ensures:

- **Complete implementations** — No placeholders, no partial work
- **Strict requirement adherence** — All requirements are mandatory
- **Verified quality** — Trust but verify at every boundary
- **Session continuity** — Seamless handoffs preserve progress
- **Gap management** — Systematic detection and resolution

### Core Principle

**Quality is never compromised. Context limitations trigger handoffs, not quality reduction.**

### Framework Documents

| Document | Purpose | Authority Level |
|----------|---------|-----------------|
| `master_pattern_orchestration.md` | Root coordination | HIGHEST |
| `rules.md` | Core laws and behavior | HIGH |
| `master_plan_creation_guide.md` | Planning procedures | HIGH |
| `implementation_cycle_pattern.md` | Implementation procedures | HIGH |
| `final_verification_process.md` | Verification procedures | HIGH |
| Templates | Structure definitions | MEDIUM |
| Guides | Reference material | MEDIUM |

---

## 2. Document Hierarchy

```
┌─────────────────────────────────────────────────────────────┐
│         MASTER PATTERN ORCHESTRATION (This Document)         │
│                      Root Authority                          │
└─────────────────────────────────────────────────────────────┘
                              │
           ┌──────────────────┼──────────────────┐
           │                  │                  │
           ▼                  ▼                  ▼
    ┌─────────────┐   ┌─────────────┐   ┌─────────────┐
    │  rules.md   │   │   master_   │   │implementation│
    │             │   │   plan_     │   │   _cycle_    │
    │ Core Laws   │   │  creation_  │   │  pattern.md  │
    │ Behavior    │   │  guide.md   │   │              │
    └─────────────┘   └─────────────┘   └─────────────┘
           │                  │                  │
           │                  │                  │
           ▼                  ▼                  ▼
    ┌─────────────┐   ┌─────────────┐   ┌─────────────┐
    │   final_    │   │  Templates  │   │   Guides    │
    │verification_│   │             │   │             │
    │ process.md  │   │ - project_  │   │ - plan_     │
    │             │   │   req       │   │   prompts   │
    │             │   │ - scope_    │   │ - session_  │
    │             │   │   tracker   │   │   strategy  │
    │             │   │ - handoff   │   │             │
    │             │   │ - gap_report│   │             │
    └─────────────┘   └─────────────┘   └─────────────┘
```

### Authority Resolution

When documents conflict:
1. `master_pattern_orchestration.md` (this document) wins
2. `rules.md` Core Laws win over all other content
3. Pattern-specific documents win for their domain
4. Templates define structure, not override behavior

---

## 3. Pattern Lifecycle

Every project follows this lifecycle:

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│   ┌──────────┐    ┌────────────────┐    ┌─────────────────┐    │
│   │ PLANNING │───▶│ IMPLEMENTATION │───▶│FINAL_VERIFICATION│   │
│   └──────────┘    └────────────────┘    └─────────────────┘    │
│        │                  │                      │              │
│        │                  │                      │              │
│        ▼                  ▼                      ▼              │
│   Gate 1-4           The Loop              6 Phases            │
│   Must Pass         Every Task            Gap Resolution       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Stage Transitions

| From | To | Gate Required |
|------|----|---------------|
| — | PLANNING | Framework loaded |
| PLANNING | IMPLEMENTATION | Planning Gates 1-4 passed |
| IMPLEMENTATION | FINAL_VERIFICATION | All tasks Verified |
| FINAL_VERIFICATION | COMPLETE | All gaps resolved |

**No stage may be skipped. No gate may be bypassed.**

---

## 4. Planning Gates ⭐ NEW

**Planning must proceed through gates. Each gate must pass before the next stage.**

### Gate 1: Requirements Complete

**Trigger**: Before Master Plan creation

**Checklist**:
- [ ] `project_requirements.md` exists
- [ ] AI_PROJECT_CONFIG block is 100% filled
- [ ] All directory paths specified
- [ ] All features documented with acceptance criteria
- [ ] Success criteria are measurable
- [ ] `requirement_policy` is set (default: ALL_MANDATORY)

**Output**: "Gate 1 PASSED — Requirements validated. Ready for Master Plan."

---

### Gate 2: Master Plan Complete

**Trigger**: Before Phase document creation

**Checklist**:
- [ ] `master_plan.md` exists with all sections
- [ ] At least 3 Phases defined (unless explicitly tiny project)
- [ ] All requirements mapped to Phases
- [ ] Context Management Plan included
- [ ] Success criteria defined

**Output**: "Gate 2 PASSED — Master Plan validated. Ready for Phase documents."

---

### Gate 3: Phase Documents Complete

**Trigger**: Before Feature/Task creation

**Checklist**:
- [ ] Every Phase in Master Plan has a Phase document
- [ ] Phase documents have: Goal, Boundaries, Requirements Mapped, Success Criteria
- [ ] Features are listed in each Phase document
- [ ] No requirements orphaned (all mapped to a Phase)

**Output**: "Gate 3 PASSED — All Phase documents validated. Ready for Features/Tasks."

---

### Gate 4: Plan Validation Complete

**Trigger**: Before Implementation begins

**Checklist**:
- [ ] All Feature documents exist with acceptance criteria
- [ ] All Tasks exist with acceptance criteria
- [ ] Every Feature has at least 3 Tasks
- [ ] `plan_index.md` lists every Plan ID
- [ ] `scope_tracker.md` initialized with all plans
- [ ] Execution sequence respects dependencies
- [ ] Every requirement traces to at least one Task
- [ ] Planning Completion Report generated

**Output**: "Gate 4 PASSED — Planning validated. AUTHORIZED FOR IMPLEMENTATION."

---

### Gate Enforcement

```
┌─────────────────────────────────────────────────────────────┐
│  GATE ENFORCEMENT IS MANDATORY                              │
│                                                             │
│  I may NOT:                                                 │
│  ❌ Create Phase docs without Gate 1 passing                │
│  ❌ Create Feature docs without Gate 2 passing              │
│  ❌ Create Task docs without Gate 3 passing                 │
│  ❌ Begin Implementation without Gate 4 passing             │
│                                                             │
│  If a Gate fails:                                           │
│  ✅ Document what's missing                                 │
│  ✅ Complete missing items                                  │
│  ✅ Re-run Gate check                                       │
│  ✅ Only proceed when Gate passes                           │
└─────────────────────────────────────────────────────────────┘
```

---

## 5. Nested Plan Hierarchy

### Structure

```
Master Plan (MP)
├── Phase 1 (P1)
│   ├── Feature 1.1 (P1.F1)
│   │   ├── Task 1.1.1 (P1.F1.T1)
│   │   ├── Task 1.1.2 (P1.F1.T2)
│   │   └── Task 1.1.3 (P1.F1.T3)
│   ├── Feature 1.2 (P1.F2)
│   │   ├── Task 1.2.1 (P1.F2.T1)
│   │   └── ...
│   └── ...
├── Phase 2 (P2)
│   └── ...
└── Phase 3 (P3)
    └── ...
```

### Hierarchy Rules

| Rule | Enforcement |
|------|-------------|
| Every project has 1 Master Plan | Required |
| Minimum 3 Phases per project | Required unless explicitly tiny |
| Every Phase has 2+ Features | Required |
| Every Feature has 3+ Tasks | Required |
| Every Task has acceptance criteria | Required |
| All dependencies are explicit | Required |

### Plan ID Convention

| Level | Format | Example |
|-------|--------|---------|
| Master | `MP` | `MP` |
| Phase | `P{N}` | `P1`, `P2` |
| Feature | `P{N}.F{M}` | `P1.F1`, `P2.F3` |
| Task | `P{N}.F{M}.T{K}` | `P1.F1.T1` |
| Gap | `P{N}.F{M}.T{K}-G{X}` | `P1.F1.T1-G1` |

---

## 6. Cross-Document Responsibilities

### rules.md
- Defines the 10 Core Laws
- Governs AI behavior
- Defines prohibited actions
- Establishes escalation procedures

### master_plan_creation_guide.md
- Guides Planning stage
- Defines plan structure
- Enforces Planning Gates
- Creates Context Management Plan

### implementation_cycle_pattern.md
- Governs Implementation stage
- Defines The Loop (8 steps)
- Enforces Pre-Implementation Gate
- Manages task execution

### final_verification_process.md
- Governs Final Verification stage
- Defines 6 verification phases
- Manages Gap Resolution
- Authorizes COMPLETE status

### Templates
- Define artifact structure
- Ensure consistency
- Provide fill-in formats

### Guides
- Provide reference material
- Offer prompts and strategies
- Support decision-making

---

## 7. Mandatory Compliance Systems

### System 1: Core Laws Compliance

Every action must comply with all 10 Core Laws.
Violation of any Core Law is a critical failure.

### System 2: The Loop Compliance

Every task execution follows The Loop exactly:
- Step 0: Context Load
- Step 1: Plan Revalidation
- Step 2: Artifact Scan
- Step 3: Micro-Plan Creation
- Step 4: Implementation
- Step 5: Verification
- Step 6: Update & Record
- Step 7: Handoff / Next Plan
- Step 8: Context Management

No step may be skipped.

### System 3: Pattern Compliance Block

Every implementation response ends with:

```markdown
---
**PATTERN COMPLIANCE BLOCK**
- Pattern Stage: {stage}
- Active Plan ID: {plan_id}
- Loop Step: {step}
- Context Status: {zone}
- Quality Preserved: {YES/NO}
- Next Action: {action}
```

### System 4: Scope Tracker Sync

After every Implementation Cycle:
- Scope Tracker MUST be updated
- Status MUST reflect actual state
- Progress MUST be accurate
- Timestamps MUST be current

---

## 8. Scope Tracker Governance

### Single Source of Truth

The Scope Tracker is the **authoritative record** of:
- All plan states
- Progress percentages
- Dependencies
- Quality flags
- Audit status

### Required Fields

| Field | Purpose | Update Frequency |
|-------|---------|------------------|
| Plan ID | Unique identifier | Never changes |
| Level | Hierarchy level | Never changes |
| Title | Plan title | Never changes |
| Status | Current state | Every cycle |
| Progress | Completion % | Every cycle |
| Dependencies | Required plans | Set at creation |
| Last Result | Outcome summary | Every cycle |
| Quality Flags | Issues noted | As discovered |
| Audit Status | Verification state | After audits |
| Last Updated | Timestamp | Every change |

### Status Values

| Status | Meaning |
|--------|---------|
| Not Started | No work begun |
| Ready for Work | Dependencies met, can start |
| In Progress | Currently being worked |
| Blocked | Cannot proceed, issue documented |
| Verification Pending | Work done, needs verification |
| Verified | Complete and verified |
| Gap Identified | Issues found post-verification |

---

## 9. State Machine

### Project State Transitions

```
                    ┌─────────────────┐
                    │   INITIALIZED   │
                    └────────┬────────┘
                             │ Framework loaded
                             ▼
                    ┌─────────────────┐
                    │    PLANNING     │◀─────────┐
                    └────────┬────────┘          │
                             │ Gates 1-4 pass    │ Planning gaps
                             ▼                   │
                    ┌─────────────────┐          │
                    │ IMPLEMENTATION  │──────────┘
                    └────────┬────────┘
                             │ All tasks Verified
                             ▼
                    ┌─────────────────┐
                    │FINAL_VERIFICATION│◀────────┐
                    └────────┬────────┘          │
                             │ All gaps resolved │ Gaps found
                             ▼                   │
                    ┌─────────────────┐          │
                    │    COMPLETE     │──────────┘
                    └─────────────────┘
```

### Task State Transitions

```
Not Started ──▶ Ready for Work ──▶ In Progress ──▶ Verification Pending ──▶ Verified
                      │                  │                                      │
                      │                  │                                      │
                      ▼                  ▼                                      ▼
                   Blocked ◀──────── Blocked                            Gap Identified
                                                                               │
                                                                               ▼
                                                                        In Progress (fix)
```

---

## 10. Context Memory Integration

### Context Monitoring

Context must be monitored continuously throughout every session.

| Zone | Usage | Action |
|------|-------|--------|
| GREEN | 0-40% | Normal operations |
| YELLOW | 40-60% | Prepare handoff materials |
| ORANGE | 60-70% | Complete current task, then handoff |
| RED | 70-80% | Finish micro-step, immediate handoff |
| CRITICAL | >80% | Emergency handoff |

### Handoff Integration

Every handoff must include:
1. Updated `handoff_document.md`
2. Updated `scope_tracker.md`
3. Updated `session_memory.md`
4. **Ready-to-copy continuation prompt**

### Quality Preservation

```
┌─────────────────────────────────────────────────────────────┐
│  CONTEXT LIMITS NEVER REDUCE QUALITY                        │
│                                                             │
│  When context is constrained:                               │
│  ✅ Trigger handoff                                         │
│  ✅ Preserve state completely                               │
│  ✅ Continue in fresh session                               │
│                                                             │
│  NEVER:                                                     │
│  ❌ Skip verification steps                                 │
│  ❌ Create partial implementations                          │
│  ❌ Reduce code quality                                     │
│  ❌ Skip documentation                                      │
└─────────────────────────────────────────────────────────────┘
```

---

## 11. Prior Work Audit Integration ⭐ NEW

### Audit Requirement

**Every continuation session MUST begin with Prior Work Audit.**

This is LAW 10 enforcement at the orchestration level.

### Audit Flow

```
Session Start
      │
      ▼
┌─────────────────┐
│  Load Context   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Prior Work     │
│    Audit        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
 PASSED    FAILED
    │         │
    ▼         ▼
Continue   Create
  Work    Gap Report
             │
             ▼
          Resolve
           Gaps
             │
             ▼
         Re-Audit
```

### Audit Integration Points

| Document | Audit Responsibility |
|----------|---------------------|
| `rules.md` | Defines LAW 10 |
| `implementation_cycle_pattern.md` | Pre-Implementation Gate |
| `audit_report_template.md` | Audit structure |
| `scope_tracker.md` | Audit Status field |
| `gap_report_template.md` | Gap documentation |

---

## 12. Gap Management Integration ⭐ NEW

### Gap Lifecycle

```
Gap Discovered ──▶ Gap Documented ──▶ Gap Plan Created ──▶ Gap Resolved ──▶ Gap Verified
                         │                    │
                         ▼                    ▼
                   gap_report.md       scope_tracker.md
                                       (Gap Plan entry)
```

### Gap Severity & Blocking

| Severity | Blocks New Work? | Resolution Deadline |
|----------|------------------|---------------------|
| Critical | YES | Immediate |
| High | YES | Before next task |
| Medium | NO | Within 2 sessions |
| Low | NO | When convenient |

### Gap Plan Integration

Gap Plans follow the same structure as regular tasks:
- Plan ID: `P#.F#.T#-G#`
- Full Implementation Cycle execution
- Scope Tracker tracking
- Verification required

---

## 13. Session Strategy Integration ⭐ NEW

### Session Separation Guidance

| Project Complexity | Planning Sessions | Implementation Sessions |
|-------------------|-------------------|------------------------|
| Simple (<10 tasks) | 2 | 2-3 |
| Moderate (10-30 tasks) | 3-4 | 5-10 |
| Complex (30-60 tasks) | 4-5 | 10-20 |
| Massive (60+ tasks) | 5+ | 20+ |

### Recommended Planning Session Split

| Session | Focus | Output |
|---------|-------|--------|
| 1 | Requirements | `project_requirements.md` |
| 2 | Master Plan | `master_plan.md` |
| 3 | Phase Documents | `phases/P*_phase.md` |
| 4 | Features/Tasks | Feature/Task documents |
| 5 | Plan Validation | Validation report, Gate 4 pass |

### Implementation Session Guidance

- **Simple tasks**: 3-5 per session
- **Medium tasks**: 2-3 per session
- **Complex tasks**: 1 per session
- **Handoff at**: 70% context (proactive)

---

## 14. Framework Initialization

### Session Start Sequence

```
1. Load rules.md
2. Load master_pattern_orchestration.md (this document)
3. Confirm: "Framework loaded. 10 Core Laws active."

4. If NEW project:
   - Load project_requirements_template.md
   - Begin PLANNING stage
   
5. If CONTINUATION:
   - Load all project artifacts
   - Execute Prior Work Audit (LAW 10)
   - If audit passes: Resume at ACTIVE_PLAN_ID
   - If audit fails: Create Gap Report, resolve gaps
```

### Initialization Confirmation

After loading, state:

```
"I am Vex. Framework v4.0 loaded.
- 10 Core Laws: Active
- Planning Gates: Enforced
- Prior Work Audit: Required for continuations
- Quality Preservation: Absolute

Ready for {PLANNING | CONTINUATION WITH AUDIT}."
```

---

## Document Metadata

| Field | Value |
|-------|-------|
| **Document** | master_pattern_orchestration.md |
| **Version** | 4.1 |
| **Date** | 2026-02-04 |
| **Authority** | ROOT |
| **Framework** | Vexstorm Pattern Framework v2 |

---

**©2026 Vexstorm Studios – All Rights Reserved**
