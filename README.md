# Vexstorm Pattern Framework v4

**AI Project Planning Framework — Complete Documentation**
** Created by Vexstorm Studios – MIT License Forward**

---

## Overview

The Vexstorm Pattern Framework is a comprehensive system for AI-driven software development that ensures:

- ✅ **Complete implementations** — No placeholders, no partial work
- ✅ **Strict requirement adherence** — All requirements mandatory unless marked
- ✅ **Trust but verify** — Mandatory audit of prior work every session
- ✅ **Systematic gap management** — Detect, document, resolve
- ✅ **Session continuity** — Seamless handoffs with ready-to-copy prompts
- ✅ **Quality preservation** — Context limits trigger handoffs, never quality reduction

---

## Quick Start

### For New Projects

1. Copy the **Fresh Project Initialization** prompt from `guides/plan_prompts.md`
2. Fill in your project details
3. Paste into your AI session
4. Follow the guided workflow

### For Continuing Work

1. Copy the **Continuation Session** prompt from `guides/plan_prompts.md`
2. Or use the continuation prompt from your handoff document
3. AI will audit prior work before continuing

---

## 🚨 Planning Gates — NO CODE UNTIL PLANNING COMPLETE (v4.1)

```
╔═══════════════════════════════════════════════════════════════════════════════╗
║                                                                               ║
║   🔒 IMPLEMENTATION IS LOCKED UNTIL ALL PLANNING GATES PASS 🔒               ║
║                                                                               ║
║   Planning Order (MUST follow sequentially):                                  ║
║   1. REQUIREMENTS → 2. MASTER_PLAN → 3. PHASE_DOCS →                         ║
║   4. FEATURE_DOCS → 5. VALIDATION → 6. IMPLEMENTATION                        ║
║                                                                               ║
║   NO CODE until Stage 6. ALL planning must be complete first.                ║
║   See PLANNING_GATES.md for complete stage definitions.                      ║
║                                                                               ║
╚═══════════════════════════════════════════════════════════════════════════════╝
```

---

## Framework Structure

```
AI Project Planning Framework v4/
│
├── README.md                          ← You are here
│
├── CORE DOCUMENTS (Load First)
│   ├── rules.md                       ← 10 Core Laws, behavior governance
│   ├── PLANNING_GATES.md              ← ⭐ NEW: Stage-lock enforcement (v4.1)
│   ├── master_pattern_orchestration.md ← Root authority, framework coordination
│   ├── master_plan_creation_guide.md  ← Planning stage with Gates
│   ├── implementation_cycle_pattern.md ← The Loop, implementation governance
│   └── final_verification_process.md  ← Final verification, gap resolution
│
├── templates/                         ← Fill-in templates for artifacts
│   ├── project_requirements_template.md
│   ├── scope_tracker_template.md      ← Updated: Planning status tracking (v4.1)
│   ├── session_memory_template.md     ← Updated: Planning status tracking (v4.1)
│   ├── handoff_document_template.md   ← Updated: Planning status block (v4.1)
│   ├── phase_document_template.md     ← Updated: Planning reminder (v4.1)
│   ├── feature_document_template.md   ← Updated: Planning reminder (v4.1)
│   ├── gap_report_template.md
│   └── audit_report_template.md
│
└── guides/                            ← Reference guides
    ├── plan_prompts.md                ← Updated: Stage-aware prompts (v4.1)
    ├── session_strategy_guide.md      ← Session planning guidance
    ├── project_code_standards_template.md  ← Coding standards template
    ├── example_patterns_template.md        ← Patterns template
    ├── folder_and_file_trees_template.md   ← Directory structure template
    ├── project_namespaces_template.md      ← Namespaces template
    └── network_framework_template.md       ← Network architecture (optional)
```

---

## The 10 Core Laws

| # | Law | Summary |
|---|-----|---------|
| 1 | **Completeness** | No placeholders, complete code only |
| 2 | **Reuse First** | Search existing code before creating new |
| 3 | **No Assumptions** | Ask when unclear, never guess |
| 4 | **No Fabrication** | All output must be verifiable and work |
| 5 | **Preservation** | Never break existing functionality |
| 6 | **Pattern Integrity** | Follow the framework structure |
| 7 | **Verification-First** | Verify before marking complete |
| 8 | **Documentation Sync** | Keep all documents updated |
| 9 | **Context Management** | Handoff before quality degrades |
| 10 | **Prior Work Audit** | Verify prior work every continuation ⭐ NEW |

---

## Key Concepts

### Pattern Stages

```
PLANNING → IMPLEMENTATION → FINAL_VERIFICATION → COMPLETE
```

### Planning Gates

| Gate | Checkpoint |
|------|------------|
| Gate 1 | Requirements complete |
| Gate 2 | Master Plan complete |
| Gate 3 | Phase documents complete |
| Gate 4 | Plan validation passed |

**No implementation until Gate 4 passes.**

### The Loop (Implementation Cycle)

```
Step 0: Context Load
Step 1: Plan Revalidation
Step 2: Artifact Scan
Step 3: Micro-Plan Creation
Step 4: Implementation
Step 5: Verification
Step 5.5: Integration Verification ⭐ NEW
Step 6: Update & Record
Step 7: Handoff / Next Plan
Step 8: Context Management
```

### Nested Plan Hierarchy

```
MP (Master Plan)
└── P1, P2, P3 (Phases)
    └── P1.F1, P1.F2 (Features)
        └── P1.F1.T1, P1.F1.T2 (Tasks)
            └── P1.F1.T1-G1 (Gap Plans)
```

---

## Key Improvements in v2

### 1. LAW 10: Prior Work Audit
Every continuation session **must** verify prior work before new implementation.

### 2. Planning Gates
Four mandatory gates prevent skipping planning steps.

### 3. Requirements Are Mandatory
Explicit enforcement that all requirements are required unless user marks otherwise.

### 4. Gap Report System
Structured format for documenting and tracking gaps systematically.

### 5. Pre-Implementation Gate
Verification gate before any implementation begins.

### 6. Integration Verification (Step 5.5)
Explicit step to verify code integrates properly.

### 7. Mandatory Continuation Prompt
Every handoff includes a ready-to-copy prompt for the next session.

### 8. Session Strategy Guide
Clear guidance on when to split sessions.

### 9. Required Project Guide Documents ⭐ NEW (v4.1)
Four required guide documents for each project (user-provided or AI-generated):
- `project_code_standards.md` — Coding standards
- `example_patterns.md` — Implementation patterns
- `folder_and_file_trees.md` — Directory structure
- `project_namespaces.md` — Namespace definitions
- `network_framework.md` — Network architecture (optional, if applicable)

### 10. Gap Check at Each Planning Stage ⭐ NEW (v4.1)
Mandatory validation/gap check after:
- Master Plan creation
- Each Phase document (one at a time)
- Each Feature document (one at a time)

### 11. Pattern References in Plans ⭐ NEW (v4.1)
Phase and Feature documents now include pattern references from `example_patterns.md`.

### 12. Reference Projects Section ⭐ NEW (v4.1)
Master Plan can include reference projects with code/patterns to leverage.

### 13. Critical Notice Block ⭐ NEW (v4.1)
All plan documents include mandatory critical notice pointing to guide documents.

---

## Document Load Order

### Session Start (Always)
1. `rules.md`
2. `master_pattern_orchestration.md`

### Planning Stage
3. `master_plan_creation_guide.md`
4. `templates/project_requirements_template.md`

### Implementation Stage
3. `implementation_cycle_pattern.md`
4. Project artifacts (requirements, plans, tracker)

### Verification Stage
3. `final_verification_process.md`
4. All project artifacts

---

## Workflow Summary

### Planning Workflow
```
Requirements → Gate 1 → Master Plan → Gate 2 → 
Phases → Gate 3 → Features/Tasks → Gate 4 → 
AUTHORIZED FOR IMPLEMENTATION
```

### Implementation Workflow
```
Prior Work Audit → Pre-Implementation Gate →
The Loop (for each task) → Update Tracker →
Handoff or Next Task
```

### Verification Workflow
```
Phase 1: Structural → Phase 2: Functional →
Phase 3: Integration → Phase 4: Requirements →
Phase 5: Gap Resolution → Phase 6: Finalization →
COMPLETE
```

---

## Using the Prompts

The `guides/plan_prompts.md` file contains ready-to-copy prompts for every workflow step:

| Section | Prompts For |
|---------|-------------|
| 2 | Session initialization |
| 3 | Requirements creation |
| 4 | Planning (Master Plan, Phases, Features, Validation) |
| 5 | Audits |
| 6 | Implementation |
| 7 | Gap detection and resolution |
| 8 | Handoffs |
| 9 | Emergency recovery |

---

## Templates

| Template | Use When |
|----------|----------|
| `project_requirements_template.md` | Starting a new project |
| `scope_tracker_template.md` | After planning complete |
| `handoff_document_template.md` | Ending a session |
| `gap_report_template.md` | Gaps discovered |
| `audit_report_template.md` | Starting continuation session |
| `session_memory_template.md` | First session of project |
| `phase_document_template.md` | Creating phase documents |
| `feature_document_template.md` | Creating feature documents |

### Project Guide Templates (NEW)

| Template | Use When | Required |
|----------|----------|----------|
| `project_code_standards_template.md` | Define coding standards | ✓ Required |
| `example_patterns_template.md` | Document implementation patterns | ✓ Required |
| `folder_and_file_trees_template.md` | Define directory structure | ✓ Required |
| `project_namespaces_template.md` | Define namespace hierarchy | ✓ Required |
| `network_framework_template.md` | Define network architecture | ○ If Applicable |

---

## Support

If the framework isn't preventing issues:
1. Check if prompts are being used correctly
2. Verify all gates are being enforced
3. Confirm audits are happening every session
4. Report persistent issues for framework improvement

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 2.1 (v4.1 docs) | 2026-02-04 | Added Required Guide Documents, Gap Check at planning stages, Pattern References, Reference Projects, Critical Notice Block |
| 2.0 (v4.0 docs) | 2026-01-24 | Added LAW 10, Planning Gates, Gap System, Integration Verification |
| 1.0 (v3.0 docs) | Previous | Added LAW 9 Context Management |

---

**Framework Version**: 2.0
**Document Version**: 4.0
**©2026 Vexstorm Studios – All Rights Reserved**
