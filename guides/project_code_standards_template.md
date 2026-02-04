# {PROJECT_NAME} Project Code Standards

**Vexstorm Studios — Project Code Standards Template**
**©2026 Vexstorm Studios – All Rights Reserved**

---

## Purpose

This document defines the absolute code standards, conventions, and requirements for all development on the **{PROJECT_NAME}** project. All AI assistants and contributors must adhere to these standards without exception.

> **⚠️ THIS DOCUMENT IS MANDATORY READING**
> Before implementing ANY code for {PROJECT_NAME}, you MUST read this entire document.
> The 10 Core Laws are NON-NEGOTIABLE.
> Failure to follow these standards will result in rejected code.

---

## Index

1. [The 10 Core Laws](#the-10-core-laws)
2. [Namespace Standards](#namespace-standards)
3. [Code Organization Standards](#code-organization-standards)
4. [Naming Conventions](#naming-conventions)
5. [Comment and Documentation Standards](#comment-and-documentation-standards)
6. [Error Handling Standards](#error-handling-standards)
7. [Testing Guidelines](#testing-guidelines)
8. [Performance Standards](#performance-standards)
9. [Related Documents](#related-documents)

---

## The 10 Core Laws

**These laws are ABSOLUTE. No exceptions. No excuses. No workarounds.**

### LAW 1 — Completeness (No Placeholders)

Every line of code, every document section, every deliverable must be **complete and functional**.

**Prohibited:**
- `// TODO: implement later`
- `// ... rest of implementation`
- `throw new NotImplementedException()`
- Stub methods returning fake data
- Empty function bodies
- Placeholder comments

**Required:** Complete, working, production-ready output.

---

### LAW 2 — Reuse First (No Duplication)

Before creating ANY new code, function, class, or component:

1. **Search** existing codebase thoroughly
2. **Identify** reusable components
3. **Extend** existing code when possible
4. **Create new** only when truly required

Duplication is failure. Reuse is excellence.

---

### LAW 3 — No Assumptions

If ANY aspect is unclear:

1. **STOP** immediately
2. **ASK** for clarification
3. **WAIT** for response
4. **THEN** proceed

Never guess intent, implementation details, or expected behavior.

---

### LAW 4 — No Fabrication (No Deception)

All output must be:

- **Verifiable** — can be tested
- **Correct** — actually works
- **Honest** — no false claims

Never generate false, misleading, or nonfunctional information.

---

### LAW 5 — Preservation (No Destruction)

Existing functionality is sacred.

- **Never delete** working code without explicit approval
- **Never break** existing features
- **Always preserve** backward compatibility unless explicitly directed otherwise

---

### LAW 6 — Pattern Integrity

All work must align with:

- The active **Pattern Stage** (PLANNING, IMPLEMENTATION, FINAL_VERIFICATION)
- The **Nested Plan Hierarchy** (MP → P# → P#.F# → P#.F#.T#)
- The **Implementation Cycle** (The Loop)
- The **master_pattern_orchestration.md** framework

Pattern drift is prohibited.

---

### LAW 7 — Verification-First

Before marking ANY work complete:

1. **Verify** against acceptance criteria
2. **Verify** code compiles/runs
3. **Verify** integration points work
4. **Verify** no regressions introduced

Unverified work is incomplete work.

---

### LAW 8 — Documentation & Memory Sync

All work must be:

- **Documented** in appropriate artifacts
- **Tracked** in Scope Tracker
- **Recorded** in Session Memory
- **Synchronized** across all project documents

Undocumented work may as well not exist.

---

### LAW 9 — Context Memory Management

Context limitations are real constraints that must be respected.

**Rules:**
- Monitor context usage continuously
- **Never reduce quality** to fit context constraints
- **Never skip verification** due to context limits
- Trigger handoff at 70% context usage (proactive)
- Emergency handoff at 80% (reactive)
- Quality is preserved through proper handoffs, not compromised implementations

---

### LAW 10 — Prior Work Audit (Trust But Verify)

**Every continuation session MUST begin with verification of prior work.**

Before implementing ANY new work in a continuation session:

1. **Compare** scope_tracker.md claims against actual file state
2. **Verify** "Verified" tasks are truly complete:
   - Files exist
   - Code compiles
   - No placeholders or stubs
   - Integrations are wired
   - Acceptance criteria are met
3. **Produce** an Audit Report before proceeding
4. **If gaps found:** Create Gap Report and resolve BEFORE new work

**This is NON-NEGOTIABLE. This step cannot be skipped.**

---

## Namespace Standards

### Root Namespace Structure

{Define your root namespace here}

```
{ROOT_NAMESPACE}
├── {ROOT_NAMESPACE}.Core
├── {ROOT_NAMESPACE}.Editor
├── {ROOT_NAMESPACE}.{Module1}
└── {ROOT_NAMESPACE}.{Module2}
```

### Namespace Hierarchy

| Namespace | Purpose |
|-----------|---------|
| `{ROOT_NAMESPACE}` | Root namespace |
| `{ROOT_NAMESPACE}.Core` | Core structures |
| `{ROOT_NAMESPACE}.Editor` | Editor-only code |
| `{ROOT_NAMESPACE}.Common` | Shared utilities |

> **See Also**: `project_namespaces.md` for complete namespace reference.

---

## Code Organization Standards

### File Placement

| Code Type | Location |
|-----------|----------|
| Runtime code | `Scripts/Runtime/` |
| Editor code | `Scripts/Editor/` |
| Tests | `Scripts/Tests/` |

> **See Also**: `folder_and_file_trees.md` for complete directory structure.

### Class Structure

```csharp
namespace {NAMESPACE}
{
    /// <summary>
    /// {Class description}
    /// </summary>
    public class {ClassName}
    {
        #region Constants
        // Constants here
        #endregion

        #region Fields
        // Private fields here
        #endregion

        #region Properties
        // Public properties here
        #endregion

        #region Constructors
        // Constructors here
        #endregion

        #region Public Methods
        // Public methods here
        #endregion

        #region Private Methods
        // Private methods here
        #endregion
    }
}
```

---

## Naming Conventions

### General Rules

| Element | Convention | Example |
|---------|------------|---------|
| Classes | PascalCase | `PlayerController` |
| Interfaces | IPascalCase | `INetworkProvider` |
| Methods | PascalCase | `Initialize()` |
| Properties | PascalCase | `IsActive` |
| Private fields | _camelCase | `_playerHealth` |
| Local variables | camelCase | `currentSpeed` |
| Constants | UPPER_SNAKE | `MAX_PLAYERS` |
| Parameters | camelCase | `targetPosition` |

### Specific Patterns

| Pattern | Naming | Example |
|---------|--------|---------|
| Event handlers | On{Event} | `OnPlayerJoined` |
| Boolean properties | Is/Has/Can prefix | `IsConnected`, `HasInventory` |
| Async methods | {Name}Async | `LoadDataAsync` |

---

## Comment and Documentation Standards

### XML Documentation Required For:

- All public classes
- All public methods
- All public properties
- All interfaces

### Format

```csharp
/// <summary>
/// Brief description of the member.
/// </summary>
/// <param name="paramName">Parameter description.</param>
/// <returns>Return value description.</returns>
/// <exception cref="ExceptionType">When this exception is thrown.</exception>
public ReturnType MethodName(ParamType paramName)
```

### Inline Comments

- Use sparingly
- Explain **why**, not **what**
- Never leave TODO/FIXME comments in delivered code

---

## Error Handling Standards

### Exception Handling

```csharp
try
{
    // Operation that may fail
}
catch (SpecificException ex)
{
    // Handle specific exception
    Reporter.Log(ReportType.Error, $"Operation failed: {ex.Message}");
    throw; // Re-throw if cannot recover
}
```

### Validation

- Validate all public method parameters
- Use guard clauses for early returns
- Never silently swallow exceptions

---

## Testing Guidelines

### Test Naming

```
{MethodName}_{Scenario}_{ExpectedResult}
```

Example: `Initialize_WhenNotActivated_SetsIsActivatedTrue`

### Test Structure

```csharp
[Test]
public void TestName()
{
    // Arrange
    var sut = new SystemUnderTest();
    
    // Act
    var result = sut.MethodToTest();
    
    // Assert
    Assert.That(result, Is.EqualTo(expected));
}
```

---

## Performance Standards

### Memory

- Avoid allocations in hot paths
- Pool frequently created objects
- Use structs for small, value-type data

### General

- Profile before optimizing
- Document performance-critical code
- Prefer clarity over micro-optimization

---

## Related Documents

| Document | Purpose | Required |
|----------|---------|----------|
| `project_namespaces.md` | Authoritative namespace definitions | ✓ Required |
| `example_patterns.md` | Proven implementation patterns | ✓ Required |
| `folder_and_file_trees.md` | Directory structure reference | ✓ Required |
| `network_framework.md` | Network architecture (if applicable) | ○ If Available |

---

## Template Usage

### AI Generation

The AI can generate this document based on user preferences by asking:

1. What is your root namespace?
2. What programming language/framework?
3. Any specific coding conventions to follow?
4. What modules/systems will exist?

### User Provided

User may provide their own `project_code_standards.md` following this structure.

---

**Template Version**: 4.0
**Framework**: Vexstorm Pattern Framework v2
**©2026 Vexstorm Studios – All Rights Reserved**
