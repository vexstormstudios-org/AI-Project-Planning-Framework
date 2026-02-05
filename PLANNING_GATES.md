# Planning Gates — Mandatory Stage Locks v4.1

**Vexstorm Studios — Planning Stage Enforcement**
**©2026 Vexstorm Studios – All Rights Reserved**

---

> **🚨 CRITICAL: THIS DOCUMENT MUST BE READ BEFORE ANY WORK**
>
> This document defines the **MANDATORY PLANNING STAGES** that must be completed
> before ANY implementation work begins. **Implementation is FORBIDDEN** until
> ALL planning gates are passed.

---

## The Planning Lock System

```
╔═══════════════════════════════════════════════════════════════════════════════╗
║                                                                               ║
║   🔒 IMPLEMENTATION IS LOCKED UNTIL ALL PLANNING GATES PASS 🔒               ║
║                                                                               ║
║   You CANNOT write code, create scripts, or implement features until:         ║
║   - Gate 1: Requirements Complete ✓                                          ║
║   - Gate 2: Master Plan Complete ✓                                           ║
║   - Gate 3: ALL Phase Documents Complete ✓                                   ║
║   - Gate 4: ALL Feature Documents Complete ✓                                 ║
║   - Gate 5: Plan Validation Passed ✓                                         ║
║                                                                               ║
║   If ANY gate is incomplete → PLANNING STAGE ACTIVE → NO IMPLEMENTATION      ║
║                                                                               ║
╚═══════════════════════════════════════════════════════════════════════════════╝
```

---

## Stage Definitions

### STAGE: REQUIREMENTS
**Status**: Planning in progress  
**Implementation Allowed**: ❌ NO

**What must exist**:
- [ ] `project_requirements.md` — Complete requirements specification

**What to create next**: Master Plan

**Forbidden actions**:
- ❌ Writing any code
- ❌ Creating any scripts
- ❌ Implementing any features
- ❌ Creating phase documents (requirements not validated yet)

---

### STAGE: MASTER_PLAN
**Status**: Planning in progress  
**Implementation Allowed**: ❌ NO

**What must exist**:
- [x] `project_requirements.md` — Complete
- [ ] `master_plan.md` — High-level project plan
- [ ] `scope_tracker.md` — Initialized with planning status
- [ ] `session_memory.md` — Initialized

**What to create next**: Phase Documents (one at a time)

**Forbidden actions**:
- ❌ Writing any code
- ❌ Creating any scripts
- ❌ Implementing any features
- ❌ Skipping to feature documents

---

### STAGE: PHASE_DOCUMENTS
**Status**: Planning in progress  
**Implementation Allowed**: ❌ NO

**What must exist**:
- [x] `project_requirements.md` — Complete
- [x] `master_plan.md` — Complete
- [x] `scope_tracker.md` — Initialized
- [x] `session_memory.md` — Initialized
- [ ] `phases/P1_phase.md` — Phase 1 document
- [ ] `phases/P2_phase.md` — Phase 2 document
- [ ] `phases/P3_phase.md` — Phase 3 document (minimum)
- [ ] Additional phase documents as defined in master_plan.md

**What to create next**: Feature Documents (one phase at a time)

**Forbidden actions**:
- ❌ Writing any code
- ❌ Creating any scripts
- ❌ Implementing any features
- ❌ Skipping phases

---

### STAGE: FEATURE_DOCUMENTS
**Status**: Planning in progress  
**Implementation Allowed**: ❌ NO

**What must exist**:
- [x] `project_requirements.md` — Complete
- [x] `master_plan.md` — Complete
- [x] `scope_tracker.md` — Initialized
- [x] `session_memory.md` — Initialized
- [x] ALL Phase documents — Complete
- [ ] ALL Feature documents for ALL phases
- [ ] `plan_index.md` — Complete plan hierarchy

**What to create next**: Plan Validation

**Forbidden actions**:
- ❌ Writing any code
- ❌ Creating any scripts
- ❌ Implementing any features

---

### STAGE: PLAN_VALIDATION
**Status**: Planning in progress  
**Implementation Allowed**: ❌ NO

**What must exist**:
- [x] ALL previous artifacts complete
- [ ] Plan validation checklist passed
- [ ] All gap checks completed
- [ ] scope_tracker.md updated with all Plan IDs

**What happens next**: If validation passes → IMPLEMENTATION AUTHORIZED

**Forbidden actions**:
- ❌ Writing any code until validation passes

---

### STAGE: IMPLEMENTATION
**Status**: Implementation authorized  
**Implementation Allowed**: ✅ YES

**Prerequisites verified**:
- [x] `project_requirements.md` — Complete
- [x] `master_plan.md` — Complete
- [x] ALL Phase documents — Complete
- [x] ALL Feature documents — Complete
- [x] `plan_index.md` — Complete
- [x] `scope_tracker.md` — All Plan IDs listed
- [x] Plan Validation — PASSED

**Now allowed**:
- ✅ Writing code
- ✅ Creating scripts
- ✅ Implementing features (following The Loop)

---

## Current Stage Indicator

Every handoff document, scope tracker, and session memory MUST include:

```yaml
# ═══════════════════════════════════════════════════════════════
# PLANNING STATUS — MANDATORY CHECK BEFORE ANY WORK
# ═══════════════════════════════════════════════════════════════
planning_status:
  current_stage: "{REQUIREMENTS | MASTER_PLAN | PHASE_DOCUMENTS | FEATURE_DOCUMENTS | PLAN_VALIDATION | IMPLEMENTATION}"
  implementation_authorized: {true | false}
  
  gate_1_requirements: {NOT_STARTED | IN_PROGRESS | COMPLETE}
  gate_2_master_plan: {NOT_STARTED | IN_PROGRESS | COMPLETE}
  gate_3_phase_docs: {NOT_STARTED | IN_PROGRESS | COMPLETE}
  gate_4_feature_docs: {NOT_STARTED | IN_PROGRESS | COMPLETE}
  gate_5_validation: {NOT_STARTED | IN_PROGRESS | COMPLETE}
  
  # If implementation_authorized is false, you CANNOT write code
  # You must complete the current planning stage first
```

---

## Planning Stage Verification Prompt

Before ANY work, verify:

```markdown
## PLANNING STATUS CHECK

I am checking the planning status before proceeding.

### Current Stage: {STAGE}
### Implementation Authorized: {YES/NO}

### Gate Status:
- [ ] Gate 1 (Requirements): {status}
- [ ] Gate 2 (Master Plan): {status}
- [ ] Gate 3 (Phase Docs): {status}
- [ ] Gate 4 (Feature Docs): {status}
- [ ] Gate 5 (Validation): {status}

### My Allowed Actions:
{If NOT implementation authorized}
- ✅ Create planning documents for current stage
- ❌ Write ANY code
- ❌ Implement ANY features

{If implementation authorized}
- ✅ Follow The Loop for implementation
- ✅ Create code per feature documents
```

---

## Stage Transition Rules

### After Requirements Complete:
```
NEXT ACTION: Create master_plan.md
DO NOT: Skip to phases or implementation
```

### After Master Plan Complete:
```
NEXT ACTION: Create phase documents (P1 first, then P2, then P3, etc.)
DO NOT: Skip to features or implementation
ALSO CREATE: scope_tracker.md and session_memory.md (initialized)
```

### After ALL Phase Documents Complete:
```
NEXT ACTION: Create feature documents for P1, then P2, then P3, etc.
DO NOT: Skip to implementation
```

### After ALL Feature Documents Complete:
```
NEXT ACTION: Plan validation
DO NOT: Start implementation without validation
```

### After Plan Validation Passes:
```
NEXT ACTION: Implementation may begin
AUTHORIZED: Writing code, following The Loop
```

---

## Handoff Stage Lock

Every handoff MUST include this block at the TOP:

```markdown
# ═══════════════════════════════════════════════════════════════
# 🚨 PLANNING STATUS — READ BEFORE ANYTHING ELSE 🚨
# ═══════════════════════════════════════════════════════════════

## Current Stage: {STAGE_NAME}
## Implementation Authorized: ❌ NO / ✅ YES

### What You Must Do:
{stage-specific instructions}

### What You CANNOT Do:
- ❌ {forbidden actions for this stage}

### Gate Status:
| Gate | Status |
|------|--------|
| Gate 1: Requirements | {✓/○} |
| Gate 2: Master Plan | {✓/○} |
| Gate 3: Phase Docs | {✓/○} |
| Gate 4: Feature Docs | {✓/○} |
| Gate 5: Validation | {✓/○} |

# ═══════════════════════════════════════════════════════════════
```

---

## Violation Detection

If you are asked to implement code but planning is incomplete:

```markdown
## ⚠️ PLANNING STAGE VIOLATION DETECTED

I cannot implement code because planning is not complete.

**Current Stage**: {stage}
**Implementation Authorized**: NO

**Missing Planning Artifacts**:
- {list what's missing}

**Required Action**: Complete {current stage} before any implementation.

I will now proceed with the correct planning stage.
```

---

## Quick Reference

| If Current Stage Is... | Your Job Is... | You CANNOT... |
|------------------------|----------------|---------------|
| REQUIREMENTS | Complete project_requirements.md | Write code, create phases |
| MASTER_PLAN | Create master_plan.md, scope_tracker.md, session_memory.md | Write code, create features |
| PHASE_DOCUMENTS | Create ALL phase docs (P1, P2, P3...) | Write code, skip to features |
| FEATURE_DOCUMENTS | Create ALL feature docs for ALL phases | Write code |
| PLAN_VALIDATION | Validate plan completeness | Write code until validated |
| IMPLEMENTATION | Follow The Loop, implement features | Skip verification |

---

## Document Metadata

| Field | Value |
|-------|-------|
| **Document** | PLANNING_GATES.md |
| **Version** | 4.1 |
| **Date** | 2026-02-04 |
| **Authority** | CRITICAL |
| **Purpose** | Stage-lock enforcement |

---

**©2026 Vexstorm Studios – All Rights Reserved**
