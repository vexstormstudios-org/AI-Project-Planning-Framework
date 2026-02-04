# {PROJECT_NAME} Example Patterns Reference

**Vexstorm Studios — Implementation Patterns Template**
**©2026 Vexstorm Studios – All Rights Reserved**

---

## Purpose

This document captures proven implementation patterns that should be leveraged, adapted, and improved upon for **{PROJECT_NAME}** development. These patterns represent established coding practices that work well and align with the 10 Core Laws.

> **⚠️ THIS DOCUMENT IS MANDATORY READING**
> Before implementing ANY code for {PROJECT_NAME}, you MUST review these patterns.
> These patterns have been proven in production and should be followed.
> See also: `project_code_standards.md` for the 10 Core Laws.

---

## Index

1. [Pattern Usage Guidelines](#pattern-usage-guidelines)
2. [Singleton Patterns](#singleton-patterns)
3. [Central Core Class Pattern](#central-core-class-pattern)
4. [Module System Pattern](#module-system-pattern)
5. [Event System Pattern](#event-system-pattern)
6. [Reporting System Pattern](#reporting-system-pattern)
7. [Helper Utilities Pattern](#helper-utilities-pattern)
8. [Configuration Pattern](#configuration-pattern)
9. [Properties Dictionary Pattern](#properties-dictionary-pattern)
10. [Extension Methods Pattern](#extension-methods-pattern)

---

## Pattern Usage Guidelines

### When to Use These Patterns

| Pattern | Use When |
|---------|----------|
| Singleton | Global access needed, single instance required |
| Central Core | Need unified entry point for subsystems |
| Module System | Features should be pluggable/optional |
| Event System | Decoupled communication between components |
| Reporting | Centralized logging/debugging |
| Helper Utilities | Common operations repeated across codebase |
| Configuration | Persistent settings management |
| Properties Dictionary | Dynamic key-value storage |
| Extension Methods | Extending types without modification |

### Pattern Reference in Plans

When creating Phase or Feature documents, reference patterns like:

```markdown
**Pattern Reference**: Singleton Patterns (example_patterns.md)
**Pattern Reference**: Central Core Class Pattern (example_patterns.md)
```

---

## Singleton Patterns

**Purpose:** Ensure a class has only one instance and provide global access to it.

### Basic Singleton

```csharp
namespace {ROOT_NAMESPACE}.Core
{
    /// <summary>
    /// Basic singleton pattern implementation.
    /// </summary>
    public class {ClassName}
    {
        private static {ClassName} _instance;
        private static readonly object _lock = new object();

        public static {ClassName} Instance
        {
            get
            {
                if (_instance == null)
                {
                    lock (_lock)
                    {
                        if (_instance == null)
                        {
                            _instance = new {ClassName}();
                        }
                    }
                }
                return _instance;
            }
        }

        private {ClassName}()
        {
            // Private constructor prevents external instantiation
            Initialize();
        }

        private void Initialize()
        {
            // Initialization logic
        }
    }
}
```

### Unity MonoBehaviour Singleton

```csharp
namespace {ROOT_NAMESPACE}.Core
{
    /// <summary>
    /// MonoBehaviour singleton that persists across scenes.
    /// </summary>
    public class {ClassName} : MonoBehaviour
    {
        private static {ClassName} _instance;
        
        public static {ClassName} Instance
        {
            get
            {
                if (_instance == null)
                {
                    _instance = FindObjectOfType<{ClassName}>();
                    if (_instance == null)
                    {
                        var go = new GameObject("{ClassName}");
                        _instance = go.AddComponent<{ClassName}>();
                        DontDestroyOnLoad(go);
                    }
                }
                return _instance;
            }
        }

        private void Awake()
        {
            if (_instance != null && _instance != this)
            {
                Destroy(gameObject);
                return;
            }
            _instance = this;
            DontDestroyOnLoad(gameObject);
        }
    }
}
```

### Key Characteristics

- **Thread-safe** initialization with double-check locking
- **Lazy initialization** — created only when first accessed
- **Global access** via static Instance property
- **Private constructor** prevents external instantiation

---

## Central Core Class Pattern

**Purpose:** Provides a single static entry point that initializes all core subsystems and provides global access to essential services.

### Pattern Overview

```csharp
namespace {ROOT_NAMESPACE}.Core
{
    /// <summary>
    /// Central entry point for {PROJECT_NAME}. Initializes all core subsystems
    /// and provides static access to essential services.
    /// </summary>
    public class {PROJECT_NAME}Core
    {
        #region Version Information
        
        public static string VersionNumber => "1.0.0";
        public static string Name => "{PROJECT_NAME}";
        public const string MenuRoot = "{COMPANY}/{PROJECT_NAME}";
        
        #endregion

        #region Core Subsystems
        
        public static {PROJECT_NAME}Helper Helper { get; private set; }
        public static {PROJECT_NAME}Events Events { get; private set; }
        public static {PROJECT_NAME}Properties Properties { get; private set; }
        
        #endregion

        #region Initialization
        
        public static bool IsActivated { get; private set; }

        static {PROJECT_NAME}Core()
        {
            IsActivated = false;
            Initialize();
        }

        private static void Initialize()
        {
            // Initialize in dependency order
            Helper = new {PROJECT_NAME}Helper();
            Properties = new {PROJECT_NAME}Properties();
            Events = new {PROJECT_NAME}Events();

            IsActivated = true;
        }
        
        #endregion
    }
}
```

### Key Characteristics

- **Static class with static properties** for global access
- **Ordered initialization** respecting dependencies
- **IsActivated flag** prevents double initialization
- **Version information** centralized

---

## Module System Pattern

**Purpose:** Provides a modular architecture where features can be added/removed without breaking core code.

### Interface Pattern

```csharp
namespace {ROOT_NAMESPACE}.Modules
{
    /// <summary>
    /// Contract for all modules.
    /// </summary>
    public interface I{PROJECT_NAME}Module
    {
        /// <summary>
        /// Unique identifier for this module.
        /// </summary>
        string ModuleId { get; }

        /// <summary>
        /// Display name for this module.
        /// </summary>
        string ModuleName { get; }

        /// <summary>
        /// Required dependencies that must be initialized first.
        /// </summary>
        List<Type> Dependencies { get; }

        /// <summary>
        /// Initialize the module.
        /// </summary>
        void Initialize();

        /// <summary>
        /// Shutdown the module.
        /// </summary>
        void Shutdown();

        /// <summary>
        /// Whether the module is currently active.
        /// </summary>
        bool IsActive { get; }
    }
}
```

### Base Class Pattern

```csharp
namespace {ROOT_NAMESPACE}.Modules
{
    /// <summary>
    /// Base class for all modules.
    /// </summary>
    public abstract class {PROJECT_NAME}ModuleBase : I{PROJECT_NAME}Module
    {
        public abstract string ModuleId { get; }
        public abstract string ModuleName { get; }
        public virtual List<Type> Dependencies => new List<Type>();
        public bool IsActive { get; protected set; }

        public virtual void Initialize()
        {
            IsActive = true;
        }

        public virtual void Shutdown()
        {
            IsActive = false;
        }
    }
}
```

---

## Event System Pattern

**Purpose:** Provides decoupled communication between components using events.

### Pattern Overview

```csharp
namespace {ROOT_NAMESPACE}.Core.Events
{
    /// <summary>
    /// Central event system for {PROJECT_NAME}.
    /// </summary>
    public class {PROJECT_NAME}Events
    {
        #region Event Definitions
        
        public event Action OnSystemInitialized;
        public event Action OnSystemShutdown;
        public event Action<string> OnError;
        
        #endregion

        #region Event Triggers
        
        public void TriggerSystemInitialized()
        {
            OnSystemInitialized?.Invoke();
        }

        public void TriggerSystemShutdown()
        {
            OnSystemShutdown?.Invoke();
        }

        public void TriggerError(string message)
        {
            OnError?.Invoke(message);
        }
        
        #endregion
    }
}
```

### Key Characteristics

- **Centralized event definitions**
- **Null-conditional invocation** for safety
- **Clear naming convention** (On{EventName})

---

## Reporting System Pattern

**Purpose:** Centralized logging and reporting that replaces scattered Debug.Log calls.

### Pattern Overview

```csharp
namespace {ROOT_NAMESPACE}.Tools.Reporting
{
    public enum ReportType
    {
        Info,
        Warning,
        Error,
        Success,
        Debug
    }

    /// <summary>
    /// Centralized reporting system.
    /// </summary>
    public static class Reporter
    {
        public static bool IsEnabled { get; set; } = true;
        public static ReportType MinimumLevel { get; set; } = ReportType.Info;

        public static void Log(ReportType type, string message, string source = null)
        {
            if (!IsEnabled) return;
            if (type < MinimumLevel) return;

            var prefix = GetPrefix(type);
            var sourceText = string.IsNullOrEmpty(source) ? "" : $"[{source}] ";
            var fullMessage = $"{prefix} {sourceText}{message}";

            switch (type)
            {
                case ReportType.Error:
                    Debug.LogError(fullMessage);
                    break;
                case ReportType.Warning:
                    Debug.LogWarning(fullMessage);
                    break;
                default:
                    Debug.Log(fullMessage);
                    break;
            }
        }

        private static string GetPrefix(ReportType type)
        {
            return type switch
            {
                ReportType.Info => "[INFO]",
                ReportType.Warning => "[WARN]",
                ReportType.Error => "[ERROR]",
                ReportType.Success => "[OK]",
                ReportType.Debug => "[DEBUG]",
                _ => "[LOG]"
            };
        }
    }
}
```

---

## Helper Utilities Pattern

**Purpose:** Provides common utility methods used across the codebase.

### Pattern Overview

```csharp
namespace {ROOT_NAMESPACE}.Core
{
    /// <summary>
    /// Common helper utilities for {PROJECT_NAME}.
    /// </summary>
    public class {PROJECT_NAME}Helper
    {
        #region String Utilities
        
        public bool IsNullOrEmpty(string value) => string.IsNullOrEmpty(value);
        
        public bool IsNullOrWhiteSpace(string value) => string.IsNullOrWhiteSpace(value);
        
        public string SafeString(string value) => value ?? string.Empty;
        
        #endregion

        #region Collection Utilities
        
        public bool IsNullOrEmpty<T>(ICollection<T> collection) 
            => collection == null || collection.Count == 0;
        
        #endregion

        #region Type Utilities
        
        public bool ImplementsInterface<T>(Type type) 
            => typeof(T).IsAssignableFrom(type);
        
        #endregion
    }
}
```

---

## Configuration Pattern

**Purpose:** Persistent settings management using ScriptableObject or similar.

### Pattern Overview

```csharp
namespace {ROOT_NAMESPACE}.Core.Settings
{
    /// <summary>
    /// Project configuration settings.
    /// </summary>
    [CreateAssetMenu(fileName = "{PROJECT_NAME}Settings", menuName = "{MENU_ROOT}/Settings")]
    public class {PROJECT_NAME}Settings : ScriptableObject
    {
        private static {PROJECT_NAME}Settings _instance;
        
        public static {PROJECT_NAME}Settings Instance
        {
            get
            {
                if (_instance == null)
                {
                    _instance = Resources.Load<{PROJECT_NAME}Settings>("{PROJECT_NAME}Settings");
                }
                return _instance;
            }
        }

        [Header("General Settings")]
        public bool enableDebugMode = false;
        public LogLevel logLevel = LogLevel.Info;

        [Header("Feature Toggles")]
        public bool enableFeatureA = true;
        public bool enableFeatureB = true;
    }
}
```

---

## Properties Dictionary Pattern

**Purpose:** Dynamic key-value storage for runtime settings and state.

### Pattern Overview

```csharp
namespace {ROOT_NAMESPACE}.Core.Common
{
    /// <summary>
    /// Dynamic properties storage.
    /// </summary>
    public class {PROJECT_NAME}Properties
    {
        private readonly Dictionary<string, object> _properties = new Dictionary<string, object>();

        public T Get<T>(string key, T defaultValue = default)
        {
            if (_properties.TryGetValue(key, out var value) && value is T typedValue)
            {
                return typedValue;
            }
            return defaultValue;
        }

        public void Set<T>(string key, T value)
        {
            _properties[key] = value;
        }

        public bool Has(string key) => _properties.ContainsKey(key);

        public void Remove(string key) => _properties.Remove(key);

        public void Clear() => _properties.Clear();
    }
}
```

---

## Extension Methods Pattern

**Purpose:** Extending existing types without modifying them.

### Pattern Overview

```csharp
namespace {ROOT_NAMESPACE}.Extensions
{
    /// <summary>
    /// String extension methods.
    /// </summary>
    public static class StringExtensions
    {
        public static bool IsNullOrEmpty(this string value) 
            => string.IsNullOrEmpty(value);

        public static bool IsNullOrWhiteSpace(this string value) 
            => string.IsNullOrWhiteSpace(value);

        public static string OrDefault(this string value, string defaultValue) 
            => string.IsNullOrEmpty(value) ? defaultValue : value;
    }
}
```

---

## Template Usage

### AI Generation

The AI can generate this document based on:

1. Reference projects provided by user
2. Existing codebase patterns discovered during artifact scan
3. User-specified patterns to follow

### User Provided

User may provide their own `example_patterns.md` with project-specific patterns.

---

**Template Version**: 4.0
**Framework**: Vexstorm Pattern Framework v2
**©2026 Vexstorm Studios – All Rights Reserved**
