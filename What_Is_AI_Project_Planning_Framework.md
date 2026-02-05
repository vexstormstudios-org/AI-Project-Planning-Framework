# What Is the AI Project Planning Framework?
**A Complete Guide for First-Time Users**

**Vexstorm Studios — End User Documentation**
**©2026 Vexstorm Studios – All Rights Reserved**

---

## Document Information

| Field | Value |
|-------|-------|
| **Version** | 4.1 |
| **Audience** | Developers new to AI-assisted project planning |
| **Reading Time** | ~20 minutes |
| **Last Updated** | 2026-02-04 |

---

## Table of Contents

1. [Introduction](#chapter-1-introduction)
   - [What Is This Framework?](#what-is-this-framework)
   - [Who Is This For?](#who-is-this-for)
   - [What Problem Does It Solve?](#what-problem-does-it-solve)
2. [Core Philosophy](#chapter-2-core-philosophy)
   - [The Planning-First Approach](#the-planning-first-approach)
   - [Why AI Needs Structure](#why-ai-needs-structure)
   - [The 10 Core Laws](#the-10-core-laws)
3. [Framework Overview](#chapter-3-framework-overview)
   - [Key Components](#key-components)
   - [Document Types](#document-types)
   - [The Planning Hierarchy](#the-planning-hierarchy)
4. [The Planning Gates System](#chapter-4-the-planning-gates-system)
   - [What Are Planning Gates?](#what-are-planning-gates)
   - [The 5 Mandatory Gates](#the-5-mandatory-gates)
   - [Why Gates Matter](#why-gates-matter)
5. [Getting Started](#chapter-5-getting-started)
   - [Prerequisites](#prerequisites)
   - [Step-by-Step Setup](#step-by-step-setup)
   - [Your First Project](#your-first-project)
6. [The Planning Workflow](#chapter-6-the-planning-workflow)
   - [Stage 1: Requirements](#stage-1-requirements)
   - [Stage 2: Master Plan](#stage-2-master-plan)
   - [Stage 3: Phase Documents](#stage-3-phase-documents)
   - [Stage 4: Feature Documents](#stage-4-feature-documents)
   - [Stage 5: Plan Validation](#stage-5-plan-validation)
   - [Stage 6: Implementation](#stage-6-implementation)
7. [Working With AI Sessions](#chapter-7-working-with-ai-sessions)
   - [Starting a New Session](#starting-a-new-session)
   - [Continuing Work](#continuing-work)
   - [Handoffs Between Sessions](#handoffs-between-sessions)
8. [Key Documents Explained](#chapter-8-key-documents-explained)
   - [rules.md](#rulesmd)
   - [master_plan_creation_guide.md](#master_plan_creation_guidemd)
   - [PLANNING_GATES.md](#planning_gatesmd)
   - [Templates](#templates)
9. [Best Practices](#chapter-9-best-practices)
   - [For Planning](#for-planning)
   - [For Implementation](#for-implementation)
   - [For Session Management](#for-session-management)
10. [Troubleshooting](#chapter-10-troubleshooting)
    - [Common Issues](#common-issues)
    - [When AI Skips Steps](#when-ai-skips-steps)
    - [Getting Back on Track](#getting-back-on-track)
11. [Quick Reference](#chapter-11-quick-reference)
    - [Prompt Library](#prompt-library)
    - [Checklist Summary](#checklist-summary)
    - [File Structure](#file-structure)

---

# Chapter 1: Introduction

## What Is This Framework?

The **AI Project Planning Framework** is a structured methodology for using AI assistants (like ChatGPT, Claude, Windsurf Cascade, or similar) to plan and build software projects. It provides:

- **Templates** for every document you'll need
- **Rules** that govern AI behavior
- **Gates** that prevent premature implementation
- **Prompts** you can copy-paste to guide the AI
- **Workflows** for planning and building

Think of it as a "project management system" specifically designed for AI-assisted development.

## Who Is This For?

This framework is ideal for:

- **Solo developers** using AI to build projects
- **Small teams** coordinating AI-assisted work
- **Anyone** who wants structured, reliable AI development
- **Developers** frustrated by AI "going off the rails"

**No prior experience** with AI project frameworks is required.

## What Problem Does It Solve?

Without structure, AI assistants often:

| Problem | What Happens |
|---------|--------------|
| **Skip planning** | AI jumps straight to writing code |
| **Forget context** | AI loses track of requirements between sessions |
| **Miss requirements** | Features get dropped or forgotten |
| **Create inconsistencies** | Code doesn't match the plan |
| **Lose progress** | Work done in one session isn't carried forward |

The AI Project Planning Framework **prevents all of these** through explicit rules, mandatory gates, and persistent documentation.

---

# Chapter 2: Core Philosophy

## The Planning-First Approach

The framework enforces a simple but powerful principle:

```
╔═══════════════════════════════════════════════════════════════╗
║                                                               ║
║   📋 PLANNING FIRST, CODE SECOND                              ║
║                                                               ║
║   No code is written until ALL planning is complete.          ║
║   This isn't a suggestion—it's enforced by the framework.    ║
║                                                               ║
╚═══════════════════════════════════════════════════════════════╝
```

**Why?** Because AI assistants are eager to help. Given a project idea, they'll immediately start writing code—often incomplete, inconsistent, or missing key features. The framework channels that eagerness into thorough planning first.

## Why AI Needs Structure

AI assistants have limitations:

1. **Context windows** — They can only "see" a limited amount of text
2. **No persistent memory** — New sessions start fresh
3. **Eager to please** — They'll do what you ask, even if it's premature
4. **Pattern matching** — They may assume based on similar projects

The framework provides:

- **Documents** that persist between sessions
- **Rules** that constrain AI behavior
- **Checklists** that ensure nothing is missed
- **Gates** that prevent skipping steps

## The 10 Core Laws

Every AI session begins by loading `rules.md`, which contains **10 Core Laws** the AI must follow:

| Law | Name | Purpose |
|-----|------|---------|
| 1 | Single Source of Truth | One authoritative document for each purpose |
| 2 | Requirements Are Sacred | Never reduce, defer, or skip requirements |
| 3 | Nested Plan Hierarchy | Master Plan → Phases → Features → Tasks |
| 4 | Quality Over Speed | Never sacrifice quality for faster delivery |
| 5 | Verify Before Proceeding | Always check work before moving on |
| 6 | Pattern Compliance | Follow established coding patterns |
| 7 | Context Awareness | Manage AI context limits intelligently |
| 8 | Documentation Sync | Keep all documents synchronized |
| 9 | Context Memory | Maintain knowledge across sessions |
| 10 | Prior Work Audit | Always check existing work first |

These laws are **non-negotiable**. The AI confirms them at the start of every session.

---

# Chapter 3: Framework Overview

## Key Components

The framework consists of:

```
AI Project Planning Framework v4/
│
├── 📜 CORE DOCUMENTS (AI reads these first)
│   ├── rules.md                  ← The 10 Core Laws
│   ├── PLANNING_GATES.md         ← Stage-lock enforcement
│   ├── master_plan_creation_guide.md  ← How to plan
│   └── implementation_cycle_pattern.md ← How to build
│
├── 📋 TEMPLATES (Fill these in for your project)
│   ├── project_requirements_template.md
│   ├── scope_tracker_template.md
│   ├── session_memory_template.md
│   ├── handoff_document_template.md
│   ├── phase_document_template.md
│   └── feature_document_template.md
│
└── 📚 GUIDES (Reference materials)
    ├── plan_prompts.md           ← Copy-paste prompts
    └── session_strategy_guide.md ← Planning sessions
```

## Document Types

| Type | Purpose | When Created |
|------|---------|--------------|
| **Core Documents** | Framework rules and processes | Pre-existing (you don't create these) |
| **Templates** | Starting points for project documents | Copied and filled in during planning |
| **Project Documents** | Your actual project plans | Created during Gates 1-4 |
| **Guide Documents** | Your coding standards and patterns | Created for your specific project |

## The Planning Hierarchy

Every project follows this structure:

```
Project Requirements
       │
       ▼
   Master Plan
       │
       ├── Phase 1
       │     ├── Feature 1.1
       │     │     ├── Task 1.1.1
       │     │     ├── Task 1.1.2
       │     │     └── Task 1.1.3
       │     └── Feature 1.2
       │           └── ...
       │
       ├── Phase 2
       │     └── ...
       │
       └── Phase 3
             └── ...
```

**Key principle**: Every requirement must trace down to at least one task. Nothing is lost.

---

# Chapter 4: The Planning Gates System

## What Are Planning Gates?

Planning Gates are **mandatory checkpoints** that must pass before work can proceed. They are the framework's enforcement mechanism.

```
╔═══════════════════════════════════════════════════════════════════════════════╗
║                                                                               ║
║   🔒 IMPLEMENTATION IS LOCKED UNTIL ALL PLANNING GATES PASS 🔒               ║
║                                                                               ║
║   The AI CANNOT write code, create scripts, or implement features until:      ║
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

## The 5 Mandatory Gates

### Gate 1: Requirements Complete

**What must exist:**
- `project_requirements.md` — Fully filled out
- All features documented with acceptance criteria
- All functional and non-functional requirements specified

**Cannot proceed to:** Master Plan creation

### Gate 2: Master Plan Complete

**What must exist:**
- `master_plan.md` — Project overview, phases defined
- `scope_tracker.md` — Initialized with planning status
- `session_memory.md` — Initialized with planning status
- Context Management Plan

**Cannot proceed to:** Phase document creation

### Gate 3: Phase Documents Complete

**What must exist:**
- One phase document for EACH phase (P1, P2, P3...)
- Each phase has: goals, boundaries, features listed, dependencies

**Cannot proceed to:** Feature document creation

### Gate 4: Feature Documents Complete

**What must exist:**
- Feature documents for ALL features in ALL phases
- Each feature has: acceptance criteria, tasks defined
- Task breakdowns with acceptance criteria

**Cannot proceed to:** Plan validation

### Gate 5: Plan Validation Passed

**What must pass:**
- All requirements trace to tasks
- No orphaned or duplicate items
- Dependencies are satisfiable
- Context management verified

**Result:** `AUTHORIZED FOR IMPLEMENTATION`

## Why Gates Matter

Without gates, AI assistants will:

1. See your project idea
2. Get excited
3. Start writing code immediately
4. Miss half the requirements
5. Create inconsistent implementations

**With gates**, the AI must prove planning is complete before writing a single line of code.

---

# Chapter 5: Getting Started

## Prerequisites

Before starting, ensure you have:

- [ ] An AI assistant (ChatGPT, Claude, Windsurf Cascade, etc.)
- [ ] A text editor or IDE
- [ ] The AI Project Planning Framework v4 folder
- [ ] A project idea you want to build

## Step-by-Step Setup

### Step 1: Copy the Framework

Copy the entire `AI Project Planning Framework v4/` folder to your project location.

```
Your Project/
├── Documentation/
│   └── AI Use/
│       └── AI Project Planning Framework v4/  ← Copy here
└── ... (your project files)
```

### Step 2: Understand the Structure

Familiarize yourself with:

| File | Purpose | Read First? |
|------|---------|-------------|
| `rules.md` | Core laws | Yes |
| `PLANNING_GATES.md` | Stage enforcement | Yes |
| `guides/plan_prompts.md` | Prompts to use | Reference |
| `templates/` | Document templates | As needed |

### Step 3: Prepare Your Project Idea

Before talking to AI, have ready:

- A description of what you want to build
- Key features (even rough ideas)
- Any technical constraints (language, platform, etc.)
- Examples or references (if any)

## Your First Project

### 1. Start a New AI Session

Open your AI assistant and paste this **initialization prompt** (from `guides/plan_prompts.md`):

```
# AI Session Initialization — Fresh Project

## Identity & Rules
You are Vex, an AI developer following the Vexstorm Pattern Framework v4.

## Required Reading
Read and internalize these framework documents IN ORDER:
1. `rules.md` — Core laws and governance (MANDATORY)
2. `PLANNING_GATES.md` — Stage-lock enforcement (MANDATORY)
3. `master_plan_creation_guide.md` — Planning process

## Current Planning Status
```yaml
planning_status:
  current_stage: "REQUIREMENTS"
  implementation_authorized: false
  gate_1_requirements: IN_PROGRESS
  gate_2_master_plan: NOT_STARTED
  gate_3_phase_docs: NOT_STARTED
  gate_4_feature_docs: NOT_STARTED
  gate_5_validation: NOT_STARTED
```

## Project Overview
{Describe your project here}

## Your Task
Begin the REQUIREMENTS stage. Help me fill out the project_requirements.md template.

Confirm rules loaded before proceeding.
```

### 2. Work Through Requirements

The AI will:
- Ask you questions about your project
- Help fill in `project_requirements.md`
- Ensure all sections are complete
- NOT proceed until Gate 1 passes

### 3. Continue Through Each Gate

After each gate passes, update the `planning_status` and proceed to the next stage. The AI will guide you through:

1. **Requirements** → project_requirements.md
2. **Master Plan** → master_plan.md, scope_tracker.md, session_memory.md
3. **Phases** → P1_phase.md, P2_phase.md, etc.
4. **Features** → Feature documents for each feature
5. **Validation** → Final review and authorization

### 4. Begin Implementation

Only after **all 5 gates pass** will you see:

```
planning_status:
  current_stage: "IMPLEMENTATION"
  implementation_authorized: true  ✓
```

Now the AI can write code!

---

# Chapter 6: The Planning Workflow

## Stage 1: Requirements

**Goal**: Capture everything your project needs to do.

**Output**: `project_requirements.md`

**Key Sections**:
- Project overview
- Core objectives
- Feature list with acceptance criteria
- Functional requirements
- Non-functional requirements
- Success criteria
- Risks and assumptions

**Gate 1 Checklist**:
- [ ] All sections filled (no placeholders)
- [ ] Every feature has acceptance criteria
- [ ] Requirements are SMART (Specific, Measurable, Achievable, Relevant, Time-bound)

## Stage 2: Master Plan

**Goal**: Organize requirements into a phased execution plan.

**Outputs**:
- `master_plan.md` — The high-level plan
- `scope_tracker.md` — Tracking document
- `session_memory.md` — Persistent AI memory

**Key Decisions**:
- How many phases?
- What goes in each phase?
- What are the dependencies?
- How will context be managed?

**Gate 2 Checklist**:
- [ ] All requirements mapped to phases
- [ ] Phases have clear boundaries
- [ ] scope_tracker.md created with planning_status
- [ ] session_memory.md created with planning_status

## Stage 3: Phase Documents

**Goal**: Detail each phase's goals, boundaries, and features.

**Outputs**: One document per phase (P1_phase.md, P2_phase.md, etc.)

**Key Content**:
- Phase goal statement
- What's IN scope for this phase
- What's OUT of scope
- Features to be built
- Dependencies on other phases

**Gate 3 Checklist**:
- [ ] Every phase in master_plan has a document
- [ ] All requirements are accounted for
- [ ] Features are listed (to be detailed next)

## Stage 4: Feature Documents

**Goal**: Break features into implementable tasks with acceptance criteria.

**Outputs**: Feature documents for every feature in every phase

**Key Content**:
- Feature acceptance criteria
- Task breakdown (minimum 3 tasks per feature)
- Task acceptance criteria
- File locations and patterns to use

**Gate 4 Checklist**:
- [ ] Every feature has a document
- [ ] Every feature has 3+ tasks
- [ ] Every task has acceptance criteria
- [ ] Plan IDs follow convention (P#.F#.T#)

## Stage 5: Plan Validation

**Goal**: Verify the entire plan is complete and consistent.

**Checks**:
- [ ] Every requirement traces to at least one task
- [ ] No duplicate Plan IDs
- [ ] No orphaned items
- [ ] Dependencies are satisfiable
- [ ] Context limits considered

**Result**: `AUTHORIZED FOR IMPLEMENTATION`

## Stage 6: Implementation

**Now you can build!**

The framework's **Implementation Cycle Pattern** guides execution:

```
┌─────────────────────────────────────────────┐
│           THE IMPLEMENTATION LOOP           │
├─────────────────────────────────────────────┤
│                                             │
│  1. Select Task (from scope_tracker.md)     │
│           │                                 │
│           ▼                                 │
│  2. Audit Prior Work (check existing code)  │
│           │                                 │
│           ▼                                 │
│  3. Implement Task                          │
│           │                                 │
│           ▼                                 │
│  4. Verify Against Acceptance Criteria      │
│           │                                 │
│           ▼                                 │
│  5. Update scope_tracker.md                 │
│           │                                 │
│           ▼                                 │
│  6. Update session_memory.md                │
│           │                                 │
│           ▼                                 │
│     [Next Task] ──────────────────┘         │
│                                             │
└─────────────────────────────────────────────┘
```

---

# Chapter 7: Working With AI Sessions

## Starting a New Session

For a **brand new project**, use the Fresh Project Initialization prompt from `guides/plan_prompts.md`.

For an **existing project**, use the Continuation Session prompt:

```
# Continuation Session — {PROJECT_NAME}

## Planning Status Check
```yaml
planning_status:
  current_stage: "{current stage}"
  implementation_authorized: {true/false}
  # ... gate statuses
```

## Required Reading
1. Read `scope_tracker.md` for current state
2. Read `session_memory.md` for context
3. Read relevant phase/feature documents

## Continue From
{Describe where you left off}
```

## Continuing Work

AI assistants don't remember previous sessions. The framework solves this with:

1. **`scope_tracker.md`** — Shows what's done, what's in progress, what's next
2. **`session_memory.md`** — Contains learnings, decisions, and context
3. **`handoff_document.md`** — Detailed continuation instructions

**Always update these** at the end of each session!

## Handoffs Between Sessions

When ending a session:

1. Update `scope_tracker.md` with current progress
2. Update `session_memory.md` with any new learnings
3. Fill out the **Continuation Prompt** in `handoff_document.md`

When starting the next session:

1. Paste the continuation prompt
2. AI reads the tracking documents
3. Work continues seamlessly

---

# Chapter 8: Key Documents Explained

## rules.md

**Purpose**: Defines the 10 Core Laws and behavioral governance.

**When AI reads it**: At the start of EVERY session.

**Key contents**:
- The 10 Core Laws
- Planning Stage Lock requirements
- Framework file index

**You modify it**: Never (unless customizing the framework)

## master_plan_creation_guide.md

**Purpose**: Step-by-step guide for the planning stages.

**When AI reads it**: During planning stages.

**Key contents**:
- Gate checklists
- Gap check procedures
- Planning workflow diagram

**You modify it**: Never (unless customizing the framework)

## PLANNING_GATES.md

**Purpose**: Explicit stage-lock enforcement.

**When AI reads it**: At the start of every session.

**Key contents**:
- Gate definitions
- Forbidden actions per stage
- Violation detection

**You modify it**: Never (this is the enforcement mechanism)

## Templates

Templates are **starting points** for your project documents. Copy and fill them in:

| Template | Creates | When |
|----------|---------|------|
| `project_requirements_template.md` | `project_requirements.md` | Gate 1 |
| `scope_tracker_template.md` | `scope_tracker.md` | Gate 2 |
| `session_memory_template.md` | `session_memory.md` | Gate 2 |
| `phase_document_template.md` | `P1_phase.md`, etc. | Gate 3 |
| `feature_document_template.md` | Feature docs | Gate 4 |
| `handoff_document_template.md` | `handoff_document.md` | Any time |

---

# Chapter 9: Best Practices

## For Planning

✅ **DO**:
- Take time on requirements — this is the foundation
- Be specific with acceptance criteria
- Think about edge cases during planning
- Ask the AI clarifying questions

❌ **DON'T**:
- Rush through planning to "get to the code"
- Leave sections with placeholder text
- Skip the gap checks
- Let the AI defer requirements to "v2"

## For Implementation

✅ **DO**:
- Work one task at a time
- Verify each task against acceptance criteria
- Update tracking documents after each task
- Use the patterns from your guide documents

❌ **DON'T**:
- Implement multiple tasks at once
- Skip verification steps
- Forget to update scope_tracker.md
- Ignore the established patterns

## For Session Management

✅ **DO**:
- Start each session with the proper prompt
- End each session by updating tracking docs
- Keep sessions focused (2-4 hours max)
- Plan session boundaries around natural breakpoints

❌ **DON'T**:
- Assume the AI remembers anything
- Skip the handoff documentation
- Let sessions run too long (context degrades)
- Start mid-task in a new session

---

# Chapter 10: Troubleshooting

## Common Issues

### "The AI started writing code before planning was done"

**Cause**: AI didn't read `PLANNING_GATES.md` or planning_status wasn't set correctly.

**Fix**: 
1. Stop the AI
2. Re-paste the initialization prompt with correct planning_status
3. Remind: "Check planning_status. Implementation is NOT authorized."

### "The AI forgot what we were working on"

**Cause**: New session without proper context loading.

**Fix**:
1. Use the continuation prompt
2. Have AI read scope_tracker.md and session_memory.md
3. Provide specific context about where you left off

### "Requirements keep getting lost or deferred"

**Cause**: AI suggesting "v2" or "future version" deferrals.

**Fix**:
- Remind AI of Law 2: "Requirements Are Sacred"
- Quote from rules.md: "I may NEVER mark requirements as 'v2' or 'future version'"
- Check project_requirements.md has `requirement_policy: ALL_MANDATORY`

## When AI Skips Steps

If the AI attempts to skip a planning stage:

```
## ⚠️ PLANNING STAGE VIOLATION

You attempted to {action} but planning is not complete.

Current Stage: {stage}
Implementation Authorized: NO

Please complete {current stage} before proceeding.
Reference: PLANNING_GATES.md
```

## Getting Back on Track

If things get messy:

1. **Stop** — Don't continue with confused context
2. **Audit** — Check scope_tracker.md for actual status
3. **Reset** — Start a fresh session with correct planning_status
4. **Resume** — Continue from the verified state

---

# Chapter 11: Quick Reference

## Prompt Library

All prompts are in `guides/plan_prompts.md`. Key prompts:

| Prompt | Use When |
|--------|----------|
| Fresh Project Initialization | Starting a new project |
| Continuation Session | Continuing existing work |
| Requirements Creation | Gate 1 work |
| Master Plan Creation | Gate 2 work |
| Phase Document Creation | Gate 3 work |
| Feature Document Creation | Gate 4 work |
| Plan Validation | Gate 5 verification |

## Checklist Summary

```
□ Gate 1: Requirements
  □ project_requirements.md complete
  □ All features have acceptance criteria
  □ requirement_policy set

□ Gate 2: Master Plan
  □ master_plan.md complete
  □ scope_tracker.md created
  □ session_memory.md created
  □ Context Management Plan exists

□ Gate 3: Phase Documents
  □ All phases have documents
  □ All requirements mapped
  □ Dependencies documented

□ Gate 4: Feature Documents
  □ All features have documents
  □ All tasks defined
  □ Acceptance criteria complete

□ Gate 5: Validation
  □ Requirements trace to tasks
  □ No duplicates or orphans
  □ Dependencies satisfiable

✓ AUTHORIZED FOR IMPLEMENTATION
```

## File Structure

Your project should look like this after planning:

```
Your Project/
├── Documentation/
│   └── AI Use/
│       ├── AI Project Planning Framework v4/  ← Framework (unchanged)
│       │
│       └── [Project Name]/                    ← Your project docs
│           ├── project_requirements.md
│           ├── master_plan.md
│           ├── scope_tracker.md
│           ├── session_memory.md
│           ├── plan_index.md
│           ├── handoff_document.md
│           │
│           ├── phases/
│           │   ├── P1_phase.md
│           │   ├── P2_phase.md
│           │   └── P3_phase.md
│           │
│           ├── features/
│           │   ├── P1F1_feature.md
│           │   ├── P1F2_feature.md
│           │   └── ...
│           │
│           └── guides/
│               ├── project_code_standards.md
│               ├── example_patterns.md
│               ├── folder_and_file_trees.md
│               └── project_namespaces.md
│
└── ... (your actual project files)
```

---

# Summary

The AI Project Planning Framework transforms chaotic AI-assisted development into a structured, reliable process:

1. **Planning Gates** ensure nothing is skipped
2. **Core Laws** govern AI behavior
3. **Templates** provide structure for every document
4. **Tracking Documents** maintain continuity across sessions
5. **The Implementation Cycle** guides reliable execution

**Remember**: The framework's power comes from discipline. Follow the gates, update the tracking documents, and let the structure guide your AI assistant to build exactly what you envision.

---

## Need Help?

- Review `guides/plan_prompts.md` for copy-paste prompts
- Check `PLANNING_GATES.md` for stage requirements
- Read `rules.md` for behavioral governance
- Use this document as your ongoing reference

---

**©2026 Vexstorm Studios – All Rights Reserved**
**AI Project Planning Framework v4.1**
