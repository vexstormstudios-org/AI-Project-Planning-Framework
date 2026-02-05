# Master Plan Creation Guide v4.0

**Vexstorm Studios — Planning Stage Governance**
**©2026 Vexstorm Studios – All Rights Reserved**

---

> **This document governs the PLANNING stage of the Vexstorm Pattern Framework.**
> No implementation may begin until planning is complete and validated.

---

## Table of Contents

1. [Purpose](#1-purpose)
2. [Planning Overview](#2-planning-overview)
3. [Planning Gates](#3-planning-gates)
4. [Planning Workflow](#4-planning-workflow)
5. [Step 1: Requirements Extraction](#5-step-1-requirements-extraction)
6. [Step 2: Master Plan Construction](#6-step-2-master-plan-construction)
7. [Step 3: Phase Decomposition](#7-step-3-phase-decomposition)
8. [Step 4: Feature Definition](#8-step-4-feature-definition)
9. [Step 5: Task Breakdown](#9-step-5-task-breakdown)
10. [Step 6: Plan Index Generation](#10-step-6-plan-index-generation)
11. [Step 7: Scope Tracker Initialization](#11-step-7-scope-tracker-initialization)
12. [Step 8: Planning Validation](#12-step-8-planning-validation)
13. [Context Management During Planning](#13-context-management-during-planning)
14. [Session Separation for Planning](#14-session-separation-for-planning)
15. [Planning Artifacts Checklist](#15-planning-artifacts-checklist)

---

## 1. Purpose

This guide ensures that every project begins with a complete, well-structured plan that:

- **Captures all requirements** without reduction or deferral
- **Organizes work** into a clear hierarchy
- **Defines success criteria** for every deliverable
- **Enables accurate tracking** throughout implementation
- **Prevents gaps** through comprehensive decomposition
- **Supports session management** through complexity assessment

---

## 2. Planning Overview

### Planning Outputs

| Artifact | Description | Required | Created At |
|----------|-------------|----------|------------|
| `project_requirements.md` | Complete requirements specification | ✓ YES | Gate 1 |
| `master_plan.md` | High-level project plan | ✓ YES | Gate 2 |
| `scope_tracker.md` | Initialized tracker with planning_status | ✓ YES | Gate 2 ⭐ |
| `session_memory.md` | Session memory with planning_status | ✓ YES | Gate 2 ⭐ |
| Phase documents | One per phase (P1, P2, P3...) | ✓ YES | Gate 3 |
| Feature documents | Feature specifications | ✓ YES | Gate 4 |
| Task breakdowns | Detailed task definitions | ✓ YES | Gate 4 |
| `plan_index.md` | Complete plan hierarchy | ✓ YES | Gate 4 |
| Context Management Plan | Session strategy | ✓ YES | Gate 2 |

### Required Guide Documents ⭐ NEW

| Document | Description | Required | Source |
|----------|-------------|----------|--------|
| `guides/project_code_standards.md` | 10 Core Laws + coding standards | ✓ Required | User OR AI-generated |
| `guides/example_patterns.md` | Proven implementation patterns | ✓ Required | User OR AI-generated |
| `guides/folder_and_file_trees.md` | Directory structure reference | ✓ Required | User OR AI-generated |
| `guides/project_namespaces.md` | Namespace definitions | ✓ Required | User OR AI-generated |
| `guides/network_framework.md` | Network architecture | ○ If Available | User (project-specific) |

**Note**: These guide documents can be:
1. **User-provided** — User supplies their own files
2. **AI-generated** — AI creates based on user preferences during requirements gathering
3. **Hybrid** — User provides partial, AI completes

Ask user during requirements: "Do you have existing guide documents, or shall I help create them?"

### Planning Principles

1. **All requirements are mandatory** — Nothing is optional unless explicitly marked
2. **Minimum 3 phases** — Every project has at least 3 phases unless explicitly tiny
3. **Minimum 3 tasks per feature** — Features must decompose into implementable units
4. **Acceptance criteria everywhere** — Every task has testable success criteria
5. **No implementation during planning** — Planning and implementation are separate stages

---

## 3. Planning Gates ⭐ CRITICAL

**Planning proceeds through mandatory gates. Each gate must pass.**

### Gate 1: Requirements Complete

**Must pass before**: Creating Master Plan

**Checklist**:
```markdown
## Gate 1 Checklist — Requirements Complete

- [ ] `project_requirements.md` exists
- [ ] AI_PROJECT_CONFIG block is 100% filled (no empty values)
- [ ] All directory paths are specified
- [ ] Project overview is complete
- [ ] All core objectives are listed
- [ ] All features are documented with acceptance criteria
- [ ] Functional requirements are detailed
- [ ] Non-functional requirements are specified
- [ ] Success criteria are measurable
- [ ] Risks and assumptions are documented
- [ ] `requirement_policy: ALL_MANDATORY` is set (or user explicitly set otherwise)

**Gate 1 Result**: [ ] PASS  [ ] FAIL — Issues: ________________
```

---

### Gate 2: Master Plan Complete

**Must pass before**: Creating Phase documents

**Checklist**:
```markdown
## Gate 2 Checklist — Master Plan Complete

### Master Plan Document
- [ ] `master_plan.md` exists
- [ ] Overview section completed
- [ ] Primary objectives listed (from requirements)
- [ ] Scope of work defined (includes and excludes)
- [ ] At least 3 Phases defined (unless explicitly tiny project)
- [ ] All requirements are mapped to at least one Phase
- [ ] Technical constraints documented
- [ ] Risks and considerations noted
- [ ] Context Management Plan included
- [ ] Success criteria defined and measurable

### Tracking Documents (Create NOW) ⭐ CRITICAL
- [ ] `scope_tracker.md` created with planning_status block
- [ ] `session_memory.md` created with planning_status block

> **⚠️ IMPORTANT**: scope_tracker.md and session_memory.md MUST be created
> during Gate 2, NOT later. Both must include the planning_status YAML block
> showing current_stage: MASTER_PLAN and implementation_authorized: false.

**Gate 2 Result**: [ ] PASS  [ ] FAIL — Issues: ________________
```

### Master Plan Gap Check ⭐ NEW

After Gate 2 passes, perform a gap check:

```markdown
## Master Plan Gap Check

### Compare Against:
- [ ] project_requirements.md
- [ ] project_code_standards.md (if exists)
- [ ] folder_and_file_trees.md (if exists)
- [ ] example_patterns.md (if exists)

### Verification Questions:
- [ ] Are ALL requirements from project_requirements.md mapped to a phase?
- [ ] Are coding standards considered in technical constraints?
- [ ] Does directory structure align with planned phases?
- [ ] Are relevant patterns identified for phases?

### Gaps Found:
| Gap | Description | Resolution |
|-----|-------------|------------|
| {GAP-###} | {description} | {how to fix} |

### Result
- [ ] **NO GAPS** — Master Plan is complete
- [ ] **GAPS FOUND** — Apply corrections before proceeding
```

---

### Gate 3: Phase Documents Complete

**Must pass before**: Creating Feature/Task documents

**Checklist**:
```markdown
## Gate 3 Checklist — Phase Documents Complete

- [ ] Every Phase in Master Plan has a Phase document
- [ ] Phase documents are in `phases/` folder (or embedded in plan_index)
- [ ] Each Phase document has:
    - [ ] Phase Goal
    - [ ] Phase Boundaries (includes/excludes)
    - [ ] Requirements Mapped
    - [ ] Context Considerations
    - [ ] Success Criteria
    - [ ] Features listed (to be detailed next)
- [ ] No requirements are orphaned (all map to a Phase)
- [ ] Phase dependencies are explicit

**Gate 3 Result**: [ ] PASS  [ ] FAIL — Issues: ________________
```

### Phase Documents Gap Check ⭐ NEW

After Gate 3 passes, perform gap check on EACH phase document individually:

```markdown
## Phase Gap Check — P{#}

### Compare Against:
- [ ] master_plan.md
- [ ] project_requirements.md
- [ ] project_code_standards.md
- [ ] folder_and_file_trees.md
- [ ] example_patterns.md

### Verification Questions:
- [ ] Does phase align with Master Plan goals?
- [ ] Are ALL requirements for this phase addressed?
- [ ] Are coding standards/patterns referenced?
- [ ] Is file/folder placement guidance included?
- [ ] Are pattern references identified?

### Gaps Found:
| Gap | Description | Resolution |
|-----|-------------|------------|
| {GAP-###} | {description} | {how to fix} |

### Result
- [ ] **NO GAPS** — Phase P{#} is complete
- [ ] **GAPS FOUND** — Apply corrections before proceeding

**Repeat for each phase document (P1, P2, P3, etc.) — one at a time.**
```

---

### Gate 4: Plan Validation Complete

**Must pass before**: Beginning Implementation

**Checklist**:
```markdown
## Gate 4 Checklist — Plan Validation Complete

### Structure Validation
- [ ] All Feature documents exist with acceptance criteria
- [ ] All Tasks exist with acceptance criteria
- [ ] Every Feature has at least 3 Tasks
- [ ] Plan IDs follow convention (P#.F#.T#)

### Completeness Validation
- [ ] `plan_index.md` lists every Plan ID
- [ ] `scope_tracker.md` has entry for every Plan ID
- [ ] `session_memory.md` exists and is initialized ⭐
- [ ] Every requirement traces to at least one Task
- [ ] No requirements were dropped or deferred without approval

### Consistency Validation
- [ ] No duplicate Plan IDs
- [ ] No orphaned tasks (all have parent features)
- [ ] No circular dependencies
- [ ] Execution sequence respects all dependencies

### Context Validation
- [ ] Context Management Plan exists
- [ ] Task complexity ratings are assigned
- [ ] Session boundaries are identified

**Gate 4 Result**: [ ] PASS  [ ] FAIL — Issues: ________________

If PASS: "AUTHORIZED FOR IMPLEMENTATION"
```

### Feature Documents Gap Check ⭐ NEW

Before Gate 4, perform gap check on EACH feature document individually:

```markdown
## Feature Gap Check — P{#}.F{#}

### Compare Against:
- [ ] master_plan.md
- [ ] P{#}_phase.md (parent phase)
- [ ] project_requirements.md
- [ ] project_code_standards.md
- [ ] folder_and_file_trees.md
- [ ] example_patterns.md

### Verification Questions:
- [ ] Does feature align with Phase goals?
- [ ] Are ALL requirements for this feature addressed by tasks?
- [ ] Are pattern references included for implementation?
- [ ] Are file locations specified per folder_and_file_trees.md?
- [ ] Do tasks follow coding standards?

### Gaps Found:
| Gap | Description | Resolution |
|-----|-------------|------------|
| {GAP-###} | {description} | {how to fix} |

### Result
- [ ] **NO GAPS** — Feature P{#}.F{#} is complete
- [ ] **GAPS FOUND** — Apply corrections before proceeding

**Repeat for each feature document — one at a time.**
```

---

## 4. Planning Workflow

### Complete Workflow

```
┌─────────────────────────────────────────────────────────────────┐
│                     PLANNING WORKFLOW                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Step 1: Requirements Extraction                                │
│      │                                                          │
│      ▼                                                          │
│  [Gate 1: Requirements Complete] ◀── Must pass                  │
│      │                                                          │
│      ▼                                                          │
│  Step 2: Master Plan Construction                               │
│      │                                                          │
│      ▼                                                          │
│  [Gate 2: Master Plan Complete] ◀── Must pass                   │
│      │                                                          │
│      ▼                                                          │
│  Step 3: Phase Decomposition                                    │
│      │                                                          │
│      ▼                                                          │
│  [Gate 3: Phase Documents Complete] ◀── Must pass               │
│      │                                                          │
│      ▼                                                          │
│  Step 4: Feature Definition                                     │
│      │                                                          │
│      ▼                                                          │
│  Step 5: Task Breakdown                                         │
│      │                                                          │
│      ▼                                                          │
│  Step 6: Plan Index Generation                                  │
│      │                                                          │
│      ▼                                                          │
│  Step 7: Scope Tracker Initialization                           │
│      │                                                          │
│      ▼                                                          │
│  Step 8: Planning Validation                                    │
│      │                                                          │
│      ▼                                                          │
│  [Gate 4: Plan Validation Complete] ◀── Must pass               │
│      │                                                          │
│      ▼                                                          │
│  AUTHORIZED FOR IMPLEMENTATION                                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 5. Step 1: Requirements Extraction

### Process

1. **Load** the `project_requirements_template.md`
2. **Interview** the user to gather all information
3. **Fill** every section completely
4. **Validate** against Gate 1 checklist

### Key Rules

```
┌─────────────────────────────────────────────────────────────────┐
│  REQUIREMENTS EXTRACTION RULES                                  │
│                                                                 │
│  ✅ Ask clarifying questions for every unclear item             │
│  ✅ Fill every field — no empty values                          │
│  ✅ Mark requirement_policy: ALL_MANDATORY by default           │
│  ✅ Make success criteria specific and measurable               │
│                                                                 │
│  ❌ Do NOT assume what user wants                               │
│  ❌ Do NOT add "nice to have" unless user explicitly says so    │
│  ❌ Do NOT defer requirements to "v2" or "future"               │
│  ❌ Do NOT reduce scope to fit context limitations              │
└─────────────────────────────────────────────────────────────────┘
```

### Output

Complete `project_requirements.md` that passes Gate 1.

---

## 6. Step 2: Master Plan Construction

### Master Plan Structure

```markdown
# Master Plan — {Project Name}

## 1. Overview
{High-level description of the project}

## 2. Primary Objectives
{List all objectives from requirements}
1. {Objective 1}
2. {Objective 2}
...

## 3. Scope of Work

### In Scope
- {Everything that will be delivered}

### Out of Scope
- {Only items explicitly excluded by user}

## 4. Phases

### Phase 1 (P1): {Phase Title}
- **Goal**: {What this phase accomplishes}
- **Requirements Covered**: {List requirement IDs or descriptions}

### Phase 2 (P2): {Phase Title}
- **Goal**: {Goal}
- **Requirements Covered**: {Requirements}

### Phase 3 (P3): {Phase Title}
- **Goal**: {Goal}
- **Requirements Covered**: {Requirements}

{Continue for all phases — minimum 3}

## 5. Technical Constraints
{From requirements}

## 6. Risks & Considerations
{From requirements + planning insights}

## 7. Context Management Plan
- **Project Complexity**: {Simple/Moderate/Complex/Massive}
- **Estimated Total Tasks**: {count}
- **Recommended Planning Sessions**: {count}
- **Recommended Implementation Sessions**: {count}
- **Handoff Strategy**: {guidance}

## 8. Success Criteria
{From requirements — must be measurable}

## 9. Reference Projects (if applicable)
| Project | Contribution |
|---------|--------------|
| {Reference Project 1} | {What patterns/code can be leveraged} |
| {Reference Project 2} | {What patterns/code can be leveraged} |
```

### Reference Projects Section

If the user has reference projects containing code, patterns, or implementations to leverage:

```markdown
### Reference Projects

{PROJECT_NAME} incorporates lessons from reference projects:

| Project | Contribution |
|---------|--------------|
| **{Project1}** | {Specific patterns, architecture, or code to leverage} |
| **{Project2}** | {Specific patterns, architecture, or code to leverage} |
```

### Minimum Phase Requirement

```
┌─────────────────────────────────────────────────────────────────┐
│  EVERY PROJECT HAS AT LEAST 3 PHASES                            │
│                                                                 │
│  Exception: Only if user explicitly states project is tiny      │
│  AND total tasks would be <10                                   │
│                                                                 │
│  Typical Phase Structure:                                       │
│  - P1: Foundation / Setup / Core Infrastructure                 │
│  - P2: Primary Features / Main Functionality                    │
│  - P3: Integration / Polish / Finalization                      │
│                                                                 │
│  Larger projects: 4-6+ phases as needed                         │
└─────────────────────────────────────────────────────────────────┘
```

---

## 7. Step 3: Phase Decomposition

### Phase Document Structure

```markdown
# Phase P{N} — {Phase Title}

## 1. Phase Goal
{Clear statement of what this phase accomplishes}

## 2. Phase Boundaries

### Includes
- {What IS in scope for this phase}

### Excludes  
- {What is NOT in this phase (covered by other phases)}

## 3. Requirements Mapped
| Requirement | Description |
|-------------|-------------|
| REQ-001 | {requirement} |
| REQ-002 | {requirement} |

## 4. Context Considerations
- **Estimated Complexity**: {Low/Medium/High/Massive}
- **Estimated Features**: {count}
- **Estimated Tasks**: {count}
- **Recommended Sessions**: {count}

## 5. Dependencies
- **Depends On**: {Previous phases or "None"}
- **Required By**: {Subsequent phases}

## 6. Success Criteria
- [ ] {Measurable criterion 1}
- [ ] {Measurable criterion 2}
- [ ] {Measurable criterion 3}

## 7. Features (to be detailed)
- P{N}.F1 — {Feature Title}
- P{N}.F2 — {Feature Title}
- P{N}.F3 — {Feature Title}
```

### Phase Creation Rules

- Create Phase documents for ALL phases in Master Plan
- Every requirement must appear in at least one Phase
- Phase boundaries must be clear (no overlap)
- Dependencies must be explicit

---

## 8. Step 4: Feature Definition

### Feature Document Structure

```markdown
# Feature P{N}.F{M} — {Feature Title}

## 1. Description
{Detailed description of this feature}

## 2. Parent Phase
- **Phase**: P{N} — {Phase Title}
- **Phase Goal**: {How this feature contributes}

## 3. Requirements Addressed
- {Requirement 1}
- {Requirement 2}

## 4. Acceptance Criteria
- [ ] {Specific, testable criterion 1}
- [ ] {Specific, testable criterion 2}
- [ ] {Specific, testable criterion 3}

## 5. Dependencies
- **Depends On**: {Other Plan IDs or "None"}
- **Required By**: {Plan IDs that depend on this}

## 6. Implementation Complexity
- **Estimated Tasks**: {count, minimum 3}
- **Context Impact**: {Low/Medium/High}
- **Critical Path**: {Yes/No}

## 7. Tasks
### P{N}.F{M}.T1 — {Task Title}
- **Description**: {What to implement}
- **Acceptance Criteria**: 
  - [ ] {Criterion 1}
  - [ ] {Criterion 2}
- **Dependencies**: {Dependencies}
- **Complexity**: {Low/Medium/High}

### P{N}.F{M}.T2 — {Task Title}
...

### P{N}.F{M}.T3 — {Task Title}
...
```

### Feature Rules

- Every Feature must have at least 3 Tasks
- Acceptance criteria must be specific and testable
- Dependencies must be explicit
- Complexity must be assessed

---

## 9. Step 5: Task Breakdown

### Task Definition Requirements

Every task MUST have:

| Element | Description | Example |
|---------|-------------|---------|
| **Plan ID** | Unique identifier | `P1.F1.T1` |
| **Title** | Clear, action-oriented | "Create User Authentication Service" |
| **Description** | What to implement | "Implement JWT-based authentication..." |
| **Acceptance Criteria** | Testable conditions | "User can log in with valid credentials" |
| **Dependencies** | Required prior work | `P1.F1.T0` or "None" |
| **Complexity** | Effort estimate | Low/Medium/High |

### Task Granularity

```
┌─────────────────────────────────────────────────────────────────┐
│  TASK GRANULARITY GUIDELINES                                    │
│                                                                 │
│  A task should be:                                              │
│  ✅ Completable in one Implementation Cycle                     │
│  ✅ Verifiable against specific acceptance criteria             │
│  ✅ Small enough to fit in session context with overhead        │
│  ✅ Large enough to be meaningful progress                      │
│                                                                 │
│  If a task is too big:                                          │
│  → Split into subtasks: P1.F1.T1.1, P1.F1.T1.2                  │
│                                                                 │
│  If a task is too small:                                        │
│  → Combine with related work into single task                   │
└─────────────────────────────────────────────────────────────────┘
```

---

## 10. Step 6: Plan Index Generation

### Plan Index Structure

```markdown
# Plan Index — {Project Name}

## Document Purpose
Single reference for all Plan IDs and their relationships.

## Master Plan
| ID | Title | Status |
|----|-------|--------|
| MP | {Project Name} Master Plan | Planning |

## Phases
| ID | Title | Dependencies | Status |
|----|-------|--------------|--------|
| P1 | {Phase 1 Title} | MP | Not Started |
| P2 | {Phase 2 Title} | P1 | Not Started |
| P3 | {Phase 3 Title} | P2 | Not Started |

## Features
| ID | Title | Parent | Dependencies | Status |
|----|-------|--------|--------------|--------|
| P1.F1 | {Feature Title} | P1 | P1 | Not Started |
| P1.F2 | {Feature Title} | P1 | P1.F1 | Not Started |
| P2.F1 | {Feature Title} | P2 | P1 | Not Started |

## Tasks
| ID | Title | Parent | Dependencies | Complexity | Status |
|----|-------|--------|--------------|------------|--------|
| P1.F1.T1 | {Task Title} | P1.F1 | P1.F1 | Medium | Not Started |
| P1.F1.T2 | {Task Title} | P1.F1 | P1.F1.T1 | Low | Not Started |
| P1.F1.T3 | {Task Title} | P1.F1 | P1.F1.T2 | Low | Not Started |

## Execution Sequence
```
MP → P1 → P1.F1 → P1.F1.T1 → P1.F1.T2 → P1.F1.T3 → P1.F2 → ...
```

## Statistics
- **Total Phases**: {count}
- **Total Features**: {count}
- **Total Tasks**: {count}
- **Estimated Sessions**: {count}
```

---

## 11. Step 7: Scope Tracker Initialization

### Initialize All Plans

Create `scope_tracker.md` with an entry for every Plan ID:

```markdown
# Scope Tracker — {Project Name}

## Tracker Legend
| Status | Meaning |
|--------|---------|
| Not Started | No work begun |
| Ready for Work | Dependencies met |
| In Progress | Currently working |
| Blocked | Cannot proceed |
| Verification Pending | Needs verification |
| Verified | Complete and verified |
| Gap Identified | Issues found |

## Master Plan & Phases

| ID | Level | Title | Status | Progress | Dependencies | Last Updated |
|----|-------|-------|--------|----------|--------------|--------------|
| MP | 0 | {Name} | Planning | 100% | - | {date} |
| P1 | 1 | {Title} | Not Started | 0% | MP | {date} |
| P2 | 1 | {Title} | Not Started | 0% | P1 | {date} |
| P3 | 1 | {Title} | Not Started | 0% | P2 | {date} |

## Features

| ID | Level | Title | Status | Progress | Dependencies | Complexity | Last Updated |
|----|-------|-------|--------|----------|--------------|------------|--------------|
| P1.F1 | 2 | {Title} | Not Started | 0% | P1 | Medium | {date} |
| P1.F2 | 2 | {Title} | Not Started | 0% | P1.F1 | Low | {date} |

## Tasks

| ID | Level | Title | Status | Progress | Dependencies | Complexity | Audit Status | Last Updated |
|----|-------|-------|--------|----------|--------------|------------|--------------|--------------|
| P1.F1.T1 | 3 | {Title} | Ready for Work | 0% | P1.F1 | Medium | - | {date} |
| P1.F1.T2 | 3 | {Title} | Not Started | 0% | P1.F1.T1 | Low | - | {date} |
```

---

## 12. Step 8: Planning Validation

### Validation Process

Run the complete Gate 4 checklist:

1. **Structure Validation** — All documents exist with required content
2. **Completeness Validation** — Everything is included
3. **Consistency Validation** — No conflicts or duplicates
4. **Context Validation** — Session strategy is defined

### Validation Report

```markdown
# Planning Validation Report

**Project**: {name}
**Validation Date**: {date}
**Validator**: Vex

## Gate 4 Results

### Structure Validation: {PASS/FAIL}
- Feature documents: {count} exist, all have acceptance criteria
- Task documents: {count} exist, all have acceptance criteria
- Tasks per feature: Minimum 3 verified

### Completeness Validation: {PASS/FAIL}
- plan_index.md: All {count} Plan IDs listed
- scope_tracker.md: All {count} entries initialized
- Requirements traced: All {count} requirements map to tasks

### Consistency Validation: {PASS/FAIL}
- Duplicate Plan IDs: None found
- Orphaned tasks: None found
- Circular dependencies: None found

### Context Validation: {PASS/FAIL}
- Context Management Plan: Present
- Complexity ratings: All tasks rated
- Session boundaries: Identified

## OVERALL RESULT: {PASS / FAIL}

{If PASS}:
**PLANNING COMPLETE. AUTHORIZED FOR IMPLEMENTATION.**
First task: {P1.F1.T1}

{If FAIL}:
**PLANNING INCOMPLETE. Issues to resolve:**
- {Issue 1}
- {Issue 2}
```

---

## 13. Context Management During Planning

### Planning Context Consumption

Planning is context-intensive. Budget accordingly:

| Activity | Estimated Context |
|----------|------------------|
| Load framework | 15-20% |
| Requirements creation | 20-30% |
| Master Plan creation | 15-25% |
| Phase documents (all) | 15-25% |
| Feature/Task creation | 20-40% |
| Validation | 10-15% |

### Planning Session Strategy

For Moderate+ projects, split planning across sessions:

| Session | Focus | Output |
|---------|-------|--------|
| 1 | Requirements | `project_requirements.md` |
| 2 | Master Plan | `master_plan.md` |
| 3 | Phase Documents | All Phase documents |
| 4 | Features/Tasks | All Feature/Task documents |
| 5 | Validation | Plan Index, Scope Tracker, Validation Report |

---

## 14. Session Separation for Planning ⭐ NEW

### When to Split Planning Sessions

```
┌─────────────────────────────────────────────────────────────────┐
│  PLANNING SESSION SEPARATION GUIDANCE                           │
│                                                                 │
│  Simple Project (<10 tasks):                                    │
│  → Can complete in 1-2 sessions                                 │
│                                                                 │
│  Moderate Project (10-30 tasks):                                │
│  → Split into 3-4 sessions                                      │
│  → Session 1: Requirements + Master Plan                        │
│  → Session 2: Phase Documents                                   │
│  → Session 3: Features + Tasks                                  │
│  → Session 4: Validation                                        │
│                                                                 │
│  Complex Project (30+ tasks):                                   │
│  → Split into 4-5 sessions                                      │
│  → One session per major planning step                          │
│  → Dedicated validation session                                 │
│                                                                 │
│  Rule: If context reaches 60% during planning, HANDOFF          │
│  Planning quality cannot be compromised                         │
└─────────────────────────────────────────────────────────────────┘
```

### Planning Handoff

When handing off during planning:

1. Document exactly where planning stopped
2. List which Gates have passed
3. List which artifacts are complete
4. Provide continuation prompt for next planning session

---

## 15. Planning Artifacts Checklist

### Complete Checklist

Before declaring planning complete:

```markdown
## Planning Artifacts Checklist

### Required Documents
- [ ] `project_requirements.md` — Complete, Gate 1 passed
- [ ] `master_plan.md` — Complete, Gate 2 passed
- [ ] `scope_tracker.md` — Created at Gate 2, all entries initialized ⭐
- [ ] `session_memory.md` — Created at Gate 2, planning_status set ⭐
- [ ] Phase documents — All exist, Gate 3 passed
- [ ] Feature documents — All exist with acceptance criteria
- [ ] Task breakdowns — All exist with acceptance criteria
- [ ] `plan_index.md` — All Plan IDs listed
- [ ] Context Management Plan — In master_plan.md
- [ ] Planning Validation Report — Gate 4 passed

### Quality Checks
- [ ] Every requirement maps to at least one task
- [ ] Every feature has at least 3 tasks
- [ ] Every task has acceptance criteria
- [ ] No duplicate Plan IDs
- [ ] Dependencies are satisfiable
- [ ] Complexity ratings assigned

### Authorization
- [ ] Gate 4: PASSED
- [ ] Status: AUTHORIZED FOR IMPLEMENTATION
```

---

## Document Metadata

| Field | Value |
|-------|-------|
| **Document** | master_plan_creation_guide.md |
| **Version** | 4.1 |
| **Date** | 2026-02-04 |
| **Framework** | Vexstorm Pattern Framework v2 |

### v4.1 Changes
- Added `session_memory.md` to Gate 2 checklist (must be created with master_plan.md)
- Added `session_memory.md` to Gate 4 completeness validation
- Added `session_memory.md` to Planning Artifacts Checklist
- Added "Created At" column to Planning Outputs table
- Clarified that scope_tracker.md and session_memory.md are created at Gate 2

---

**©2026 Vexstorm Studios – All Rights Reserved**
