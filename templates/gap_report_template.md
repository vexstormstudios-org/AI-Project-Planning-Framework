# Gap Report Template v4.0

**Vexstorm Studios — Systematic Gap Detection & Resolution**
**©2026 Vexstorm Studios – All Rights Reserved**

---

> **Purpose**: Document, track, and resolve gaps discovered during audits or verification.
> **Rule**: Critical/High gaps MUST be resolved before new implementation work.

---

# Gap Report — {PROJECT_NAME}

## Report Metadata

| Field | Value |
|-------|-------|
| **Report ID** | GAP-REPORT-{YYYYMMDD}-{NN} |
| **Project Name** | {project_name} |
| **Report Created** | {date} |
| **Report Created By** | Vex |
| **Trigger** | {Audit / Verification / User Report / Implementation Discovery} |
| **Report Status** | {ACTIVE / ALL_RESOLVED / ARCHIVED} |
| **Last Updated** | {date} |

---

## Executive Summary

| Metric | Count |
|--------|-------|
| **Total Gaps Identified** | {N} |
| **Critical Severity** | {N} |
| **High Severity** | {N} |
| **Medium Severity** | {N} |
| **Low Severity** | {N} |
| **Gaps Resolved** | {N} |
| **Gaps Remaining** | {N} |

### Blocking Status

| Status | Value |
|--------|-------|
| **New Implementation Blocked** | {YES/NO} |
| **Blocking Gaps** | {List Gap IDs or "None"} |

---

## Gap Inventory

### GAP-001: {Short Descriptive Title}

| Field | Value |
|-------|-------|
| **Gap ID** | GAP-001 |
| **Severity** | {Critical / High / Medium / Low} |
| **Category** | {Implementation / Documentation / Integration / Verification / Compilation} |
| **Related Plan ID** | {P#.F#.T#} |
| **Discovered During** | {Audit / Verification / Implementation / Testing} |
| **Discovery Date** | {date} |

#### Description
{Detailed description of what is missing, broken, or incomplete}

#### Impact
{What doesn't work or breaks because of this gap}

#### Evidence
{How this was discovered — specific files, error messages, test results}

#### Root Cause Analysis
{Why did this gap occur?}

#### Remediation Plan
{Step-by-step plan to fix this gap}

#### Gap Plan Assignment

| Field | Value |
|-------|-------|
| **Gap Plan ID** | {P#.F#.T#-G1} |
| **Added to Plan Index** | {YES/NO} |
| **Added to Scope Tracker** | {YES/NO} |

#### Resolution Tracking

| Field | Value |
|-------|-------|
| **Status** | {OPEN / IN PROGRESS / RESOLVED / VERIFIED} |
| **Resolution Date** | {date or "—"} |
| **Resolution Notes** | {What was done to fix it} |
| **Verified By** | {Vex / User} |

---

### GAP-002: {Title}

_(Copy the GAP-001 structure for each additional gap)_

---

## Remediation Priority Order

| Priority | Gap ID | Severity | Reason |
|----------|--------|----------|--------|
| 1 | GAP-{N} | Critical | {reason} |
| 2 | GAP-{N} | High | {reason} |
| 3 | GAP-{N} | Medium | {reason} |

---

## Gap Plan Integration

### Plan Index Additions
```markdown
## Gap Plans
- **P#.F#.T#-G1** — Fix for GAP-001: {title}
- **P#.F#.T#-G2** — Fix for GAP-002: {title}
```

### Scope Tracker Additions
```markdown
| P#.F#.T#-G1 | Gap | Fix: {title} | Ready for Work | 0% | GAP-001 | {severity} | {date} |
```

---

## Severity Definitions

| Severity | Definition | Blocks New Work? | Resolution Deadline |
|----------|------------|------------------|---------------------|
| **Critical** | Core functionality broken | YES | Immediate |
| **High** | Important feature incomplete | YES | Before next task |
| **Medium** | Feature has issues | NO | Within 2 sessions |
| **Low** | Minor/cosmetic issue | NO | When convenient |

---

## Category Definitions

| Category | Description |
|----------|-------------|
| **Implementation** | Code missing, incomplete, or placeholder |
| **Documentation** | Docs missing or incorrect |
| **Integration** | Components don't connect properly |
| **Verification** | Tests missing or criteria unmet |
| **Compilation** | Code doesn't compile |

---

## Resolution Log

| Gap ID | Title | Resolved Date | Resolution Summary |
|--------|-------|---------------|-------------------|
| GAP-{N} | {title} | {date} | {summary} |

---

## Lessons Learned

### Patterns Identified
- {Pattern that led to gaps}

### Prevention Recommendations
- {How to prevent similar gaps}

---

**Template Version**: 4.0
**Framework**: Vexstorm Pattern Framework v2
**©2026 Vexstorm Studios – All Rights Reserved**
