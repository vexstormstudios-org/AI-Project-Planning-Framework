# {PROJECT_NAME} Project Namespaces

**Vexstorm Studios — Namespace Reference Template**
**©2026 Vexstorm Studios – All Rights Reserved**

---

## Purpose

This document defines the **authoritative namespace hierarchy** for the **{PROJECT_NAME}** project. All code must use these exact namespaces. The namespace structure mirrors the folder structure and organizes code by functional area.

> **⚠️ THIS DOCUMENT IS MANDATORY READING**
> Before creating ANY new code for {PROJECT_NAME}, you MUST consult this document.
> All namespaces must match exactly as defined here.
> See also: `folder_and_file_trees.md` for folder-to-namespace mapping.

---

## Summary

**Root Namespace**: `{ROOT_NAMESPACE}`

**Code Reference**: `{NamespacesFile}.cs` at `Scripts/Runtime/Core/`

---

## Index

| Section | Description |
|---------|-------------|
| [1. Core Namespaces](#1-core-namespaces) | Foundation systems, interfaces, events |
| [2. Editor Namespaces](#2-editor-namespaces) | Editor-only code, UI, tools |
| [3. Module Namespaces](#3-module-namespaces) | Feature modules |
| [4. Tools Namespaces](#4-tools-namespaces) | Utilities, reporting |

---

## 1. Core Namespaces

| Namespace | Purpose |
|-----------|---------|
| `{ROOT_NAMESPACE}` | Root namespace |
| `{ROOT_NAMESPACE}.Core` | Core structures, entry point |
| `{ROOT_NAMESPACE}.Core.Interfaces` | Core interfaces |
| `{ROOT_NAMESPACE}.Core.Events` | Event system |
| `{ROOT_NAMESPACE}.Core.Common` | Common structures (dictionaries, helpers) |

---

## 2. Editor Namespaces

| Namespace | Purpose |
|-----------|---------|
| `{ROOT_NAMESPACE}.Editor` | Editor root namespace |
| `{ROOT_NAMESPACE}.Editor.Core` | Editor core structures |
| `{ROOT_NAMESPACE}.Editor.Common` | Editor common utilities |
| `{ROOT_NAMESPACE}.Editor.UI` | Editor UI (dashboards, wizards) |
| `{ROOT_NAMESPACE}.Editor.Tools` | Editor tools and utilities |

---

## 3. Module Namespaces

### 3.1 {Module1} Module

| Namespace | Purpose |
|-----------|---------|
| `{ROOT_NAMESPACE}.Modules.{Module1}` | {Module1} root |
| `{ROOT_NAMESPACE}.Modules.{Module1}.Core` | {Module1} core structures |
| `{ROOT_NAMESPACE}.Modules.{Module1}.Common` | {Module1} common structures |
| `{ROOT_NAMESPACE}.Modules.{Module1}.Components` | {Module1} components |

### 3.2 {Module2} Module

| Namespace | Purpose |
|-----------|---------|
| `{ROOT_NAMESPACE}.Modules.{Module2}` | {Module2} root |
| `{ROOT_NAMESPACE}.Modules.{Module2}.Core` | {Module2} core structures |
| `{ROOT_NAMESPACE}.Modules.{Module2}.Common` | {Module2} common structures |

---

## 4. Tools Namespaces

| Namespace | Purpose |
|-----------|---------|
| `{ROOT_NAMESPACE}.Tools` | Tools root namespace |
| `{ROOT_NAMESPACE}.Tools.Reporting` | Reporter, logging |
| `{ROOT_NAMESPACE}.Tools.Utilities` | General utilities |

---

## Namespace Rules

### Naming Conventions

| Rule | Example |
|------|---------|
| Use PascalCase | `Vexstorm.ProjectName.Core` |
| Match folder structure | `Modules/Auth/` → `.Modules.Auth` |
| Keep hierarchy shallow | Max 4-5 levels deep |

### Folder-to-Namespace Mapping

| Folder Path | Namespace |
|-------------|-----------|
| `Scripts/Runtime/Core/` | `{ROOT_NAMESPACE}.Core` |
| `Scripts/Runtime/Core/Events/` | `{ROOT_NAMESPACE}.Core.Events` |
| `Scripts/Runtime/Modules/{Module}/` | `{ROOT_NAMESPACE}.Modules.{Module}` |
| `Scripts/Editor/` | `{ROOT_NAMESPACE}.Editor` |
| `Scripts/Editor/Tools/` | `{ROOT_NAMESPACE}.Editor.Tools` |

---

## Template Usage

### AI Generation

The AI can generate this document by asking:

1. What is your root namespace?
2. What modules will your project have?
3. Any special namespace conventions?

### User Provided

User may provide their own `project_namespaces.md` with project-specific namespaces.

---

**Template Version**: 4.0
**Framework**: Vexstorm Pattern Framework v2
**©2026 Vexstorm Studios – All Rights Reserved**
