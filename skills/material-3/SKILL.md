---
name: material-3
description: >
  Implement Google's Material Design 3 (Material You) UI system. Primary: Jetpack Compose
  Material3 (MaterialTheme, components, adaptive layout). Also Flutter and limited web
  (@material/web, maintenance mode). Covers tokens, 30+ components, layout, theming,
  M3 Expressive (platform matrix), and accessibility. Use when: "material design", "MD3",
  "material you", "Jetpack Compose", "MaterialTheme", "material component", "md3 button".
user-invokable: true
argument-hint: "[component|theme|layout|scaffold|audit] [description or URL]"
---

# Material Design 3

This skill guides implementation of Google's Material Design 3 (MD3) — a personal, adaptive, expressive design system. MD3 uses dynamic color, tonal surfaces, rounded shapes, and spring-based motion to create UIs that feel alive and personal.

## Philosophy

MD3 is built on three principles:
- **Personal**: Dynamic color adapts UI to the user's wallpaper or content. Theming is individual, not one-size-fits-all.
- **Adaptive**: Layouts transform across 5 breakpoints (window size classes). Components resize, reposition, and change form factor responsively.
- **Expressive**: Shape morphing, spring physics, and emphasized typography create moments of delight without sacrificing usability.

## Current Status: Q4 2026

Checked on 2026-12-30 against the published artifacts and m3.material.io. Versions move; check them again before you pin one.

| Stack | Current stable | State |
|-------|----------------|-------|
| Jetpack Compose | `material3` 1.5.0 (BOM `2026.12.00`) | **Primary.** [Stable since November 2026](https://m3.material.io/blog/compose-material-3-is-stable), including most Expressive components and the motion scheme |
| Compose adaptive | `material3.adaptive` 1.3.0 | Navigation 3 scene strategies in `adaptive-navigation3` |
| Compose Material 2 (`androidx.compose.material`) | 1.13.1 | Deprecated, no longer actively maintained. Migrate to `material3` |
| Android Views (MDC-Android) | 1.14.0 | Maintenance mode. Keep existing screens working; build new UI in Compose |
| Flutter | `material_ui` 1.14.0 (Flutter 3.50) | Material is now a separate package. Expressive is opt-in per component |
| Web (`@material/web`) | 2.5.0 | Maintenance mode. No supported Expressive components |

**New since Google I/O 2026** ([Material 2026 Wrapped](https://m3.material.io/blog/2026-wrapped)):
- **Scroll field**: a new component. Pick a number by scrolling or typing.
- **Expressive styles** for text fields, filter and input chips, and time pickers (with a new inline scroll variant). Compose often calls this style "tonal" or "vibrant".
- **Spacing tokens** on an 8dp scale, plus layout scaffold and desktop guidance. See `references/layout-and-responsive.md`.

**No longer recommended by the spec.** The old components still compile. Do not pick them for new UI:

| Instead of | Use |
|------------|-----|
| Segmented button | Connected button group |
| Navigation drawer | Expanded navigation rail |
| Baseline navigation bar (80dp) | Flexible navigation bar (64dp) |
| Baseline navigation rail (80dp) | Collapsed (96dp) or expanded (220–360dp) rail |
| Bottom app bar | Docked toolbar |
| Medium and large app bars | Medium flexible and large flexible app bars |
| Small FAB, surface-colored FAB | FAB (56dp), medium FAB (80dp), large FAB (96dp) |
| Assist and suggestion chips | Extra-small buttons |
| Indeterminate circular progress, for waits under 5 seconds | Loading indicator |

**Key differences from MD2:**
- Tonal surfaces replace elevation shadows as the primary depth cue
- Dynamic color generates full schemes from a single seed color
- Fully rounded corners by default (not slightly rounded)
- Spring-based motion physics replace fixed easing curves for components
- 3 levels of user-controlled contrast (standard/medium/high)

**Relationship with frontend-design skill:**
When both skills are active, MD3 provides the design system (tokens, components, layout rules) and frontend-design provides creative direction within those constraints. MD3 rules take precedence for component structure and token usage. Note: Roboto/Roboto Flex IS the correct default typeface in MD3 — the frontend-design guidance to avoid Roboto does not apply when implementing MD3.

## Decision Tree

**What are you building?**
```
Full app scaffold        → See "Common Patterns: App Shell" + references/layout-and-responsive.md
Single component         → See "Component Quick Reference" table → references/component-catalog.md
Custom theme             → See references/theming-and-dynamic-color.md
Form / input layout      → See references/component-catalog.md § Input Components
Navigation structure     → See references/navigation-patterns.md
Data display             → See references/component-catalog.md § Data Display
```

**What platform?**
```
Jetpack Compose          → Primary: androidx.compose.material3, MaterialTheme, references/*
Flutter                  → package:material_ui, ColorScheme.fromSeed() (Material 3 is the default)
Web (vanilla JS)         → @material/web (limited; maintenance mode) + CSS custom properties
Web (React/Vue/Svelte)   → CSS custom properties + wrapper components (no official React lib)
Web (CSS-only)           → MD3 token values as CSS custom properties (no <md-*> elements)
```

## Design Token System

All MD3 tokens use the `md.sys` namespace. **Jetpack Compose** maps roles to `MaterialTheme.colorScheme`, `MaterialTheme.typography`, and `MaterialTheme.shapes` (same semantic roles as the spec). **On the web**, these map to CSS custom properties (`--md-sys-*`):

### Color Tokens (`--md-sys-color-*`)
| Token | Purpose |
|-------|---------|
| `primary` | High-emphasis fills, text, icons against surface |
| `on-primary` | Text/icons on primary |
| `primary-container` | Standout fill for key components (FAB, etc.) |
| `on-primary-container` | Text/icons on primary-container |
| `secondary` / `on-secondary` | Less prominent accents |
| `secondary-container` / `on-secondary-container` | Recessive components (tonal buttons) |
| `tertiary` / `on-tertiary` | Contrasting accents |
| `tertiary-container` / `on-tertiary-container` | Complementary containers |
| `error` / `on-error` | Error states (static — doesn't change with dynamic color) |
| `error-container` / `on-error-container` | Error container fills |
| `surface` | Default background |
| `on-surface` | Text/icons on any surface |
| `on-surface-variant` | Lower-emphasis text/icons on surface |
| `surface-container-lowest` | Lowest-emphasis container |
| `surface-container-low` | Low-emphasis container |
| `surface-container` | Default container (nav areas) |
| `surface-container-high` | High-emphasis container |
| `surface-container-highest` | Highest-emphasis container |
| `surface-dim` / `surface-bright` | Maintain relative brightness across light/dark |
| `inverse-surface` / `inverse-on-surface` / `inverse-primary` | Contrasting elements (snackbars) |
| `outline` | Important boundaries (text field borders) |
| `outline-variant` | Decorative elements (dividers) |

Full details: `references/color-system.md`

### Typography Tokens (`--md-sys-typescale-*`)
| Scale | Sizes | Use |
|-------|-------|-----|
| Display | L / M / S | Hero text, large numbers |
| Headline | L / M / S | Section headers |
| Title | L / M / S | Smaller headers, card titles |
| Body | L / M / S | Paragraph text, descriptions |
| Label | L / M / S | Buttons, chips, captions |

Each style has tokens for: `-font`, `-weight`, `-size`, `-line-height`, `-tracking`
Plus 15 **emphasized** variants (higher weight) via `--md-sys-typescale-emphasized-*`. In Compose: `MaterialTheme.typography.titleLargeEmphasized`, and so on.

Full details: `references/typography-and-shape.md`

### Shape Tokens (`--md-sys-shape-corner-*`)
| Token | Value | Example components |
|-------|-------|-------------------|
| `none` | 0dp | — |
| `extra-small` | 4dp | Snackbars, baseline text fields (filled: top corners only), baseline menus |
| `small` | 8dp | Chips |
| `medium` | 12dp | Cards, expressive chips (unselected) |
| `large` | 16dp | FAB, expressive menus and lists |
| `large-increased` | 20dp | Medium FAB |
| `extra-large` | 28dp | Dialogs, date and time pickers, bottom sheets, large FAB |
| `extra-large-increased` | 32dp | (Expressive) |
| `extra-extra-large` | 48dp | (Expressive) |
| `full` | 9999px | Buttons, badges, search bar, selected expressive chips, expressive text fields |

### Spacing Tokens
The spacing scale is based on `space100` = 8dp: `space50` 4dp, `space100` 8dp, `space150` 12dp, `space200` 16dp, `space300` 24dp, `space400` 32dp, `space600` 48dp. Full scale: `references/layout-and-responsive.md`. Compose `material3` 1.5.0 has no public spacing API, so define the values once in your theme.

### Elevation Levels
| Level | DP | Use |
|-------|-----|-----|
| 0 | 0dp | Most components at rest |
| 1 | 1dp | Elevated cards and buttons, modal bottom sheets |
| 2 | 3dp | Menus, navigation bar, scrolled app bar |
| 3 | 6dp | FAB, dialogs, date and time pickers |
| 4 | 8dp | Hover and focus increase only |
| 5 | 12dp | Hover and focus increase only |

Show depth with the **surface container roles** (`surface-container-lowest` to `surface-container-highest`), not with a primary-color overlay. The old "+5% primary" tonal overlay is not part of the current spec. Add a shadow only when an element floats over busy content.

### Motion
Components move with **springs**. There are two schemes, `standard` and `expressive`, and each has `fast`, `default` and `slow` springs in two kinds: **spatial** (position, size, shape; can overshoot) and **effects** (color, alpha; never overshoots). In Compose, read them from `MaterialTheme.motionScheme`. Values: `references/typography-and-shape.md`.

The easing/duration system is still used for **transitions** (enter/exit/shared-axis) and on the web:

| Easing | Duration | Transition type |
|--------|----------|-----------------|
| Emphasized | 500ms | Begin and end on screen |
| Emphasized decelerate | 400ms | Enter the screen |
| Emphasized accelerate | 200ms | Exit the screen |
| Standard | 300ms | Begin and end on screen (utility) |
| Standard decelerate | 250ms | Enter screen (utility) |
| Standard accelerate | 200ms | Exit screen (utility) |

CSS easing values:
- Emphasized: `cubic-bezier(0.2, 0, 0, 1)`
- Emphasized decelerate: `cubic-bezier(0.05, 0.7, 0.1, 1)`
- Emphasized accelerate: `cubic-bezier(0.3, 0, 0.8, 0.15)`
- Standard: `cubic-bezier(0.2, 0, 0, 1)`
- Standard decelerate: `cubic-bezier(0, 0, 0, 1)`
- Standard accelerate: `cubic-bezier(0.3, 0, 1, 1)`

## Component Quick Reference

Compose names are from `material3` 1.5.0. **(exp)** = still needs an opt-in. **(labs)** = in `@material/web/labs`, not a supported component. **†** = no longer recommended by the spec.

| Component | Compose | Web element | Variants and notes |
|-----------|---------|-------------|--------------------|
| Button | `Button`, `FilledTonalButton`, `ElevatedButton`, `OutlinedButton`, `TextButton`; toggle: `ToggleButton` | `md-filled-button`, `md-filled-tonal-button`, `md-elevated-button`, `md-outlined-button`, `md-text-button` | 5 colors; 5 sizes (32/40/56/96/136dp); round or square; toggle |
| Button group | `ButtonGroup`; connected: `ToggleButton` + `ButtonGroupDefaults` | — | Standard, connected |
| Split button | `SplitButtonLayout` | — | Main action plus a menu of related actions |
| Segmented button † | `SingleChoiceSegmentedButtonRow` | `md-outlined-segmented-button` (labs) | Use a connected button group |
| Icon button | `IconButton`, `FilledIconButton`, `FilledTonalIconButton`, `OutlinedIconButton`; toggle: `IconToggleButton` | `md-icon-button`, `md-filled-icon-button`, `md-filled-tonal-icon-button`, `md-outlined-icon-button` | 5 sizes; narrow, default, wide |
| FAB | `FloatingActionButton`, `MediumFloatingActionButton`, `LargeFloatingActionButton` | `md-fab` | 56, 80, 96dp |
| Extended FAB | `SmallExtendedFloatingActionButton`, `MediumExtendedFloatingActionButton`, `LargeExtendedFloatingActionButton` | `md-fab` with `label` | 56, 80, 96dp |
| FAB menu | `FloatingActionButtonMenu` + `ToggleFloatingActionButton` | — | Opens related actions from the FAB |
| Badge | `Badge`, `BadgedBox` | `md-badge` (labs) | Small (dot), large (count) |
| Loading indicator | `LoadingIndicator`, `ContainedLoadingIndicator` (exp) | — | Morphing shape for waits under 5 seconds; pull to refresh |
| Progress indicator | `LinearProgressIndicator`, `CircularProgressIndicator`, `LinearWavyProgressIndicator`, `CircularWavyProgressIndicator` | `md-linear-progress`, `md-circular-progress` | Determinate, indeterminate; flat or wavy |
| Snackbar | `Snackbar`, `SnackbarHost` | — | Optional action |
| Tooltip | `TooltipBox` with `PlainTooltip` or `RichTooltip` (exp) | — | Plain, rich |
| Card | `Card`, `ElevatedCard`, `OutlinedCard` | `md-filled-card`, `md-elevated-card`, `md-outlined-card` (labs) | Filled, elevated, outlined |
| Carousel | `HorizontalMultiBrowseCarousel`, `HorizontalUncontainedCarousel`, `HorizontalCenteredHeroCarousel` | — | Multi-browse, uncontained, hero |
| Dialog | `AlertDialog`, `BasicAlertDialog` | `md-dialog` | Basic, full-screen |
| Bottom sheet | `ModalBottomSheet`, `BottomSheetScaffold` (exp) | — | Standard, modal |
| Side sheet | — | — | Standard, modal. Build with a pane or `Surface` |
| Divider | `HorizontalDivider`, `VerticalDivider` | `md-divider` | Full-width, inset |
| Checkbox | `Checkbox`, `TriStateCheckbox` | `md-checkbox` | |
| Chips | `FilterChip`, `InputChip`; † `AssistChip`, `SuggestionChip` | `md-chip-set`, `md-filter-chip`, `md-input-chip`; † `md-assist-chip`, `md-suggestion-chip` | Expressive: filter and input only |
| Date picker | `DatePicker`, `DateRangePicker`, `DatePickerDialog` | — | Docked, modal, range |
| Time picker | `TimePicker`, `TimeInput`, `TimeScroll`, `TimePickerDialog` | — | Dial (modal), input, scroll (inline) |
| Scroll field | `ScrollField` | — | Small, medium, large; finite or looping |
| Menu | `DropdownMenu`; expressive: `DropdownMenuPopup` + `DropdownMenuGroup` | `md-menu`, `md-menu-item` | Baseline; vertical (standard or vibrant colors) |
| Radio button | `RadioButton` | `md-radio` | |
| Slider | `Slider`, `RangeSlider`, `VerticalSlider` | `md-slider` | Continuous, discrete, range |
| Switch | `Switch` | `md-switch` | With or without icon |
| Text field | `TextField`, `OutlinedTextField`, `SecureTextField` | `md-filled-text-field`, `md-outlined-text-field` | Filled, outlined |
| App bar | `TopAppBar`, `MediumFlexibleTopAppBar`, `LargeFlexibleTopAppBar`; `AppBarWithSearch` (exp) | — | Search, small, medium flexible, large flexible |
| Navigation bar | `ShortNavigationBar`; baseline † `NavigationBar` | `md-navigation-bar` (labs) | 3–5 destinations |
| Navigation rail | `WideNavigationRail`, `ModalWideNavigationRail`; baseline † `NavigationRail` | — | Collapsed, expanded; 3–7 destinations |
| Navigation drawer † | `ModalNavigationDrawer` | `md-navigation-drawer` (labs) | Use an expanded navigation rail |
| Search | `SearchBar` + `ExpandedFullScreenSearchBar` or `ExpandedDockedSearchBar` | — | Contained (recommended), divided |
| Tabs | `PrimaryTabRow`, `SecondaryTabRow` | `md-tabs`, `md-primary-tab`, `md-secondary-tab` | Primary, secondary |
| Toolbar | Docked: `FlexibleBottomAppBar`; floating: `HorizontalFloatingToolbar`, `VerticalFloatingToolbar` | — | Standard or vibrant. Do not show with a navigation bar |
| List | `ListItem`, `SegmentedListItem` | `md-list`, `md-list-item` | Standard, segmented; one to three lines |

For components with no web element, use semantic HTML with the MD3 CSS custom properties.

Full component details with code examples: `references/component-catalog.md`

## Jetpack Compose (primary)

Use **`androidx.compose.material3`**. Take versions from the BOM:

```kotlin
dependencies {
    implementation(platform("androidx.compose:compose-bom:2026.12.00"))
    implementation("androidx.compose.material3:material3")
    implementation("androidx.compose.material3:material3-adaptive-navigation-suite")
    // Window information, and panes with Navigation 3
    implementation("androidx.compose.material3.adaptive:adaptive")
    implementation("androidx.compose.material3.adaptive:adaptive-navigation3")
}
```

```kotlin
// Pass fontFamily: in 1.5.0 a plain Typography() gives the emphasized styles the normal weight
private val AppTypography = Typography(fontFamily = FontFamily.SansSerif)

@Composable
fun AppTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    dynamicColor: Boolean = true,
    content: @Composable () -> Unit,
) {
    val colorScheme = when {
        dynamicColor && Build.VERSION.SDK_INT >= Build.VERSION_CODES.S -> {
            val context = LocalContext.current
            if (darkTheme) dynamicDarkColorScheme(context) else dynamicLightColorScheme(context)
        }
        darkTheme -> darkColorScheme()
        else -> expressiveLightColorScheme()
    }
    // Same as MaterialTheme, but defaults to the expressive motion scheme.
    MaterialExpressiveTheme(
        colorScheme = colorScheme,
        typography = AppTypography,
        content = content,
    )
}
```

- **Theming**: `dynamicLightColorScheme` / `dynamicDarkColorScheme` need **Android 12+ (API 31+)**. For a brand theme, use `lightColorScheme` / `darkColorScheme` with your roles, or code from Material Theme Builder. Use `MaterialTheme` in place of `MaterialExpressiveTheme` if you want the calmer standard motion.
- **Adaptive UI**: `currentWindowAdaptiveInfoV2()`, `NavigationSuiteScaffold`, and Navigation 3 scene strategies. See `references/layout-and-responsive.md` and `references/navigation-patterns.md`.
- **Edge-to-edge & insets**: Lay out content with `WindowInsets` / scaffold padding so bars and the IME behave correctly. See `references/layout-and-responsive.md`.
- **Icons**: `material-icons-extended` has had no update since version 1.7.8 (February 2025). Export [Material Symbols](https://fonts.google.com/icons) as vector drawables and load them with `painterResource`.

**Still experimental in 1.5.0:**
- `ExperimentalMaterial3Api`: bottom sheets, tooltips, `AppBarWithSearch`.
- `ExperimentalMaterial3ExpressiveApi`: `LoadingIndicator`, `ContainedLoadingIndicator`, `MaterialShapes` conversions such as `toShape()`.

Remove opt-ins that older expressive code needed for buttons, toolbars, flexible app bars, the FAB menu or the motion scheme. Those are stable now.

**Deprecated in 1.5.0:**

| Deprecated | Replacement |
|------------|-------------|
| `Slider(value = …)`, `RangeSlider(value = …)` | Overloads that take a `SliderState` / `RangeSliderState` |
| `ListItem(headlineContent = …)` | `ListItem(…) { Text(…) }` |
| `SearchBar(expanded = …)`, `SearchBar(query = …)`, `DockedSearchBar` | `SearchBar(state, inputField)` with an `Expanded…SearchBar` |
| `TabRow`, `ScrollableTabRow` | `PrimaryTabRow` / `SecondaryTabRow` and their scrollable versions |
| `rememberModalBottomSheetState`, `rememberStandardBottomSheetState` | `rememberBottomSheetState(initialValue, enabledValues)` |
| `currentWindowAdaptiveInfo()` (adaptive 1.3.0) | `currentWindowAdaptiveInfoV2()` |

## Web (limited): @material/web

**Important:** Per [Material Design 3 for Web](https://m3.material.io/develop/web), **Material Web Components are in maintenance mode** and **M3 Expressive is not implemented on Web**. Use `@material/web` for token-backed web UIs when appropriate, but do not treat it as equivalent to Compose for current Expressive features.

Version 2.5.0 has unsupported experiments under `@material/web/labs`: cards, badge, navigation bar, navigation drawer, segmented buttons, and a set of expressive prototypes in `labs/gb`. Labs code can change or disappear in any release. Do not build a product on it without the user's agreement.

### Setup

```bash
npm install @material/web
```

### Import Components Individually

Always import only the components you use — importing the entire package bloats the bundle:

```javascript
// Good — individual imports
import '@material/web/button/filled-button.js';
import '@material/web/button/outlined-button.js';
import '@material/web/textfield/outlined-text-field.js';
import '@material/web/icon/icon.js';

// Bad — never do this
import '@material/web'; // imports everything
```

### Basic Usage

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <link href="https://fonts.googleapis.com/css2?family=Roboto+Flex:wght@400;500;700&display=swap" rel="stylesheet">
  <link href="https://fonts.googleapis.com/icon?family=Material+Symbols+Outlined" rel="stylesheet">
</head>
<body>
  <md-filled-button>Get started</md-filled-button>
  <md-outlined-text-field label="Email" type="email"></md-outlined-text-field>

  <script type="module">
    import '@material/web/button/filled-button.js';
    import '@material/web/textfield/outlined-text-field.js';
  </script>
</body>
</html>
```

### Theming with CSS Custom Properties

Apply a custom theme by setting CSS custom properties on `:root` or any ancestor:

```css
:root {
  /* Color scheme (generate with @material/material-color-utilities) */
  --md-sys-color-primary: #6750A4;
  --md-sys-color-on-primary: #FFFFFF;
  --md-sys-color-primary-container: #EADDFF;
  --md-sys-color-on-primary-container: #21005D;
  --md-sys-color-secondary: #625B71;
  --md-sys-color-on-secondary: #FFFFFF;
  --md-sys-color-secondary-container: #E8DEF8;
  --md-sys-color-on-secondary-container: #1D192B;
  --md-sys-color-surface: #FEF7FF;
  --md-sys-color-on-surface: #1D1B20;
  --md-sys-color-surface-container: #F3EDF7;
  --md-sys-color-outline: #79747E;
  --md-sys-color-outline-variant: #CAC4D0;

  /* Typography */
  --md-sys-typescale-body-large-font: 'Roboto Flex', sans-serif;
  --md-sys-typescale-body-large-size: 1rem;
  --md-sys-typescale-body-large-weight: 400;
  --md-sys-typescale-body-large-line-height: 1.5rem;

  /* Shape */
  --md-sys-shape-corner-full: 9999px;
  --md-sys-shape-corner-medium: 12px;
}
```

### Component-Level Overrides

Override individual component tokens for specific customization:

```css
md-filled-button {
  --md-filled-button-container-color: var(--md-sys-color-primary);
  --md-filled-button-label-text-color: var(--md-sys-color-on-primary);
  --md-filled-button-container-shape: var(--md-sys-shape-corner-full);
  --md-filled-button-container-height: 40px;
}

md-outlined-text-field {
  --md-outlined-text-field-container-shape: var(--md-sys-shape-corner-extra-small);
  --md-outlined-text-field-focus-outline-color: var(--md-sys-color-primary);
}
```

### Dark Theme

Apply dark theme by overriding color tokens on a class or media query:

```css
@media (prefers-color-scheme: dark) {
  :root {
    --md-sys-color-primary: #D0BCFF;
    --md-sys-color-on-primary: #381E72;
    --md-sys-color-primary-container: #4F378B;
    --md-sys-color-on-primary-container: #EADDFF;
    --md-sys-color-surface: #141218;
    --md-sys-color-on-surface: #E6E0E9;
    --md-sys-color-surface-container: #211F26;
    --md-sys-color-outline: #938F99;
    --md-sys-color-outline-variant: #49454F;
  }
}
```

Full theming guide: `references/theming-and-dynamic-color.md`

## Common Patterns

### App Shell

`NavigationSuiteScaffold` picks the navigation component for the window: a flexible navigation bar at compact width, a horizontal-item bar at compact height or in tabletop posture, and a collapsed rail everywhere else.

```kotlin
enum class Destination(val label: String, @DrawableRes val icon: Int) {
    Home("Home", R.drawable.home),
    Search("Search", R.drawable.search),
    Settings("Settings", R.drawable.settings),
}

@Composable
fun AppShell(onCreate: () -> Unit) {
    var current by rememberSaveable { mutableStateOf(Destination.Home) }
    NavigationSuiteScaffold(
        navigationItems = {
            Destination.entries.forEach { destination ->
                NavigationSuiteItem(
                    selected = destination == current,
                    onClick = { current = destination },
                    icon = { Icon(painterResource(destination.icon), contentDescription = null) },
                    label = { Text(destination.label) },
                )
            }
        },
        primaryActionContent = {
            FloatingActionButton(onClick = onCreate) {
                Icon(painterResource(R.drawable.edit), contentDescription = "Compose")
            }
        },
    ) {
        Screen(current)
    }
}
```

For a web shell with the same behavior, see `references/navigation-patterns.md`.

### Card Grid (web)

```html
<div class="md3-card-grid">
  <div class="md3-card md3-card--outlined">
    <img src="image.jpg" alt="Description" class="md3-card__media">
    <div class="md3-card__content">
      <h3 style="font: var(--md-sys-typescale-title-medium)">Card Title</h3>
      <p style="font: var(--md-sys-typescale-body-medium); color: var(--md-sys-color-on-surface-variant)">
        Supporting text for this card.
      </p>
    </div>
    <div class="md3-card__actions">
      <md-text-button>Learn more</md-text-button>
      <md-filled-tonal-button>Action</md-filled-tonal-button>
    </div>
  </div>
</div>
```

```css
.md3-card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 16px;
}

.md3-card--outlined {
  border: 1px solid var(--md-sys-color-outline-variant);
  border-radius: var(--md-sys-shape-corner-medium, 12px);
  background: var(--md-sys-color-surface);
  overflow: hidden;
}

.md3-card__content { padding: 16px; }
.md3-card__actions { padding: 8px 16px 16px; display: flex; gap: 8px; justify-content: flex-end; }
.md3-card__media { width: 100%; aspect-ratio: 16/9; object-fit: cover; }
```

### Form Layout (web)

```html
<form class="md3-form">
  <md-outlined-text-field label="Full name" required></md-outlined-text-field>
  <md-outlined-text-field label="Email" type="email" required></md-outlined-text-field>
  <md-outlined-text-field label="Message" type="textarea" rows="4"></md-outlined-text-field>
  <div class="md3-form__actions">
    <md-text-button type="reset">Cancel</md-text-button>
    <md-filled-button type="submit">Submit</md-filled-button>
  </div>
</form>
```

```css
.md3-form {
  display: flex;
  flex-direction: column;
  gap: 16px;
  max-width: 560px;
}

.md3-form__actions {
  display: flex;
  gap: 8px;
  justify-content: flex-end;
  margin-top: 8px;
}
```

More patterns: `references/navigation-patterns.md`, `references/layout-and-responsive.md`

## Anti-Patterns

**Never do these when implementing MD3:**

- **Mix MD2 and MD3 libraries**: Don't use `androidx.compose.material` next to `androidx.compose.material3`, or `@material/mdc-*` next to `@material/web`. The MD2 and MD3 themes do not share colors, type or shapes.
- **Pick a component the spec has retired**: No segmented buttons, navigation drawers, bottom app bars or baseline 80dp bars in new UI. See the table in "Current Status".
- **Invent APIs**: There is no `SplitButton` composable in 1.5.0 (use `SplitButtonLayout`), and no `md-button-group` or `md-extended-fab` element. Check the source when you are not sure.
- **Hardcode colors**: Always use `var(--md-sys-color-*)` tokens, never raw hex/rgb values. Hardcoded colors break dynamic theming, dark mode, and contrast adjustment.
- **Ignore tonal pairing**: Only combine colors in their intended pairs (e.g., `primary` + `on-primary`, `surface-container` + `on-surface`). Arbitrary pairings break contrast in dynamic color and high contrast modes.
- **Use `outline` for dividers**: Use `outline-variant` for dividers. `outline` is for important boundaries like text field borders.
- **Import all of @material/web**: Always import individual component modules. Barrel imports include every component and destroy bundle size.
- **Use `border-radius` directly**: Use shape tokens (`var(--md-sys-shape-corner-medium)`) so shapes stay consistent with theming.
- **Use shadows for elevation by default**: MD3 communicates elevation through tonal surface color, not shadows. Only add shadows when elements need extra separation from busy backgrounds.
- **Apply frontend-design "avoid Roboto" rule**: On **Android**, **Roboto** is the default Material typeface; **web** often uses Roboto or Roboto Flex with MD3 tokens. Replace only when intentionally customizing the type scale.
- **Assume SSR compatibility**: `@material/web` uses Web Components (custom elements) which require JavaScript to render. They won't produce meaningful HTML in SSR without additional hydration strategies.
- **Ignore foldables and large screens**: MD3 is designed for all screen sizes. Don't ship phone-only layouts — use canonical layouts, two panes at 840dp+, and test on foldable/tablet emulators. Place no interactive content across the fold/hinge.
- **Stretch content to fill wide screens**: On Large (1200dp+) and Extra-large (1600dp+) windows, constrain content to a max width (840–1040dp). Endless-width text lines are unreadable.

## Platform Notes

### Flutter
Flutter 3.50 deprecates `package:flutter/material.dart`. Material is now the separate package `material_ui`. To migrate a project, run `dart fix --apply --code=migrate_design_widgets` ([migration guide](https://docs.flutter.dev/release/breaking-changes/material-ui-and-cupertino-ui)).

```dart
import 'package:material_ui/material_ui.dart';

MaterialApp(
  theme: ThemeData(
    colorScheme: ColorScheme.fromSeed(seedColor: const Color(0xFF6750A4)),
  ),
);
```

`useMaterial3` is `true` by default since Flutter 3.16. Set it only on older SDKs. For Expressive opt-in, see `references/theming-and-dynamic-color.md`.

### Jetpack Compose
See **[Jetpack Compose (primary)](#jetpack-compose-primary)** above. Use `LocalContext.current` with `dynamicLightColorScheme` / `dynamicDarkColorScheme` only when `Build.VERSION.SDK_INT >= Build.VERSION_CODES.S` and dynamic color is enabled; otherwise supply static light/dark schemes.

### Component Name Mapping
| Concept | Web | Flutter | Compose |
|---------|-----|---------|---------|
| Filled button | `md-filled-button` | `FilledButton` | `Button` |
| Outlined text field | `md-outlined-text-field` | `TextField` with `OutlineInputBorder` | `OutlinedTextField` |
| FAB | `md-fab` | `FloatingActionButton` | `FloatingActionButton` |
| Navigation bar | `md-navigation-bar` (labs) | `NavigationBar` | `ShortNavigationBar` |
| Switch | `md-switch` | `Switch` | `Switch` |

## M3 Expressive

Expressive is an update to MD3, not a new version ("M4"). **Availability differs by platform**, so do not assume that one stack implements everything.

| Capability | Compose (`material3` 1.5.0) | Flutter (`material_ui` 1.14.0) | Web (`@material/web` 2.5.0) |
|------------|-----------------------------|--------------------------------|-----------------------------|
| Motion springs | Stable: `MaterialTheme.motionScheme` | `Springs` constants; apply them yourself | No. Use easing/duration |
| Emphasized typography | Stable: `titleLargeEmphasized`, etc. Needs `Typography(fontFamily = …)` in the theme | Opt in with `Typography.material2025` | CSS tokens only |
| Button sizes, shape morph | Stable | Buttons, icon buttons, FAB: opt in with `StyleVariant.material3Expressive` | No |
| Button group, split button, FAB menu, toolbars | Stable | No | No |
| Loading indicator, `MaterialShapes` | Experimental | `LoadingIndicator`, `MaterialShapes` | No |
| Expressive lists, menus, search | Stable (`AppBarWithSearch` is experimental) | No | No |
| Expressive chips, text fields, time pickers; scroll field | Stable | No | No |
| Flexible navigation bar, collapsed/expanded rail | Stable | No | No |
| Contrast levels | Supply medium and high contrast schemes | `ColorScheme.fromSeed(contrastLevel: …)` | `contrastLevel` in the JS color utilities |

**Flutter:** m3.material.io still says that Expressive is not available on Flutter. The `material_ui` changelog is ahead of that page, and support grows with each release. Check the changelog for your version.

**Watch and XR:** use `androidx.wear.compose:compose-material3` (1.7.2 stable) for watches and `androidx.xr.compose.material3` (alpha) for XR. Do not ship a phone layout on either.

## MD3 Compliance Audit

When invoked with `audit` as the argument (e.g., `/material-3 audit`), or when asked to audit/review MD3 compliance, analyze the target app or page and produce a compliance report.

### Audit Procedure

1. **Identify the target**: The user provides a URL (use browser tools to inspect), file paths (read source), or a running app.
2. **Inspect the following categories** and score each 0–10:

| Category | What to check |
|----------|--------------|
| **Color tokens** | **Web:** `--md-sys-color-*` / generated CSS. **Compose:** `MaterialTheme.colorScheme` roles (no arbitrary `Color(...)` for surfaces without reason). Proper tonal pairing (`onX` on `X`). Dark theme. **Flutter:** `ColorScheme` roles. |
| **Typography** | MD3 type scale: **Compose** `MaterialTheme.typography`; **web** typescale tokens; correct roles (Display, Headline, Title, Body, Label). |
| **Shape** | **Compose** `MaterialTheme.shapes` / component `Shape`; **web** `var(--md-sys-shape-*)`. Buttons: full; cards: medium; avoid magic numbers. |
| **Elevation** | Depth from surface container roles; shadows only over busy content. **Web:** hover/focus where relevant. |
| **Components** | **Compose:** Material3 composables (`Button`, `Scaffold`, etc.). **Web:** `@material/web` or spec-aligned HTML/CSS. Correct variants. No retired components (see "Current Status") and no deprecated overloads. |
| **Layout** | Canonical layouts; **Compose** `currentWindowAdaptiveInfoV2()` / adaptive scaffolds; list-detail and supporting-pane screens show one pane below 840dp and two or more above; a feed or a single-pane page is valid at any width with more columns or a readable max width; foldable hinge avoidance. |
| **Navigation** | Bar on compact, collapsed rail on medium and up, expanded rail where space allows. **Compose:** `NavigationSuiteScaffold`, Navigation 3 or `NavHost`. Predictive back where applicable. |
| **Motion** | **Compose** `MaterialTheme.motionScheme` instead of hand-tuned `tween`/`spring`; transitions may still use easing/duration. **Web:** CSS motion tokens fallback. |
| **Accessibility** | MD3 roles help, but **verify contrast**: UI components often need **3:1** for large text/borders and **4.5:1** for normal text (WCAG 2.x). TalkBack/semantics (Compose), focus order, touch targets (~48dp). **Web:** ARIA, keyboard. |
| **Theming** | **Compose:** `MaterialTheme` + light/dark/dynamic as designed. **Web:** CSS custom properties on `:root` or subtree. **Flutter:** `ThemeData` + `ColorScheme`. |

3. **Generate the report**:

```
# MD3 Compliance Audit Report

Target: [URL or file path]
Date: [date]
Overall Score: [X/100]

## Scores by Category
| Category       | Score | Status |
|----------------|-------|--------|
| Color tokens   | X/10  | [pass/warn/fail] |
| Typography     | X/10  | [pass/warn/fail] |
| Shape          | X/10  | [pass/warn/fail] |
| Elevation      | X/10  | [pass/warn/fail] |
| Components     | X/10  | [pass/warn/fail] |
| Layout         | X/10  | [pass/warn/fail] |
| Navigation     | X/10  | [pass/warn/fail] |
| Motion         | X/10  | [pass/warn/fail] |
| Accessibility  | X/10  | [pass/warn/fail] |
| Theming        | X/10  | [pass/warn/fail] |

## Critical Issues
[List items scoring 0-3 with specific file:line references and fixes]

## Warnings
[List items scoring 4-6 with recommendations]

## Passing
[List items scoring 7-10 with notes on what's done well]

## Recommended Fixes (Priority Order)
1. [Most impactful fix first]
2. ...
```

### Audit Methods

**For a live URL** (browser or devtools):
- Inspect computed styles and CSS variables (`--md-sys-*`)
- Resize viewport or use responsive mode for breakpoints
- Capture screenshots at key widths if helpful

**For source code** (file paths provided):
- **Compose/Kotlin:** `.kt` files — `MaterialTheme`, composables, `Color(0x…)` abuse, hard-coded `Dp`, missing `Modifier.semantics` where needed
- **Flutter:** `.dart` — `ThemeData`, `ColorScheme`
- **Web:** HTML/JSX/Vue/Svelte; CSS/SCSS for tokens
- Check **web** imports for `@material/web` vs `@material/mdc-*` (MD2)

**Quick checks** (adapt paths to your stack):
```
# Web: hardcoded colors
grep -rn '#[0-9a-fA-F]\{3,8\}' --include='*.css' --include='*.scss'

# Compose: raw Color(...) audits (sample — tune for your codebase)
grep -rn 'Color(0x' --include='*.kt'

# Compose: Material 2 imports (androidx.compose.material, not material3)
grep -rnE 'import androidx\.compose\.material\.' --include='*.kt' | grep -v 'material\.icons'

# Compose: retired components and deprecated state helpers
grep -rnE 'SegmentedButton|NavigationDrawer|(^|[^[:alnum:]])BottomAppBar\(|remember(Modal|Standard)BottomSheetState|currentWindowAdaptiveInfo\(' --include='*.kt'

# Flutter: bundled Material library, deprecated in Flutter 3.50
grep -rn 'package:flutter/material.dart' --include='*.dart'

# MD2 on web
grep -rn '@material/mdc-' --include='*.js' --include='*.ts'
```

**Browser automation** (if your environment exposes MCP browser tools): navigate, snapshot DOM/CSS variables, resize for breakpoints — optional, not required.

### Scoring Guide

- **9-10**: Fully MD3 compliant, uses correct tokens and patterns
- **7-8**: Mostly compliant, minor issues (e.g., a few hardcoded values)
- **4-6**: Partially compliant, some MD3 patterns but significant gaps
- **1-3**: Major violations, mostly non-MD3 or MD2 patterns
- **0**: Not applicable or completely absent

Status thresholds: **pass** (7+), **warn** (4-6), **fail** (0-3)

## Reference Documents

- `references/color-system.md` — Color roles, tonal palettes, dynamic color, Compose + CSS mapping
- `references/typography-and-shape.md` — Type scale, shape corners, elevation, motion, Expressive notes
- `references/component-catalog.md` — Components: Compose + `@material/web` where applicable
- `references/navigation-patterns.md` — Navigation selection, Compose-first adaptive patterns
- `references/layout-and-responsive.md` — Breakpoints, canonical layouts, insets, foldables
- `references/theming-and-dynamic-color.md` — Theming: Compose first, then Flutter and web
