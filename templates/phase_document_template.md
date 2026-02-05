# Phase {P#} — {Phase Title}

**{PROJECT_NAME} — Phase Documentation**
**©2026 Vexstorm Studios – All Rights Reserved**

---

# ═══════════════════════════════════════════════════════════════
# 🚨 PLANNING STATUS REMINDER
# ═══════════════════════════════════════════════════════════════
#
# This is a PLANNING DOCUMENT. Creating this document is part of
# the PHASE_DOCUMENTS stage. Implementation is NOT yet authorized.
#
# After ALL phase documents are created:
# → Next stage: FEATURE_DOCUMENTS (create ALL feature docs)
# → Then: PLAN_VALIDATION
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

## Phase Overview

| Field | Value |
|-------|-------|
| **Phase ID** | P{#} |
| **Phase Title** | {Phase Title} |
| **Status** | {Not Started / In Progress / Verified / Complete} |
| **Progress** | {0-100}% |
| **Features** | {count} |
| **Tasks** | {count} |

---

## 1. Phase Goal

{Clear description of what this phase accomplishes and why it's important to the overall project}

---

## 2. Phase Boundaries

### In Scope (This Phase Includes)

- {Specific deliverable 1}
- {Specific deliverable 2}
- {Specific deliverable 3}

### Out of Scope (Explicitly NOT This Phase)

- {Item handled in different phase}
- {Item not part of project}

---

## 3. Requirements Mapped

| Requirement ID | Requirement | Addressed By |
|----------------|-------------|--------------|
| REQ-{###} | {Requirement description} | P{#}.F{#} |
| REQ-{###} | {Requirement description} | P{#}.F{#} |

---

## 4. Reference Projects

| Project | Contribution to This Phase |
|---------|---------------------------|
| {Reference Project 1} | {What patterns/code can be leveraged} |
| {Reference Project 2} | {What patterns/code can be leveraged} |

---

## 5. Pattern References

The following patterns from `example_patterns.md` are relevant to this phase:

| Pattern | Usage in This Phase |
|---------|---------------------|
| **{Pattern Name}** | {How it will be used} |
| **{Pattern Name}** | {How it will be used} |

**Example Pattern References:**
- **Pattern Reference**: Singleton Patterns (example_patterns.md)
- **Pattern Reference**: Central Core Class Pattern (example_patterns.md)
- **Pattern Reference**: Module System Pattern (example_patterns.md)

---

## 6. Features in This Phase

| Feature ID | Feature Title | Tasks | Priority | Status |
|------------|---------------|-------|----------|--------|
| P{#}.F1 | {Feature 1 Title} | {count} | {High/Medium/Low} | {status} |
| P{#}.F2 | {Feature 2 Title} | {count} | {priority} | {status} |
| P{#}.F3 | {Feature 3 Title} | {count} | {priority} | {status} |

---

## 7. Dependencies

### Phase Dependencies

| Depends On | Type | Status | Notes |
|------------|------|--------|-------|
| P{#-1} | Must complete first | {status} | {notes} |

### External Dependencies

| Dependency | Type | Status | Notes |
|------------|------|--------|-------|
| {External system/library} | {Required/Optional} | {Available/Pending} | {notes} |

---

## 8. Context Considerations

### Estimated Context Load

| Activity | Estimated Context |
|----------|------------------|
| Phase documentation | {X}% |
| Feature documents | {X}% per feature |
| Implementation | {X}% per task |

### Session Recommendation

| Recommendation | Value |
|----------------|-------|
| **Features per session** | {N} |
| **Tasks per session** | {N} |
| **Recommended session split** | {description} |

---

## 9. Success Criteria

This phase is complete when:

- [ ] All features (P{#}.F1 through P{#}.F{N}) are Verified
- [ ] All tasks within features are Verified
- [ ] Integration between features is verified
- [ ] Phase gap check completed with no Critical/High gaps
- [ ] All mapped requirements are satisfied

---

## 10. Phase Validation Checklist

```markdown
## Phase Validation — P{#}

### Structure Validation
- [ ] All features have acceptance criteria
- [ ] All features have 3+ tasks
- [ ] All tasks have acceptance criteria
- [ ] Dependencies are correctly mapped

### Requirement Validation
- [ ] All requirements mapped in Section 3 are addressed by features
- [ ] No requirements are missing from this phase
- [ ] No scope creep (items outside phase boundaries)

### Pattern Validation
- [ ] Relevant patterns identified from example_patterns.md
- [ ] Pattern usage is appropriate for features

### Consistency Validation
- [ ] Phase aligns with Master Plan goals
- [ ] Phase boundaries match Master Plan scope
- [ ] No conflicts with other phases

**Validation Result**: [ ] PASSED  [ ] FAILED — Issues: {list}
```

---

## 11. Gap Check Report

> **Perform after phase document is complete, before feature implementation**

```markdown
## Phase Gap Check — P{#}

### Comparison Against:
- [ ] master_plan.md
- [ ] project_requirements.md
- [ ] project_code_standards.md
- [ ] folder_and_file_trees.md
- [ ] example_patterns.md

### Gaps Found:
| Gap ID | Category | Description | Severity | Resolution |
|--------|----------|-------------|----------|------------|
| {GAP-###} | {category} | {description} | {severity} | {resolution} |

### Gap Check Result
- [ ] **NO GAPS** — Phase document is complete and aligned
- [ ] **GAPS FOUND** — Requires correction before proceeding

### Corrections Required:
{List any corrections needed}

**Gap Check Completed By**: Vex
**Date**: {date}
```

---

## Feature Documents

Detailed feature documents are located at:

- `features/P{#}_F1_{feature_name}.md`
- `features/P{#}_F2_{feature_name}.md`
- `features/P{#}_F3_{feature_name}.md`

---

## Document Metadata

| Field | Value |
|-------|-------|
| **Document** | P{#}_phase.md |
| **Created** | {date} |
| **Last Updated** | {date} |
| **Framework** | Vexstorm Pattern Framework v2 |

---

**©2026 Vexstorm Studios – All Rights Reserved**
