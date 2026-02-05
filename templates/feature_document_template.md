# Feature P{#}.F{#} — {Feature Title}

**{PROJECT_NAME} — Feature Documentation**
**©2026 Vexstorm Studios – All Rights Reserved**

---

# ═══════════════════════════════════════════════════════════════
# 🚨 PLANNING STATUS REMINDER
# ═══════════════════════════════════════════════════════════════
#
# This is a PLANNING DOCUMENT. Creating this document is part of
# the FEATURE_DOCUMENTS stage. Implementation is NOT yet authorized.
#
# After ALL feature documents for ALL phases are created:
# → Next stage: PLAN_VALIDATION
# → Only THEN: IMPLEMENTATION authorized
#
# You CANNOT implement code until ALL planning gates pass.
# See PLANNING_GATES.md for stage definitions.
#
# ═══════════════════════════════════════════════════════════════

---

> **⚠️ CRITICAL FOR AI DEVELOPERS:**
> Before implementing ANY code, you MUST read and understand:
> - **`project_requirements.md`** — Authoritative requirements for project
> - **`guides/project_code_standards.md`** — The 10 Core Laws and all coding standards
> - **`guides/example_patterns.md`** — Proven implementation patterns to follow
> - **`guides/folder_and_file_trees.md`** — Required directory structure for script placement
> - **`guides/project_namespaces.md`** — Authoritative namespace definitions
> - **`guides/network_framework.md`** — Network architecture *(if available)*
>
> **Non-compliance with these documents is a critical failure.**

---

## Feature Overview

| Field | Value |
|-------|-------|
| **Feature ID** | P{#}.F{#} |
| **Feature Title** | {Feature Title} |
| **Parent Phase** | P{#} — {Phase Title} |
| **Status** | {Not Started / In Progress / Verified / Complete} |
| **Progress** | {0-100}% |
| **Tasks** | {count} |
| **Complexity** | {Low / Medium / High / Massive} |

---

## 1. Feature Description

{Detailed description of what this feature provides and why it's needed}

---

## 2. Feature Boundaries

### In Scope (This Feature Includes)

- {Specific deliverable 1}
- {Specific deliverable 2}
- {Specific deliverable 3}

### Out of Scope (Explicitly NOT This Feature)

- {Item handled in different feature}
- {Item not part of this feature}

---

## 3. Requirements Mapped

| Requirement ID | Requirement | Task |
|----------------|-------------|------|
| REQ-{###} | {Requirement description} | P{#}.F{#}.T{#} |
| REQ-{###} | {Requirement description} | P{#}.F{#}.T{#} |

---

## 4. Reference Projects

| Project | Contribution to This Feature |
|---------|------------------------------|
| {Reference Project 1} | {Specific code/pattern to leverage} |
| {Reference Project 2} | {Specific code/pattern to leverage} |

---

## 5. Pattern References

The following patterns from `example_patterns.md` are applicable to this feature:

| Pattern | Usage in This Feature |
|---------|----------------------|
| **{Pattern Name}** | {Specific usage} |
| **{Pattern Name}** | {Specific usage} |

**Pattern References:**
- **Pattern Reference**: {Pattern Name} (example_patterns.md)
- **Pattern Reference**: {Pattern Name} (example_patterns.md)

---

## 6. Acceptance Criteria

This feature is complete when:

- [ ] {Specific, testable criterion 1}
- [ ] {Specific, testable criterion 2}
- [ ] {Specific, testable criterion 3}
- [ ] All tasks are Verified
- [ ] Integration with dependent features works
- [ ] No Critical/High gaps remain

---

## 7. Dependencies

### Feature Dependencies

| Depends On | Type | Status | Notes |
|------------|------|--------|-------|
| P{#}.F{#} | Must complete first | {status} | {notes} |

### Required by (Other features depend on this)

| Required By | Dependency Type |
|-------------|-----------------|
| P{#}.F{#} | {type} |

---

## 8. Tasks

### Task Summary

| Task ID | Task Title | Status | Complexity | Assignee |
|---------|------------|--------|------------|----------|
| P{#}.F{#}.T1 | {Task 1 Title} | {status} | {complexity} | Vex |
| P{#}.F{#}.T2 | {Task 2 Title} | {status} | {complexity} | Vex |
| P{#}.F{#}.T3 | {Task 3 Title} | {status} | {complexity} | Vex |

---

### Task P{#}.F{#}.T1 — {Task Title}

#### Description
{Detailed description of what this task accomplishes}

#### Acceptance Criteria
- [ ] {Criterion 1}
- [ ] {Criterion 2}
- [ ] {Criterion 3}

#### Dependencies
- {Dependency or "None"}

#### Files to Create/Modify
| File | Action | Namespace |
|------|--------|-----------|
| `{path/to/file.cs}` | Create | `{namespace}` |

#### Pattern Reference
- **Pattern Reference**: {Relevant Pattern} (example_patterns.md)

---

### Task P{#}.F{#}.T2 — {Task Title}

#### Description
{Detailed description}

#### Acceptance Criteria
- [ ] {Criterion 1}
- [ ] {Criterion 2}

#### Dependencies
- P{#}.F{#}.T1

#### Files to Create/Modify
| File | Action | Namespace |
|------|--------|-----------|
| `{path/to/file.cs}` | Modify | `{namespace}` |

#### Pattern Reference
- **Pattern Reference**: {Relevant Pattern} (example_patterns.md)

---

### Task P{#}.F{#}.T3 — {Task Title}

#### Description
{Detailed description}

#### Acceptance Criteria
- [ ] {Criterion 1}
- [ ] {Criterion 2}

#### Dependencies
- P{#}.F{#}.T2

#### Files to Create/Modify
| File | Action | Namespace |
|------|--------|-----------|
| `{path/to/file.cs}` | Create | `{namespace}` |

---

## 9. Implementation Notes

### Technical Approach
{High-level description of how this feature will be implemented}

### Key Integration Points
| Integration | Type | Notes |
|-------------|------|-------|
| {Component/System} | {API/Event/Direct} | {notes} |

### Known Challenges
- {Challenge 1 and mitigation}
- {Challenge 2 and mitigation}

---

## 10. Context Considerations

| Metric | Value |
|--------|-------|
| **Estimated context per task** | {X}% |
| **Total feature context** | {X}% |
| **Recommended tasks per session** | {N} |

---

## 11. Feature Validation Checklist

```markdown
## Feature Validation — P{#}.F{#}

### Structure Validation
- [ ] Minimum 3 tasks defined
- [ ] All tasks have acceptance criteria
- [ ] All tasks have dependencies defined
- [ ] Files to create/modify are specified

### Requirement Validation
- [ ] All mapped requirements are addressed by tasks
- [ ] Acceptance criteria are testable
- [ ] No requirements missing

### Pattern Validation
- [ ] Relevant patterns identified
- [ ] Pattern usage is appropriate

### Consistency Validation
- [ ] Feature aligns with Phase goals
- [ ] Feature boundaries match Phase scope
- [ ] No conflicts with other features

**Validation Result**: [ ] PASSED  [ ] FAILED — Issues: {list}
```

---

## 12. Gap Check Report

> **Perform after feature document is complete, before task implementation**

```markdown
## Feature Gap Check — P{#}.F{#}

### Comparison Against:
- [ ] master_plan.md
- [ ] P{#}_phase.md (parent phase)
- [ ] project_requirements.md
- [ ] project_code_standards.md
- [ ] folder_and_file_trees.md
- [ ] example_patterns.md

### Gaps Found:
| Gap ID | Category | Description | Severity | Resolution |
|--------|----------|-------------|----------|------------|
| {GAP-###} | {category} | {description} | {severity} | {resolution} |

### Gap Check Result
- [ ] **NO GAPS** — Feature document is complete and aligned
- [ ] **GAPS FOUND** — Requires correction before proceeding

### Corrections Required:
{List any corrections needed}

**Gap Check Completed By**: Vex
**Date**: {date}
```

---

## Document Metadata

| Field | Value |
|-------|-------|
| **Document** | P{#}_F{#}_{feature_name}.md |
| **Created** | {date} |
| **Last Updated** | {date} |
| **Framework** | Vexstorm Pattern Framework v2 |

---

**©2026 Vexstorm Studios – All Rights Reserved**
