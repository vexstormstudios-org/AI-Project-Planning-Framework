# Prior Work Audit Report Template v4.0

**Vexstorm Studios — Trust But Verify**
**©2026 Vexstorm Studios – All Rights Reserved**

---

> **Purpose**: Document mandatory audit at start of every continuation session.
> **Rule**: No new implementation until audit passes or gaps are documented.

---

# Prior Work Audit Report — {PROJECT_NAME}

## Audit Metadata

| Field | Value |
|-------|-------|
| **Audit Date** | {YYYY-MM-DD HH:MM} |
| **Auditor** | Vex |
| **Session** | {Session ID} |
| **Previous Session** | {Previous session ID} |
| **Time Since Last Session** | {Duration} |

---

## 1. Document State Verification

### Framework Files
| File | Exists | Loaded | Status |
|------|--------|--------|--------|
| rules.md | ☐/☑ | ☐/☑ | {OK/Issues} |
| master_pattern_orchestration.md | ☐/☑ | ☐/☑ | {status} |
| implementation_cycle_pattern.md | ☐/☑ | ☐/☑ | {status} |
| final_verification_process.md | ☐/☑ | ☐/☑ | {status} |

### Project Files
| File | Exists | Current | Status |
|------|--------|---------|--------|
| project_requirements.md | ☐/☑ | ☐/☑ | {status} |
| master_plan.md | ☐/☑ | ☐/☑ | {status} |
| plan_index.md | ☐/☑ | ☐/☑ | {status} |
| scope_tracker.md | ☐/☑ | ☐/☑ | {status} |

---

## 2. Scope Tracker vs Reality Check

### Summary
| Metric | Tracker Claims | Audit Verified |
|--------|----------------|----------------|
| Tasks "Verified" | {N} | {N} |
| Tasks "In Progress" | {N} | {N} |
| Tasks Actually Complete | — | {N} |
| Tasks With Issues | — | {N} |

---

## 3. Task-by-Task Verification

### P{N}.F{N}.T{N} — {Task Title}

| Check | Result | Notes |
|-------|--------|-------|
| **Claimed Status** | {status} | |
| **Files Exist** | ☐ Pass ☐ Fail | {files checked} |
| **Code Compiles** | ☐ Pass ☐ Fail ☐ N/A | {errors if any} |
| **No Placeholders** | ☐ Pass ☐ Fail | {TODOs found} |
| **No Stub Code** | ☐ Pass ☐ Fail | {stubs found} |
| **Imports Complete** | ☐ Pass ☐ Fail | {missing} |
| **Integration Wired** | ☐ Pass ☐ Fail | {issues} |
| **Criteria Met** | ☐ Pass ☐ Fail | {unmet criteria} |
| **ACTUAL STATUS** | {VERIFIED/INCOMPLETE/BROKEN} | |

**Issues Found**: {list or "None"}

_(Repeat for each task needing verification)_

---

## 4. Code Quality Spot Check

### Placeholder Scan
| File | Line | Content | Severity |
|------|------|---------|----------|
| {file} | {line} | {placeholder} | {severity} |

### Compilation Status
| Project | Compiles | Errors | Warnings |
|---------|----------|--------|----------|
| {project} | ☐/☑ | {N} | {N} |

---

## 5. Gap Summary

| Gap ID | Task | Category | Severity | Description |
|--------|------|----------|----------|-------------|
| GAP-{N} | {P#.F#.T#} | {category} | {severity} | {brief} |

**Total Gaps**: {N} | **Critical**: {N} | **High**: {N}

---

## 6. Audit Verdict

### Result

☐ **PASSED** — Clear to proceed with new work
☐ **FAILED** — Gaps must be resolved first

### If Failed
- **Blocking Gaps**: {list}
- **Action Required**: Create Gap Report, resolve before proceeding

### Recommendation
{CLEAR TO PROCEED at P#.F#.T# / MUST RESOLVE GAPS FIRST}

---

## Audit Certification

```
Audit completed: {timestamp}
Auditor: Vex
Verdict: {PASSED/FAILED}
```

---

**Template Version**: 4.0
**Framework**: Vexstorm Pattern Framework v2
**©2026 Vexstorm Studios – All Rights Reserved**
