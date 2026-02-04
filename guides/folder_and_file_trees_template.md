# {PROJECT_NAME} Folder and File Trees Reference

**Vexstorm Studios — Directory Structure Template**
**©2026 Vexstorm Studios – All Rights Reserved**

---

## Purpose

This document serves as the primary reference for understanding the directory structure of the **{PROJECT_NAME}** project. It provides complete folder and file trees for AI-assisted development, planning, and code organization.

> **⚠️ THIS DOCUMENT IS MANDATORY READING**
> Before creating ANY new files for {PROJECT_NAME}, you MUST consult this document.
> All files must be placed in the correct location per this structure.
> See also: `project_namespaces.md` for namespace-to-folder mapping.

---

## Project Directory Summary

| Project | Type | Path | Status |
|---------|------|------|--------|
| **{PROJECT_NAME}** | Primary Working Project | `{PROJECT_ROOT_PATH}` | Active Development |
| **{REFERENCE_PROJECT_1}** | Reference Project | `{REFERENCE_PATH_1}` | Reference Only |
| **{REFERENCE_PROJECT_2}** | Reference Project | `{REFERENCE_PATH_2}` | Reference Only |

---

## Index

1. [{PROJECT_NAME} - Primary Project](#project_name---primary-project)
   - [Root Structure](#root-structure)
   - [Scripts Structure](#scripts-structure)
   - [Documentation Structure](#documentation-structure)
2. [Reference Projects](#reference-projects)

---

## {PROJECT_NAME} - Primary Project

**Path:** `{PROJECT_ROOT_PATH}`

**Description:** This is the primary working project directory structure.

### Root Structure

```
{PROJECT_NAME}/
├── Documentation/                 # All documentation
│   └── AI Use/                    # AI-specific documentation
│       ├── {PROJECT_NAME} AI Project Planning Framework/
│       │   ├── guides/
│       │   │   ├── example_patterns.md
│       │   │   ├── folder_and_file_trees.md
│       │   │   ├── plan_prompts.md
│       │   │   ├── project_code_standards.md
│       │   │   ├── project_namespaces.md
│       │   │   └── session_strategy_guide.md
│       │   ├── phases/
│       │   │   └── P#_phase.md
│       │   ├── features/
│       │   │   └── P#_F#_feature.md
│       │   ├── templates/
│       │   │   └── [template files]
│       │   ├── master_plan.md
│       │   ├── project_requirements.md
│       │   ├── scope_tracker.md
│       │   └── rules.md
│       └── Reference/
├── Resources/                     # Runtime resources
├── Scripts/                       # All code
│   ├── Editor/                    # Editor-only scripts
│   ├── Runtime/                   # Runtime scripts
│   └── Tests/                     # Testing scripts
└── Testing/                       # Testing assets
```

### Scripts Structure

```
Scripts/
├── Editor/
│   ├── Common/                    # Editor common utilities
│   ├── Core/
│   │   ├── Settings/              # Editor settings
│   │   └── UI/                    # Editor UI
│   └── Tools/                     # Editor tools
│
├── Runtime/
│   ├── Core/
│   │   ├── Common/                # Core common utilities
│   │   ├── Events/                # Event system
│   │   └── Interfaces/            # Core interfaces
│   ├── Modules/
│   │   ├── {Module1}/
│   │   │   ├── Common/
│   │   │   ├── Components/
│   │   │   └── Core/
│   │   └── {Module2}/
│   │       ├── Common/
│   │       ├── Components/
│   │       └── Core/
│   └── Tools/
│       ├── Reporting/             # Reporter system
│       └── Utilities/             # General utilities
│
└── Tests/
    ├── Editor/                    # Editor tests
    └── Runtime/                   # Runtime tests
```

### Documentation Structure

```
Documentation/
├── AI Use/
│   ├── {PROJECT_NAME} AI Project Planning Framework/
│   │   ├── guides/                # Guide documents
│   │   ├── phases/                # Phase documents (P1, P2, etc.)
│   │   ├── features/              # Feature documents
│   │   ├── templates/             # Document templates
│   │   ├── master_plan.md
│   │   ├── project_requirements.md
│   │   ├── scope_tracker.md
│   │   ├── session_memory.md
│   │   └── rules.md
│   ├── Integration Guides/
│   └── Reference/
└── User Documentation/
    ├── Getting Started/
    ├── API Reference/
    └── Tutorials/
```

---

## File Placement Rules

### By File Type

| File Type | Location | Example |
|-----------|----------|---------|
| Runtime C# scripts | `Scripts/Runtime/{Module}/` | `PlayerController.cs` |
| Editor C# scripts | `Scripts/Editor/{Area}/` | `CustomInspector.cs` |
| Test scripts | `Scripts/Tests/{Type}/` | `PlayerTests.cs` |
| ScriptableObjects | `Resources/{Category}/` | `GameSettings.asset` |
| Planning docs | `Documentation/AI Use/{Framework}/` | `master_plan.md` |

### By Namespace

| Namespace | Folder Path |
|-----------|-------------|
| `{ROOT}.Core` | `Scripts/Runtime/Core/` |
| `{ROOT}.Core.Events` | `Scripts/Runtime/Core/Events/` |
| `{ROOT}.Editor` | `Scripts/Editor/` |
| `{ROOT}.Modules.{Module}` | `Scripts/Runtime/Modules/{Module}/` |
| `{ROOT}.Tools` | `Scripts/Runtime/Tools/` |

---

## Reference Projects

### {REFERENCE_PROJECT_1}

**Path:** `{REFERENCE_PATH_1}`

**Contribution:** {What patterns/code can be leveraged}

```
{REFERENCE_PROJECT_1}/
├── Scripts/
│   ├── Core/
│   └── Modules/
└── ...
```

---

## Template Usage

### AI Generation

The AI can generate this document by:

1. Scanning existing project structure
2. Asking user for root path and conventions
3. Incorporating reference project structures

### User Provided

User may provide their own `folder_and_file_trees.md` with project-specific structure.

---

**Template Version**: 4.0
**Framework**: Vexstorm Pattern Framework v2
**©2026 Vexstorm Studios – All Rights Reserved**
