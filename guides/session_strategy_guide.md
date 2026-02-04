# Session Strategy Guide v4.0

**Vexstorm Studios — Optimal Session Planning for Quality Preservation**
**©2026 Vexstorm Studios – All Rights Reserved**

---

## Purpose

Define **when and how to split work across sessions** to prevent context overload and maintain quality.

**Core Principle**: Split proactively. Quality never compromised for context.

---

## 1. Project Complexity Assessment

### Complexity Levels

| Level | Tasks | Features | Phases | Sessions Est. |
|-------|-------|----------|--------|---------------|
| **Simple** | <10 | <5 | 2-3 | 2-4 |
| **Moderate** | 10-30 | 5-15 | 3-4 | 5-10 |
| **Complex** | 30-60 | 15-30 | 4-6 | 10-20 |
| **Massive** | 60+ | 30+ | 6+ | 20+ |

---

## 2. Planning Session Separation

### Recommended Split

| Session | Focus | Output |
|---------|-------|--------|
| 1 | Requirements | `project_requirements.md` |
| 2 | Master Plan | `master_plan.md` |
| 3 | Phase Documents | `phases/P*_phase.md` |
| 4 | Features/Tasks | Feature/Task docs |
| 5 | Validation | Plan Index, Scope Tracker, Gate 4 |

### Simple Projects
Combine: Session 1-2, Session 3-5

---

## 3. Implementation Session Sizing

| Task Complexity | Tasks/Session |
|-----------------|---------------|
| Simple | 3-5 |
| Medium | 2-3 |
| Complex | 1 |
| Massive | 1 (may split) |

### Organize by Feature
```
Session 1: P1.F1 (all tasks)
Session 2: P1.F2 (all tasks)
Session 3: P2.F1 (all tasks)
...
```

---

## 4. Context Budget

### Consumption Estimates

| Activity | Context |
|----------|---------|
| Framework load | 15-20% |
| Project artifacts | 10-15% |
| Audit | 10% |
| Per task | 10-30% |

### Safe Zones

| Zone | Usage | Action |
|------|-------|--------|
| GREEN | 0-40% | Normal |
| YELLOW | 40-60% | Prepare handoff |
| ORANGE | 60-70% | Complete task, handoff |
| RED | 70-80% | Finish micro-step, handoff |
| CRITICAL | >80% | Emergency handoff |

---

## 5. Handoff Timing

### Proactive (Ideal)
- Context at 60-70%
- Feature complete
- Clean stopping point

### Reactive (Acceptable)
- Context approaching 75%
- Task complete but next won't fit

### Emergency (Avoid)
- Context >80%
- Unexpected session end

---

## 6. Session Boundaries

### Always Start New Session Before:
- Final Verification
- Complex Feature (Massive rating)
- Gap Resolution (>3 gaps)
- Phase transitions

### Always Start New Session After:
- Completing Phase
- Reaching 70% context
- Discovering multiple gaps

---

## 7. Anti-Patterns

| Anti-Pattern | Problem | Solution |
|--------------|---------|----------|
| Marathon Session | Quality degrades | Split proactively |
| Rushed Planning | Missing phases | Separate planning sessions |
| Optimistic Estimate | Emergency handoffs | Budget conservatively |
| Skip-the-Audit | Build on broken foundation | Audit every continuation |
| Context Denial | Quality crash | Respect limits |

---

## 8. Session Naming

```
{PROJECT}-{PHASE}-{NN}

VEXNET-PLAN-01   (Planning session 1)
VEXNET-IMPL-01   (Implementation session 1)
VEXNET-VERIFY-01 (Verification session 1)
VEXNET-GAP-01    (Gap resolution session)
```

---

## Quick Reference

### Session Budget Template
```
Framework:     ~20%
Artifacts:     ~15%
Audit:         ~10%
Available:     ~55%

With 55%:
- Simple: 3-5 tasks
- Medium: 2-3 tasks
- Complex: 1 task
```

---

**Version**: 4.0
**Framework**: Vexstorm Pattern Framework v2
**©2026 Vexstorm Studios – All Rights Reserved**
