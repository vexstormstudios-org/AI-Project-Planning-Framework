# DeformX UI/UX Design Standards
> **Heritage note:** UI Toolkit Dashboard/Wizard UX patterns come from StormWeave/SurgeEngine. Apply them to DeformX Dashboard (F51), Setup Wizard, Simulation Lab, Fracture/Soft Labs. Product branding is DeformX.


**Vexstorm Studios â€” Editor UI/UX Visual Design Guide**
**Â©2026 Vexstorm Studios â€“ All Rights Reserved**

---

> **⚠️ THIS DOCUMENT IS MANDATORY READING**
> Before implementing ANY editor UI (dashboards, wizards, inspectors, custom editors) for DeformX,
> you MUST read this entire document. These standards are NON-NEGOTIABLE.
> All custom editor windows MUST follow these visual patterns exactly.

---

## Purpose

This document defines the **finalized, user-approved visual design standards** for all DeformX editor UI surfaces. These standards were established through iterative visual feedback and are the authoritative reference for how every editor window, wizard, dashboard, inspector, and custom editor must look and behave.

**Implementation Authority**: `DashboardStyleConstants.cs` â€” all color values, font sizes, padding, margins, border widths, and factory methods are centralized here. **Never hardcode style values.**

---

## 1. Universal Footer

**ALL** DeformX editor windows (dashboards, wizards, inspectors, custom editors) MUST include a standardized branded footer.

### Format

```
[V Logo 20px] Â© {year} Vexstorm Studios. All Rights Reserved | DeformX | v{version}
```

### Requirements

- **Company logo**: `Color_White_V.png` at 20Ã—20px, loaded via `DashboardStyleConstants.LoadBrandImage("Color_White_V")`
- **Copyright year**: Auto-updates via `System.DateTime.Now.Year` â€” never hardcode the year
- **Version number**: Pulled from `DeformXCore.VersionNumber` â€” never hardcode
- **Background**: `DashboardStyleConstants.BackgroundHeader`
- **Text color**: `DashboardStyleConstants.TextSubtle`
- **Font size**: `DashboardStyleConstants.FontSizeTiny`
- **Border**: Top border using `DashboardStyleConstants.BorderWidthStandard` + `DashboardStyleConstants.Border`
- **Optional refresh button**: Only shown if an `onRefresh` callback is provided

### Implementation

Use `DashboardStyleConstants.CreateBrandedFooter(Action onRefresh = null)` factory method.

```csharp
// Without refresh button (Dashboard, inspectors)
var footer = DashboardStyleConstants.CreateBrandedFooter();
parent.Add(footer);

// With refresh button (Testing Wizard, other tools)
var footer = DashboardStyleConstants.CreateBrandedFooter(() => { /* refresh logic */ });
parent.Add(footer);
```

### Prohibited

- âŒ Hardcoding "v1.0.0" or any version string
- âŒ Hardcoding "2026" or any year
- âŒ Custom footer layouts â€” always use `CreateBrandedFooter()`
- âŒ Placing version/publisher info anywhere other than the footer (e.g., under taglines)

---

## 2. Universal Header

**ALL** DeformX editor windows MUST include a branded header.

### Format

```
[SW Logo 48px]  Title Text                                    v{version}
```

### Requirements

- **DeformX logo**: `DeformX_Logo.png` at 48Ã—48px with `ScaleMode.ScaleToFit`
- **Title**: Bold, `DashboardStyleConstants.FontSizeHeaderTitle`, color `DashboardStyleConstants.TextSectionTitle`
- **Version badge**: Right-aligned, `DashboardStyleConstants.FontSizeBody`, color `DashboardStyleConstants.TextMuted`
- **Background**: `DashboardStyleConstants.BackgroundHeader`
- **Padding**: `DashboardStyleConstants.PaddingHeaderHorizontal`
- **Border**: Bottom border using `DashboardStyleConstants.BorderWidthStandard` + `DashboardStyleConstants.Border`

### Implementation

For wizards and secondary windows, use `DashboardStyleConstants.CreateBrandedHeader(title, subtitle)`.
For the main Dashboard, the header is built inline with the same visual standards.

```csharp
var header = DashboardStyleConstants.CreateBrandedHeader(
    "DeformX Testing Wizard",
    "Editor tests, runtime scene generation, and test report card");
root.Add(header);
```

---

## 3. Tab Bar Styling

### Active Tab

- **Background**: `DashboardStyleConstants.BackgroundSelectedTab`
- **Text color**: `DashboardStyleConstants.TextSectionTitle` (bright white)
- **Blue accent border**: 2px bottom border using `DashboardStyleConstants.AccentActiveTab`
- Active tabs MUST have the blue accent border â€” this is the primary visual indicator

### Inactive Tab

- **Background**: `DashboardStyleConstants.BackgroundTabBar`
- **Text color**: `DashboardStyleConstants.TextMuted` (gray)
- **No border accent**

### Implementation

Use `DashboardStyleConstants.CreateTabBar()` and `DashboardStyleConstants.UpdateTabBarSelection()` â€” these handle active/inactive styling automatically including the blue accent border.

---

## 4. Embedded Sections (Quick Start, Quick Links, Quick Actions)

All informational and action sections use the **embedded section** style â€” a container with a lighter background and subtle border that feels "inset" into the window.

### Visual Characteristics

- **Background**: `DashboardStyleConstants.BackgroundEmbeddedSection` â€” slightly lighter than the content area
- **Border**: All four sides, `DashboardStyleConstants.BorderWidthStandard`, `DashboardStyleConstants.BorderEmbeddedSection`
- **Border radius**: `DashboardStyleConstants.BorderRadiusCard`
- **Padding**: `DashboardStyleConstants.PaddingCard`
- **Title**: Displayed above the container as a sub-section title

### Implementation

```csharp
var wrapper = DashboardStyleConstants.CreateEmbeddedSection("Section Title");
var content = DashboardStyleConstants.GetEmbeddedContent(wrapper);
// Add child elements to content
parent.Add(wrapper);
```

### 4a. Quick Start Sections

Numbered step-by-step guides inside an embedded section.

**Layout**: Vertical list of rows, each with:
- **Number badge**: 24Ã—24px circle, `DashboardStyleConstants.AccentBlue` background, white bold text centered, 12px border radius (fully round)
- **Step text**: `DashboardStyleConstants.TextBody` color, `WhiteSpace.Normal` for wrapping, `flexShrink = 1`
- **Row spacing**: `marginTop = 6`
- **Row alignment**: `FlexDirection.Row`, `Align.Center`

```
Quick Start
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚  â‘  Go to the Modules tab to enable bridges...   â”‚
â”‚  â‘¡ Configure your network settings...           â”‚
â”‚  â‘¢ Add DeformX components to your scene      â”‚
â”‚  â‘£ Start building your multiplayer game!        â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

### 4b. Quick Links Sections

Navigation buttons inside an embedded section.

**Layout**: Horizontal flex-wrap row of styled buttons.
- **Button padding**: 16px horizontal, 8px vertical
- **Button spacing**: `marginRight = 8`, `marginBottom = 8`
- **Buttons include emoji icons**: e.g., "ðŸ“¦ Modules", "âš™ï¸ Settings", "ðŸ› ï¸ Tools"
- **FlexDirection.Row** with `Wrap.Wrap` for responsive layout

```
Quick Links
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚  [ðŸ“¦ Modules] [âš™ï¸ Settings] [ðŸ› ï¸ Tools]         â”‚
â”‚  [ðŸ“– Documentation] [ðŸ’¬ Support]                â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

### 4c. Quick Actions Sections

Action buttons with descriptions inside an embedded section.

**Layout**: Vertical list of rows, each with:
- **Button**: Styled with emoji icon, `minWidth = 200`, padding 16px horizontal / 8px vertical
- **Description text**: To the right of the button, `DashboardStyleConstants.TextBody` color, `DashboardStyleConstants.FontSizeSmall`, `marginLeft = 12`, `WhiteSpace.Normal` for wrapping
- **Row spacing**: `marginBottom = 6`
- **Row alignment**: `FlexDirection.Row`, `Align.Center`

```
Quick Actions
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚  [ðŸ—‘ Clear Image Cache]    Remove all cached...  â”‚
â”‚  [ðŸ”„ Reset Settings Cache] Force reload of...    â”‚
â”‚  [ðŸ“¡ Check for Updates]    Check for updates...  â”‚
â”‚  [ðŸ“– Open Documentation]   Open docs in browser  â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

---

## 5. Module / Card Row Styling

Used for list items that represent configurable entities (modules, test suites, runtime test entries).

### Visual Characteristics

- **Background**: `DashboardStyleConstants.BackgroundModuleRow`
- **Border radius**: `DashboardStyleConstants.BorderRadiusSmall`
- **Padding**: 6px vertical, 8px horizontal
- **Margin bottom**: 2px between rows
- **Layout**: `FlexDirection.Row`, `Align.Center`

### Row Structure (left to right)

1. **Status dot**: 12Ã—12px circle (6px border radius), color varies by state:
   - Enabled/Active: `DashboardStyleConstants.StatusEnabled` (green)
   - Installed: `DashboardStyleConstants.StatusInstalled` (yellow)
   - Disabled: `DashboardStyleConstants.StatusDisabled` (orange)
   - Not Found: `DashboardStyleConstants.StatusNotFound` (gray)
   - `marginRight = 8`

2. **Toggle** (if applicable): Standard Unity Toggle, `marginRight = 8`

3. **Info container** (`flexGrow = 1`):
   - **Name**: Bold, `DashboardStyleConstants.TextSectionTitle` (or `TextDisabled` if unavailable)
   - **Description**: `DashboardStyleConstants.FontSizeTiny`, `DashboardStyleConstants.TextMuted`

4. **State label**: Right-aligned, `DashboardStyleConstants.FontSizeTiny`, `minWidth = 80`, color matches status dot

### Reference Implementation

See `ModuleWizard.CreateModuleRow()` â€” this is the gold standard.

---

## 6. Brand Logo Requirements

### Image Assets Location

All brand images are in: `Assets/Plugins/Vexstorm Studios/DeformX/Resources/Images/Brand/`

Load via: `DashboardStyleConstants.LoadBrandImage("filename_without_extension")`

### Available Assets

| Asset | Filename | Usage |
|-------|----------|-------|
| **SW Compact Logo** | `DeformX_Logo.png` | Headers (48Ã—48px) |
| **SW Wordmark** | `DeformX_Wordmark.png` | Welcome/About pages (600Ã—200px) |
| **SW Hero** | `DeformX_ColoredHero_Transparent.png` | Marketing, splash screens |
| **Company V Logo** | `Color_White_V.png` | Footer (20Ã—20px) |
| **Full Company Logo** | `Vexstorm_Logo_Full_White_Color_2022_v2_Coloraround_Full.png` | About pages, credits |

### Sizing Rules

| Context | Logo | Size | Scale Mode |
|---------|------|------|------------|
| Window header | DeformX_Logo | 48Ã—48px | ScaleToFit |
| Window footer | Color_White_V | 20Ã—20px | ScaleToFit |
| Welcome tab wordmark | DeformX_Wordmark | 600Ã—200px | ScaleToFit |

### Wordmark Special Handling

The `DeformX_Wordmark.png` has internal transparent padding. To reduce visual dead space:
- Apply `marginTop = -30` and `marginBottom = -30` to the Image element
- Set `headerContainer.paddingTop = 0` and `headerContainer.marginBottom = 4`
- Set tagline `marginTop = 0` and `marginBottom = 2`

---

## 7. Welcome Tab Layout

The Welcome tab is the landing page of the Dashboard. It follows this layout order:

1. **Wordmark header** (DeformX_Wordmark.png, 600Ã—200px with negative margins)
2. **Tagline** ("Dual-Agnostic Networking Middleware for Unity")
3. **Image carousel** (with prev/next buttons, dot indicators, pause/play button)
4. **Quick Start** section (embedded section with numbered steps)
5. **Quick Links** section (embedded section with navigation buttons)

### Carousel Controls

- **Prev/Next buttons**: 36Ã—36px, unicode arrows (â—€ / â–¶)
- **Dot indicators**: Show current image position
- **Pause/Play button**: Toggles auto-rotation, text switches between "â¸ Pause" and "â–¶ Play"
- When paused, carousel freezes on the current image

---

## 8. Tool Cards

Used in the Dashboard Tools tab to represent available tools.

### Layout

- Grid layout with `FlexDirection.Row` and `Wrap.Wrap`
- Cards have fixed width (e.g., 220px)
- Background: `DashboardStyleConstants.BackgroundCard`
- Border radius: `DashboardStyleConstants.BorderRadiusCard`
- Padding: `DashboardStyleConstants.PaddingCard`

### Card Content

1. **Icon** (emoji or image)
2. **Title** (bold, centered)
3. **Description** (small text, centered, `WhiteSpace.Normal`)
4. **"Open" button** (centered, with horizontal padding)

### Scrollability

The Tools tab content MUST be wrapped in a `ScrollView` to accommodate future tools.

---

## 9. Color Reference (from DashboardStyleConstants)

All colors are defined in `DashboardStyleConstants.cs`. Key categories:

### Backgrounds
- `BackgroundRoot` â€” Main window background
- `BackgroundHeader` â€” Header and footer
- `BackgroundTabBar` â€” Tab bar
- `BackgroundContent` â€” Content area
- `BackgroundCard` â€” Card and container elements
- `BackgroundModuleRow` â€” Module/item row cards
- `BackgroundEmbeddedSection` â€” Embedded section containers
- `BackgroundDeep` â€” Deep/dark areas (image placeholders)

### Text
- `TextSectionTitle` â€” Bright white for titles
- `TextSubSectionTitle` â€” Sub-section headers
- `TextBody` â€” Standard body text
- `TextSubtle` â€” Version labels, descriptions
- `TextMuted` â€” Faded/secondary text
- `TextDisabled` â€” Unavailable/disabled items

### Status
- `StatusEnabled` â€” Green (active/enabled)
- `StatusInstalled` â€” Yellow (installed, not enabled)
- `StatusDisabled` â€” Orange (disabled)
- `StatusNotFound` â€” Gray (not found/unavailable)
- `StatusPass` â€” Test passed
- `StatusFail` â€” Test failed
- `StatusSkip` â€” Test skipped

### Accents
- `AccentBlue` â€” Active tab border, number badges
- `AccentActiveTab` â€” Tab highlight border
- `AccentTagline` â€” Tagline text color

---

## 10. Native Tooltip Requirements

**ALL** DeformX editor UI surfaces â€” dashboards, wizards, custom inspectors, and any other editor windows â€” **MUST** provide descriptive hover tooltips on every configurable field. This is a **non-negotiable UX requirement** that ensures discoverability and self-documentation of all settings.

### Scope

Every UI element that represents a user-configurable value **MUST** have a tooltip. This includes but is not limited to:

- **Labels** next to toggles, sliders, input fields, dropdowns, and enum fields
- **Toggle elements** (especially standalone toggles with built-in label text)
- **Slider elements** (set tooltip on the Slider itself when it contains its own label)
- **Input fields** (TextField, IntegerField, FloatField) when displayed without a separate label
- **Dropdown/EnumField** elements when they are the primary interactive target

### Implementation

Use the **native `VisualElement.tooltip` property** built into Unity UI Toolkit. This is the only approved tooltip mechanism.

```csharp
// Standard pattern â€” label with tooltip
var labelElement = new Label("Session Duration");
if (!string.IsNullOrEmpty(tooltip)) labelElement.tooltip = tooltip;
row.Add(labelElement);

// Slider with built-in label
var slider = new Slider("Move Speed", 0f, 20f);
if (!string.IsNullOrEmpty(tooltip)) slider.tooltip = tooltip;
row.Add(slider);

// Standalone toggle
var toggle = new Toggle("Enable Auto-Save");
toggle.tooltip = "Automatically saves player data at the configured interval.";
row.Add(toggle);
```

### Tooltip Content Guidelines

- **Be descriptive**: Explain what the setting does, not just restate the label name
- **Include value ranges**: When applicable, mention valid ranges (e.g., "Session timeout in seconds. Valid range: 30â€“3600.")
- **Mention defaults**: When helpful, state the default value (e.g., "Default: 300 seconds")
- **Keep it concise**: 1â€“2 sentences maximum. Long paragraphs defeat the purpose
- **No placeholder text**: Every tooltip string must be a real, meaningful description â€” never use empty strings or generic filler

### Prohibited

- âŒ **DO NOT** use the custom `InfoTooltip` component â€” it is deprecated and broken
- âŒ **DO NOT** use `DashboardStyleConstants.CreateInfoTooltip()` â€” it is marked `[Obsolete]`
- âŒ **DO NOT** use `DashboardStyleConstants.CreateLabelWithTooltip()` â€” it is marked `[Obsolete]`
- âŒ **DO NOT** use `DashboardStyleConstants.CreateInfoTooltipFromKey()` â€” it is marked `[Obsolete]`
- âŒ **DO NOT** create any new custom tooltip VisualElement components
- âŒ **DO NOT** use IMGUI, OnGUI, or any non-UI-Toolkit tooltip approach
- âŒ **DO NOT** ship any configurable field without a tooltip â€” this is a compliance requirement

### Compliance Checklist

When building or modifying any editor UI, verify:

1. Every `Label` next to an input field has `.tooltip` set
2. Every standalone `Toggle` has `.tooltip` set
3. Every `Slider` with a built-in label has `.tooltip` set
4. Every field helper method (`AddToggle`, `AddIntField`, `AddFloatField`, `AddTextField`, `AddEnumField`, `CreateFieldRow`, etc.) accepts a `tooltip` parameter and applies it via `.tooltip`
5. No `CreateInfoTooltip` or `InfoTooltip` references exist in new code

---

## 11. Dashboard Architecture & Design Principles

The **DeformX Dashboard** is the central hub for all developer-facing functionality. Its design establishes the visual language and interaction patterns that all other DeformX editor surfaces (wizards, inspectors, custom editors) must follow. This section codifies the architectural decisions and UX design choices that define the Dashboard experience.

### Overall Layout Hierarchy

The Dashboard uses a **fixed chrome + flexible content** pattern. The header, tab bar, and footer are structurally fixed elements that never compress, scroll, or shift â€” regardless of how much content is displayed below them.

```
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚  [SW Logo 48px]   DeformX                           v1.0.0  â”‚  â† Header (fixed)
â”œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¤
â”‚  Welcome â”‚ Software Info â”‚ Modules â”‚ Settings â”‚ Tools â”‚ Support â”‚  â† Tab Bar (fixed)
â”œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¤
â”‚                                                                  â”‚
â”‚                      Content Area                                â”‚  â† Flexible, scrollable
â”‚                      (per-tab)                                   â”‚
â”‚                                                                  â”‚
â”œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¤
â”‚  [V] Â© 2026 Vexstorm Studios | DeformX | v1.0.0              â”‚  â† Footer (fixed)
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

#### Flex Layout Rules

- **Header, tab bar, footer**: `flexShrink = 0` â€” these elements MUST NEVER compress, even when content overflows
- **Content area**: `flexGrow = 1`, `overflow = Overflow.Hidden` â€” takes remaining space, constrains children
- **Root**: `flexGrow = 1` on `rootVisualElement` and the main container

This pattern **MUST** be replicated in any editor window that has a header + content + footer structure.

### Dark Theme Color Philosophy

The Dashboard uses a layered dark theme with subtle depth differentiation:

- **Root background** (`BackgroundRoot`) â€” Darkest layer, the window itself
- **Header/Footer** (`BackgroundHeader`) â€” Slightly lighter, creates chrome separation
- **Tab bar** (`BackgroundTabBar`) â€” Distinct from header, sits between chrome and content
- **Content area** (`BackgroundContent`) â€” Primary workspace, lighter than root
- **Cards/containers** (`BackgroundCard`) â€” Elevated surface for grouped settings
- **Embedded sections** (`BackgroundEmbeddedSection`) â€” Inset feel, lighter than content
- **Deep areas** (`BackgroundDeep`) â€” Darkest content areas (image placeholders, empty zones)

This **layered depth model** creates visual hierarchy without borders or shadows. Elements feel "stacked" through subtle background color shifts alone.

### Tab Bar Design

The Dashboard uses a **top-aligned tab bar** with the following UX characteristics:

- Tabs have **rounded top corners, flat bottom** â€” creates the visual metaphor of folder tabs
- **Active tab**: Bold text, brighter background (`TabActiveBackground`), colored top border (`TabActiveBorder`) as the primary visual indicator
- **Inactive tabs**: Normal weight, muted text (`TabInactiveText`), no border accent
- Tabs are **not cramped** â€” horizontal padding (`PaddingTabHorizontal`) ensures comfortable click targets
- Tab selection is **persistent** â€” saved to `EditorPrefs` and restored on window reopen

### Settings Tab: Sidebar + Nested Tabs Pattern

The Settings tab demonstrates a **master-detail layout** with a left sidebar and right content panel:

```
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚  âš™ï¸ General â”‚  Info â”‚ Auth â”‚ Identity â”‚ Database â”‚ Chat â”‚ ...     â”‚
â”‚  ðŸ“¦ Modules â”‚ â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â” â”‚
â”‚  ðŸŒ Network â”‚ â”‚                                                  â”‚ â”‚
â”‚  ðŸ–¥ï¸ Editor  â”‚ â”‚  Section Title                                   â”‚ â”‚
â”‚  ðŸ§© Primary â”‚ â”‚  â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”        â”‚ â”‚
â”‚  ðŸ”— Bridge  â”‚ â”‚  â”‚  Label              [Input]          â”‚        â”‚ â”‚
â”‚             â”‚ â”‚  â”‚  Label              [Input]          â”‚        â”‚ â”‚
â”‚             â”‚ â”‚  â”‚  âœ“ Toggle Label                      â”‚        â”‚ â”‚
â”‚             â”‚ â”‚  â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜        â”‚ â”‚
â”‚             â”‚ â”‚                                                  â”‚ â”‚
â”‚             â”‚ â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜ â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”´â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

#### Sidebar Requirements

- **Fixed width** (`SidebarWidth`) â€” does not flex
- **Icon + label** buttons with emoji prefixes for visual scanning
- **Active state**: Blue accent background (`AccentBlue`), white text
- **Inactive state**: Muted background, muted text
- **Right border** separates sidebar from content
- Sidebar buttons have **rounded corners** and vertical margin for spacing

#### Nested Tab Bars (Primary & Bridge Modules)

- When the Primary Modules or Bridge Modules sidebar section is selected, the content area shows a **horizontal tab bar** for each module
- This creates a **two-level navigation**: sidebar selects the category, nested tabs select the specific module
- The nested tab bar uses `DashboardStyleConstants.CreateTabBar()` for consistent styling
- Content below the nested tabs is wrapped in a **ScrollView** (`CreateScrollableContent()`) so long module settings scroll without compressing the UI chrome
- The `_nestedContentArea` wrapper uses `overflow = Overflow.Hidden` to properly constrain the ScrollView height

### Card-Based Content Organization

All settings, reviews, and grouped fields are displayed inside **card containers**:

- Created via `DashboardStyleConstants.CreateCardContainer()`
- Rounded corners (`BorderRadiusCard`)
- Uniform padding (`PaddingCard`)
- Elevated background (`BackgroundCard`)
- Bottom margin (`MarginCardBottom`) between cards

Cards group **logically related settings** under a section title. Never place bare fields directly on the content area â€” always wrap them in a card.

### Settings Row Pattern

Every configurable field within a card follows a consistent **row layout**:

- `FlexDirection.Row`, `Align.Center`
- **Label** (fixed width ~180â€“200px, `TextSettingLabel` color) on the left
- **Input control** (toggle, int field, float field, text field, enum dropdown) on the right
- **Row margin bottom** (`MarginSettingRowBottom`) for consistent vertical rhythm
- **Tooltip** set on the row or label element for hover information

This creates a clean, scannable **label â†’ value** pattern that users can rapidly read top-to-bottom.

### Welcome Tab: First Impressions Design

The Welcome tab serves as the **landing page** and sets the product's visual tone:

1. **Wordmark hero** â€” Large `DeformX_Wordmark.png` (600Ã—200px) centered, with negative margins to reduce internal padding
2. **Tagline** â€” Centered below the wordmark in accent color, concise product positioning
3. **Image carousel** â€” Auto-rotating showcase inside a card container with prev/next buttons, dot indicators, and pause/play control
4. **Quick Start** â€” Embedded section with numbered step badges (blue circles with white numbers), guiding new users through setup
5. **Quick Links** â€” Embedded section with emoji-prefixed buttons in a responsive flex-wrap row, linking to key Dashboard tabs and external resources

This top-to-bottom flow creates a **progressive disclosure** experience: brand â†’ context â†’ onboarding â†’ navigation.

### Embedded Sections as Visual Anchors

Embedded sections (`CreateEmbeddedSection()`) serve as **visually distinct containers** for instructional or navigational content:

- Lighter background than the content area (inset feel)
- Subtle border on all four sides
- Titled with a sub-section header above
- Used for: Quick Start guides, Quick Links, Quick Actions, test groupings

They visually communicate: *"This is a self-contained block of related information or actions."*

### Reset to Defaults Pattern

Every settings section that allows user configuration **MUST** provide a **"Reset to Defaults"** button:

- Right-aligned at the bottom of the section
- Styled as an action button
- Shows a **confirmation dialog** before executing (prevent accidental data loss)
- Resets all fields in the section to documented defaults
- Refreshes the UI after reset

### State Persistence

The Dashboard remembers user state across sessions:

- **Selected tab**: Saved to `EditorPrefs` and restored on reopen
- **Selected sidebar section**: Restored when switching back to Settings
- **Selected nested module tab**: Restored when switching back to Primary/Bridge Modules

This ensures users return to where they left off, reducing friction.

### Design Principles Summary

These are the core UX principles observed and enforced across the Dashboard:

| Principle | Implementation |
|-----------|---------------|
| **Fixed chrome** | Header, tab bar, and footer never compress or scroll |
| **Layered depth** | Background color shifts create hierarchy without borders |
| **Card grouping** | Related settings are always wrapped in card containers |
| **Consistent rows** | Label-left, input-right, fixed label width for scannability |
| **Progressive disclosure** | Welcome tab flows from brand â†’ context â†’ onboarding â†’ navigation |
| **Two-level navigation** | Sidebar categories + nested module tabs for deep settings |
| **Hover discoverability** | Every configurable field has a descriptive native tooltip |
| **Safe editing** | Reset-to-defaults with confirmation dialog on every section |
| **State persistence** | Selected tabs and sections survive window close/reopen |
| **Responsive content** | ScrollView wraps long content; buttons use flex-wrap for small widths |
| **Visual consistency** | All styling via `DashboardStyleConstants.cs` â€” zero hardcoded values |

### Reference Implementation

| File | Pattern |
|------|---------|
| `DeformXDashboard.cs` | Main window, fixed chrome layout, tab management, state persistence |
| `WelcomeTabContent.cs` | Hero branding, carousel, Quick Start/Links, progressive disclosure |
| `SettingsTabContent.cs` | Sidebar + nested tabs, card-based settings, scroll containment |
| `ModuleSettingsTabBuilder.cs` | Per-module settings fields inside cards with section titles |
| `DashboardStyleConstants.cs` | All colors, sizes, margins, factory methods â€” the single source of truth |

---

## 12. Wizard Information Page Requirements

**ALL** DeformX setup wizards **MUST** begin with a dedicated **Wizard Information** step (Step 1) before any configuration steps. This page serves as an orientation and navigation guide for the user. No wizard should drop the user directly into configuration fields without context.

### Purpose

The Wizard Information page provides:
- A **welcome message** explaining what the wizard does and which module/system it configures
- A **summary paragraph** describing the capabilities of the module being configured
- A **numbered step outline** listing every step the wizard contains, with a brief description of what each step covers
- A **call-to-action** ("Click Next to begin configuration.")

### Required Structure

```
Step 1 / N â€” Wizard Information
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚  Welcome to the [Module Name] Setup Wizard                  â”‚
â”‚                                                             â”‚
â”‚  This wizard guides you through configuring the DeformX  â”‚
â”‚  [Module Name] for your project.                            â”‚
â”‚                                                             â”‚
â”‚  [Module description paragraph â€” what it provides]          â”‚
â”‚                                                             â”‚
â”‚  You will configure the following in order:                 â”‚
â”‚                                                             â”‚
â”‚  â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”    â”‚
â”‚  â”‚  â— Step 1    Wizard Information â€” overview (current)â”‚    â”‚
â”‚  â”‚  â— Step 2    [Category] â€” [brief description]       â”‚    â”‚
â”‚  â”‚  â— Step 3    [Category] â€” [brief description]       â”‚    â”‚
â”‚  â”‚  â— Step N    Confirmation â€” review before applying  â”‚    â”‚
â”‚  â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜    â”‚
â”‚                                                             â”‚
â”‚  Click Next to begin configuration.                         â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

### Implementation Pattern

```csharp
private void BuildInfoStep()
{
    _contentArea.Add(DashboardStyleConstants.CreateSectionTitle(
        "Welcome to the [Module] Setup Wizard"));
    _contentArea.Add(DashboardStyleConstants.CreateDescription(
        "This wizard guides you through configuring the DeformX " +
        "[Module] for your project.\n\n" +
        "[Module capabilities description paragraph.]\n\n" +
        "You will configure the following in order:"));

    var card = DashboardStyleConstants.CreateCardContainer();
    AddInfoRow(card, "Step 1", "Wizard Information â€” overview and navigation guide (current)",
        DashboardStyleConstants.TextBody);
    AddInfoRow(card, "Step 2", "[Category] â€” [comma-separated topics]",
        DashboardStyleConstants.TextBody);
    // ... one row per step ...
    AddInfoRow(card, "Step N", "Confirmation â€” review all settings before applying",
        DashboardStyleConstants.TextBody);
    _contentArea.Add(card);

    _contentArea.Add(DashboardStyleConstants.CreateDescription(
        "Click Next to begin configuration."));
}
```

### Step Outline Rules

- Each step row uses a **status dot** (via `AddInfoRow`) with the step number as the label and a brief description as the status text
- Step descriptions use the format: **"[Category Name] â€” [comma-separated topics covered]"**
- The first step is always **"Wizard Information â€” overview and navigation guide (current)"**
- The last step is always **"Confirmation â€” review all settings and [relevant assessment] before applying"**
- Step outlines are displayed inside a `CreateCardContainer()` for visual grouping

### Wizard Footer Requirements

All wizards must include a navigation footer with:
- **Back button** (left-aligned, disabled on Step 1)
- **Step indicator label** (centered, format: `"Step X / N â€” Step Name"`)
- **Next/Apply button** (right-aligned, shows "Apply" on the final step)
- Footer background: `DashboardStyleConstants.BackgroundHeader`
- Footer border: Top border using `DashboardStyleConstants.BorderWidthStandard` + `DashboardStyleConstants.Border`

### Wizard Step Names Array

Define step names as a static array for consistent reference:

```csharp
private static readonly string[] StepNames =
    { "Wizard Information", "Account Settings", "Security Settings", "Email Settings", "Confirmation" };
```

### Confirmation Step Requirements

The final step of every wizard **MUST** include:
- A **"Review & Apply"** section title
- A description prompting the user to confirm before applying
- **Review rows** summarizing all configured values (label + value pairs)
- Where applicable, a **security/quality assessment card** with color-coded status indicators
- Values displayed using `AddReviewRow()` helper (bold muted label + body-colored value)

### Reference Implementation

See `AuthenticationSetupWizard.cs` â€” this is the gold standard for the Wizard Information page pattern, step navigation, and confirmation step.

---

## 13. Custom Module Inspector Standards

**ALL** DeformX module components **MUST** have a custom UI Toolkit inspector that provides a professional, branded editing experience in the Unity Inspector panel. Custom inspectors must extend `DeformXModuleInspectorBase` and follow the patterns defined below.

### Module Status Header

Every module inspector **MUST** begin with a status header showing:

```
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚  â— [Module Name] Module                        v1.0.0  â”‚
â”‚    Module Enabled / Module Disabled                     â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

#### Header Elements (left to right)

1. **Status indicator dot** â€” Green (`StatusEnabled`) when the module define is active, orange (`StatusDisabled`) when disabled
2. **Info container** (flexGrow = 1):
   - **Module name** â€” Bold, `FontSizeSubTitle`, `TextCardTitle` color, format: `"{ModuleName} Module"`
   - **State label** â€” `FontSizeSmall`, colored to match status (green/orange), text: `"Module Enabled"` or `"Module Disabled"`
3. **Version badge** â€” Right-aligned, `FontSizeSmall`, `TextMuted` color, pulled from `DeformXCore.VersionNumber`

#### Header Styling

- Background: `DashboardStyleConstants.BackgroundCard`
- Border radius: `DashboardStyleConstants.BorderRadiusCard`
- Padding: `DashboardStyleConstants.PaddingCard`
- Margin bottom: `DashboardStyleConstants.MarginCardBottom`

This header is built automatically by `DeformXModuleInspectorBase.BuildStatusHeader()`.

### Tab-Based Layout

When a module has multiple setting categories, the inspector **MUST** use a **tab bar** to organize them. Tabs should mirror the wizard step categories for consistency.

#### Tab Bar Requirements

- Tabs displayed as a horizontal row of buttons with `flexGrow = 1` (equal width)
- **Active tab**: `DashboardStyleConstants.TabActiveBackground` + `TabActiveText`
- **Inactive tab**: `DashboardStyleConstants.TabInactiveBackground` + `TabInactiveText`
- Tab bar has `marginBottom = 8`
- Clicking a tab clears and rebuilds the content area below

#### Example

```csharp
private static readonly string[] TabNames = { "Account", "Security", "Email" };
```

For the Authentication Module, the tabs match the wizard's three configuration steps (Account Settings â†’ Security Settings â†’ Email Settings), creating a consistent mental model for the user.

### Section Grouping

Within each tab, settings are organized into **named sections**:

```
Section Title
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚  Label                              [Input]      â”‚
â”‚  Label                              [Input]      â”‚
â”‚  âœ“ Toggle Label                                  â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

#### Section Pattern

- **Section title**: Created via `DashboardStyleConstants.CreateSectionTitle(title)`
- **Section card**: Created via `DashboardStyleConstants.CreateCardContainer()`
- Fields added to the card, not directly to root
- Use the `AddSection()` helper method from `DeformXModuleInspectorBase`

```csharp
var section = AddSection(root, "Session Settings");
AddFloatField(section, "Default Session Duration (hrs)",
    "Default session duration for authenticated users.",
    serializedObject.FindProperty("_defaultSessionDurationHours"), 1f, 720f);
```

### Field Helpers (from DeformXModuleInspectorBase)

The base class provides these pre-styled field helpers that **MUST** be used:

| Method | Purpose |
|--------|---------|
| `AddToggle(container, label, tooltip, property)` | Toggle with label + native tooltip |
| `AddIntField(container, label, tooltip, property, min, max)` | Clamped integer field |
| `AddFloatField(container, label, tooltip, property, min, max)` | Clamped float field |
| `AddSlider(container, label, tooltip, property, min, max)` | Slider with input field |
| `AddEnumField(container, label, tooltip, property)` | Enum dropdown |
| `AddTextField(container, label, tooltip, property)` | Text input field |
| `AddPropertyField(container, label, tooltip, property)` | Unity default property drawer |
| `AddResetButton(root, sectionName, onReset)` | Reset-to-defaults with confirmation dialog |

All field helpers:
- Accept a `tooltip` parameter and set it on the row via `row.tooltip = tooltip`
- Use `DashboardStyleConstants.TextSettingLabel` for label color
- Use `DashboardStyleConstants.MarginSettingRowBottom` for row spacing
- Bind to `SerializedProperty` via `BindProperty()` for undo/redo support
- Clamp values within specified min/max ranges

### Reset to Defaults

Every module inspector **MUST** include a **"Reset [Module] to Defaults"** button:
- Right-aligned at the bottom of the inspector
- Shows a confirmation dialog before resetting
- Resets all serialized properties to their documented default values
- Uses `AddResetButton()` from the base class

### Conditional Compilation

All module inspectors **MUST** be wrapped in conditional compilation guards:

```csharp
#if UNITY_EDITOR && DeformX_MODULE_[MODULENAME]
// ... inspector code ...
#endif
```

This ensures the inspector only compiles when both the Unity Editor and the relevant module are active.

### Inspectorâ€“Wizard Consistency

When a module has both a setup wizard and a custom inspector:
- **Tab names** in the inspector should align with the wizard step names
- **Field labels** should be identical between wizard and inspector
- **Tooltip text** should be identical between wizard and inspector
- **Section grouping** should follow the same logical structure
- This creates a seamless experience where the wizard is for initial setup and the inspector is for ongoing adjustment

### Reference Implementations

| Component | File | Pattern |
|-----------|------|---------|
| **Base class** | `DeformXModuleInspectorBase.cs` | Status header, field helpers, section grouping, reset button |
| **Module inspector** | `AuthenticationModuleInspector.cs` | Tab-based layout, 3-tab structure, wizard-aligned categories |
| **Setup wizard** | `AuthenticationSetupWizard.cs` | Wizard info page, step navigation, confirmation step |

---

## 14. Factory Methods Reference

| Method | Purpose | Used In |
|--------|---------|---------|
| `CreateBrandedHeader(title, subtitle)` | Branded header with SW logo | Wizards, secondary windows |
| `CreateBrandedFooter(onRefresh)` | Universal branded footer | ALL editor windows |
| `CreateEmbeddedSection(title)` | Embedded section container | Quick Start, Quick Links, Quick Actions, Runtime Tests |
| `GetEmbeddedContent(wrapper)` | Get content area from embedded section | Used after CreateEmbeddedSection |
| `CreateTabBar(names, selected, callback)` | Tab bar with blue accent on active | All tabbed windows |
| `UpdateTabBarSelection(buttons, index)` | Update active tab styling | Tab switching |
| `CreateSubSectionTitle(text)` | Styled sub-section title | Section headers |
| `LoadBrandImage(name)` | Load brand image from Resources | Logo display |
| `ApplyBorderRadius(el, radius)` | Apply uniform border radius | Cards, containers |
| `ApplyPadding(el, padding)` | Apply uniform padding | Cards, containers |
| `StyleActionButton(btn, color)` | Style action button with color | Generate, Run, Select All buttons |

---

## Document History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2026-02-08 | Initial creation â€” Finalized all UI/UX standards from iterative user feedback sessions |
| 1.1 | 2026-02-12 | Added Section 10 â€” Native Tooltip Requirements. All configurable fields must use `VisualElement.tooltip`. Deprecated `InfoTooltip` component and related factory methods. |
| 1.2 | 2026-02-12 | Added Section 11 â€” Wizard Information Page Requirements. Added Section 12 â€” Custom Module Inspector Standards. Codified wizard step outline, confirmation step, tab-based inspector, status header, and field helper patterns. |
| 1.3 | 2026-02-12 | Added Section 11 â€” Dashboard Architecture & Design Principles. Comprehensive analysis of layout hierarchy, dark theme color philosophy, tab bar design, sidebar + nested tabs, card-based organization, settings row pattern, welcome tab progressive disclosure, embedded sections, reset-to-defaults, state persistence, and 11 core design principles. Renumbered subsequent sections. |

---

*Document Version: 1.3*
*Last Updated: February 12, 2026*
*Project: DeformX by Vexstorm Studios*
