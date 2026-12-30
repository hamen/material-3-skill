# MD3 Typography, Shape, Elevation, and Motion

Reference for Material Design 3's visual token systems beyond color.

## Typography

### Type Scale

MD3 uses 15 baseline styles + 15 emphasized styles organized in 5 categories (Display, Headline, Title, Body, Label) with 3 sizes each (Large, Medium, Small).

#### Baseline Type Scale (Default Values)

| Style | Font | Weight | Size (sp) | Size (rem) | Line Height | Tracking |
|-------|------|--------|-----------|------------|-------------|----------|
| Display Large | Roboto | 400 | 57 | 3.5625 | 64sp / 4rem | -0.25px |
| Display Medium | Roboto | 400 | 45 | 2.8125 | 52sp / 3.25rem | 0 |
| Display Small | Roboto | 400 | 36 | 2.25 | 44sp / 2.75rem | 0 |
| Headline Large | Roboto | 400 | 32 | 2 | 40sp / 2.5rem | 0 |
| Headline Medium | Roboto | 400 | 28 | 1.75 | 36sp / 2.25rem | 0 |
| Headline Small | Roboto | 400 | 24 | 1.5 | 32sp / 2rem | 0 |
| Title Large | Roboto | 400 | 22 | 1.375 | 28sp / 1.75rem | 0 |
| Title Medium | Roboto | 500 | 16 | 1 | 24sp / 1.5rem | 0.15px |
| Title Small | Roboto | 500 | 14 | 0.875 | 20sp / 1.25rem | 0.1px |
| Body Large | Roboto | 400 | 16 | 1 | 24sp / 1.5rem | 0.5px |
| Body Medium | Roboto | 400 | 14 | 0.875 | 20sp / 1.25rem | 0.25px |
| Body Small | Roboto | 400 | 12 | 0.75 | 16sp / 1rem | 0.4px |
| Label Large | Roboto | 500 | 14 | 0.875 | 20sp / 1.25rem | 0.1px |
| Label Medium | Roboto | 500 | 12 | 0.75 | 16sp / 1rem | 0.5px |
| Label Small | Roboto | 500 | 11 | 0.6875 | 16sp / 1rem | 0.5px |

#### Emphasized Type Styles (Expressive Update)

The 15 emphasized styles mirror the baseline scale with a **higher weight**. Size and line height stay the same:

| Styles | Baseline weight | Emphasized weight |
|--------|-----------------|-------------------|
| Display, Headline, Title Large, Body | 400 | 500 |
| Title Medium, Title Small, Label | 500 | 700 |

Use them for selected states, unread or important content, main actions, and headlines that need more weight.

| Stack | How |
|-------|-----|
| Tokens | `md.sys.typescale.display-large` → `md.sys.typescale.emphasized.display-large` |
| Compose (stable) | `MaterialTheme.typography.titleMediumEmphasized` |
| Flutter (`material_ui` 1.14.0) | `Typography.material2025`, then the emphasized `TextTheme` styles |
| Web | Set the weight token yourself |

**In `material3` 1.5.0, build the theme with `Typography(fontFamily = …)`.** A plain `Typography()`, also the default of both themes, copies the baseline styles into the emphasized ones, so `titleMediumEmphasized` looks the same as `titleMedium`. `FontFamily.SansSerif` keeps the default typeface.

```kotlin
Text(
    text = "Unread",
    style = MaterialTheme.typography.titleMediumEmphasized,
)
```

### CSS Custom Properties

Each type style maps to individual axis tokens:

```css
/* Example: Body Large */
--md-sys-typescale-body-large-font: 'Roboto', sans-serif;
--md-sys-typescale-body-large-weight: 400;
--md-sys-typescale-body-large-size: 1rem;        /* 16sp */
--md-sys-typescale-body-large-line-height: 1.5rem; /* 24sp */
--md-sys-typescale-body-large-tracking: 0.03125rem; /* 0.5px */

/* Example: Title Medium */
--md-sys-typescale-title-medium-font: 'Roboto', sans-serif;
--md-sys-typescale-title-medium-weight: 500;
--md-sys-typescale-title-medium-size: 1rem;
--md-sys-typescale-title-medium-line-height: 1.5rem;
--md-sys-typescale-title-medium-tracking: 0.009375rem;

/* Example: Label Large (used for buttons) */
--md-sys-typescale-label-large-font: 'Roboto', sans-serif;
--md-sys-typescale-label-large-weight: 500;
--md-sys-typescale-label-large-size: 0.875rem;
--md-sys-typescale-label-large-line-height: 1.25rem;
--md-sys-typescale-label-large-tracking: 0.00625rem;
```

### Using Type Styles in CSS

Apply using individual properties:

```css
.headline {
  font-family: var(--md-sys-typescale-headline-large-font);
  font-weight: var(--md-sys-typescale-headline-large-weight);
  font-size: var(--md-sys-typescale-headline-large-size);
  line-height: var(--md-sys-typescale-headline-large-line-height);
  letter-spacing: var(--md-sys-typescale-headline-large-tracking);
}
```

Or use the shorthand font property for convenience (note: requires defining the shorthand token):

```css
.headline {
  font: var(--md-sys-typescale-headline-large-weight)
        var(--md-sys-typescale-headline-large-size) /
        var(--md-sys-typescale-headline-large-line-height)
        var(--md-sys-typescale-headline-large-font);
  letter-spacing: var(--md-sys-typescale-headline-large-tracking);
}
```

### Typeface Customization

MD3 uses two typeface roles:
- **Brand**: Used for Display and Headline styles (expression-focused)
- **Plain**: Used for Title, Body, and Label styles (readability-focused)

Both default to Roboto. In Compose, one parameter sets the font for all 30 styles:

```kotlin
val brandTypography = Typography(
    fontFamily = FontFamily( // applies to every style, emphasized ones included
        Font(R.font.brand_regular, FontWeight.Normal),
        Font(R.font.brand_medium, FontWeight.Medium),
        Font(R.font.brand_bold, FontWeight.Bold),
    ),
)
```

On the web:

```css
:root {
  /* Brand typeface for display/headline */
  --md-ref-typeface-brand: 'Your Display Font', sans-serif;
  /* Plain typeface for body/label/title */
  --md-ref-typeface-plain: 'Your Body Font', sans-serif;
}
```

### Roboto Flex

Roboto Flex is a variable font supporting multiple axes:
- **Weight** (wght): 100–1000
- **Width** (wdth): 25–151
- **Optical size** (opsz): 8–144

```css
@font-face {
  font-family: 'Roboto Flex';
  src: url('RobotoFlex-VariableFont.woff2') format('woff2');
  font-weight: 100 1000;
  font-stretch: 25% 151%;
}
```

### Font Size Units

| Platform | Unit | Conversion |
|----------|------|------------|
| Android | sp | 1:1 |
| Web | rem | sp / 16 = rem (assuming 16px root) |

Examples: 10sp = 0.625rem, 12sp = 0.75rem, 14sp = 0.875rem, 16sp = 1rem, 24sp = 1.5rem

### Component Type Usage

| Component | Type Style |
|-----------|-----------|
| Button label | Label Large |
| Card title | Title Medium |
| Card body | Body Medium |
| Top app bar title | Title Large |
| Navigation label | Label Medium |
| Dialog headline | Headline Small |
| Dialog body | Body Medium |
| Chip label | Label Large |
| Text field input | Body Large |
| Text field label | Body Small (floating) / Body Large (resting) |
| List headline | Body Large |
| List supporting text | Body Medium |
| Snackbar text | Body Medium |
| Tooltip text | Body Small |
| Tab label | Title Small |
| Badge count | Label Small |

## Shape

### Corner Radius Scale

| Token | Value (dp) | Value (px/CSS) | Default components |
|-------|-----------|----------------|-------------------|
| `none` | 0 | 0px | — |
| `extra-small` | 4 | 4px | Snackbar, plain tooltip, baseline text fields and menus |
| `small` | 8 | 8px | Chips |
| `medium` | 12 | 12px | Cards, rich tooltip, expressive chips (unselected) |
| `large` | 16 | 16px | FAB, small extended FAB, side sheets, expressive menus and lists |
| `large-increased` | 20 | 20px | Medium FAB |
| `extra-large` | 28 | 28px | Dialogs, date and time pickers, bottom sheets, large FAB |
| `extra-large-increased` | 32 | 32px | (Expressive update) |
| `extra-extra-large` | 48 | 48px | (Expressive update) |
| `full` | — | 9999px | Buttons, badges, sliders, search bar, expressive text fields, selected expressive chips |

### CSS Custom Properties

```css
:root {
  --md-sys-shape-corner-none: 0px;
  --md-sys-shape-corner-extra-small: 4px;
  --md-sys-shape-corner-small: 8px;
  --md-sys-shape-corner-medium: 12px;
  --md-sys-shape-corner-large: 16px;
  --md-sys-shape-corner-large-increased: 20px;
  --md-sys-shape-corner-extra-large: 28px;
  --md-sys-shape-corner-extra-large-increased: 32px;
  --md-sys-shape-corner-extra-extra-large: 48px;
  --md-sys-shape-corner-full: 9999px;
}
```

### Component Shape Mapping

| Component | Default Shape Token |
|-----------|-------------------|
| Buttons (all types), round | `full` |
| Buttons, square | `medium` (XS, S), `large` (M), `extra-large` (L, XL) |
| Buttons, pressed | `small` (XS, S), `medium` (M), `large` (L, XL) |
| FAB, small extended FAB | `large` |
| Medium FAB / large FAB | `large-increased` / `extra-large` |
| Icon button | `full` |
| Chips, baseline | `small` |
| Filter and input chips, expressive | `medium`; `full` when selected |
| Cards | `medium` |
| Dialogs | `extra-large` |
| Filled text field, baseline | `extra-small` (top corners) |
| Outlined text field, baseline | `extra-small` |
| Text fields, expressive | `full` |
| Menu, baseline | `extra-small` |
| Menu, expressive | `large` |
| List, expressive | `large` container; items `extra-small`, `large` when selected or pressed |
| Modal expanded rail | `large` |
| Bottom sheets | `extra-large` (top corners) |
| Side sheets, modal | `large` (corners next to the content) |
| Snackbar | `extra-small` |
| Badges | `full` |
| Sliders (handle) | `full` |
| Switch (track) | `full` |
| Tabs (indicator) | `full` (top corners) |
| Search bar | `full` |

### Shape Morphing (Expressive)

In the M3 Expressive update, components can morph between shapes on interaction:
- Button shapes morph when pressed
- Selected states can change shape
- Loading indicators use shape morphing to show progress

**Compose:** pass `shapes = …` (plural) to a component to get the morph, for example `Button(onClick, shapes = ButtonDefaults.shapes())`. The 35 decorative shapes are in `MaterialShapes`. Converting them with `toShape()` still needs `ExperimentalMaterial3ExpressiveApi`.
**Flutter:** `MaterialShapes` and `MaterialShapeBorder` in `material_ui`.
**Web:** no support in `@material/web`. Use a CSS transition on `border-radius`.

## Elevation

### Elevation Levels

| Level | DP Height | Use |
|-------|-----------|-----|
| 0 | 0dp | Most resting components |
| 1 | 1dp | Elevated variants (cards, sheets) |
| 2 | 3dp | Menus, nav bar, scrolled app bar |
| 3 | 6dp | FAB, dialogs, search, date/time pickers |
| 4 | 8dp | Hover/focus increase only |
| 5 | 12dp | Hover/focus increase only |

### Surface Color First, Shadow Second

MD3 shows depth with the **surface container roles**. The tone is fixed for each role, and it is not computed from the elevation in dp. In a light theme a higher container is **darker** than the surface. In a dark theme it is **lighter**.

| Role | Light tone | Dark tone | Typical use |
|------|------------|-----------|-------------|
| `surface` | 98 | 6 | Screen background, rail, app bar at rest |
| `surface-container-lowest` | 100 | 4 | Content that must look recessed or plain |
| `surface-container-low` | 96 | 10 | Elevated cards, bottom sheets, expressive menus |
| `surface-container` | 94 | 12 | Navigation bar, toolbar, scrolled app bar, baseline menus |
| `surface-container-high` | 92 | 17 | Dialogs, date and time pickers, search bar |
| `surface-container-highest` | 90 | 22 | Filled cards, filled text fields |

Older versions tinted the surface with a percentage of the primary color for each elevation level. Do not use that overlay. In Compose, set `color` on `Surface` to a container role instead of raising `tonalElevation`.

### When to Use Shadows

Shadows are only appropriate when:
- A component floats over content that may be visually busy (e.g., FAB over images)
- Additional depth cue is needed beyond color (e.g., overlapping elements)
- The platform convention expects shadows (some Android components)

### CSS Shadow Values

When shadows are needed:

```css
/* Level 1 */
box-shadow: 0 1px 2px rgba(0,0,0,0.3), 0 1px 3px 1px rgba(0,0,0,0.15);

/* Level 2 */
box-shadow: 0 1px 2px rgba(0,0,0,0.3), 0 2px 6px 2px rgba(0,0,0,0.15);

/* Level 3 */
box-shadow: 0 4px 8px 3px rgba(0,0,0,0.15), 0 1px 3px rgba(0,0,0,0.3);

/* Level 4 */
box-shadow: 0 6px 10px 4px rgba(0,0,0,0.15), 0 2px 3px rgba(0,0,0,0.3);

/* Level 5 */
box-shadow: 0 8px 12px 6px rgba(0,0,0,0.15), 0 4px 4px rgba(0,0,0,0.3);
```

### Component Elevation Mapping

| Level | Components at Rest |
|-------|--------------------|
| 0 | App bar (flat), filled/tonal/outlined buttons, button groups, filled/outlined cards, carousel, chips, full-screen dialogs, icon buttons, lists, navigation rail, sliders, split buttons, tabs |
| 1 | Banners, modal bottom sheet, elevated button, elevated card, elevated chips, modal side sheet |
| 2 | App bar (scrolled; color change only, no shadow), menus, navigation bar, modal expanded rail, rich tooltips |
| 3 | Date pickers, modal dialogs, extended FAB, FAB, FAB menu close button, search, time pickers |

**Hover/focus**: Most interactive components increase by 1 level on hover/focus (e.g., FAB goes from level 3 to level 4).

## Motion

### Spring-Based Motion

Components move with springs. A spring has no fixed duration, and it continues from the current speed when the target changes.

There are two schemes. **Expressive** overshoots and is the default for most products. **Standard** is calmer, for utility apps. Each scheme has two kinds of spring:
- **Spatial**: position, size, rotation, corner radius. It can overshoot.
- **Effects**: color and alpha. It never overshoots.

| Spring | Expressive (damping / stiffness) | Standard (damping / stiffness) | Use |
|--------|----------------------------------|--------------------------------|-----|
| Fast spatial | 0.6 / 800 | 0.9 / 1400 | Small components: switch, button |
| Default spatial | 0.8 / 380 | 0.9 / 700 | Part of the screen: sheet, expanded rail |
| Slow spatial | 0.8 / 200 | 0.9 / 300 | Full screen |
| Fast effects | 1 / 3800 | 1 / 3800 | Small components |
| Default effects | 1 / 1600 | 1 / 1600 | Part of the screen |
| Slow effects | 1 / 800 | 1 / 800 | Full screen |

In Compose, read the specs from the theme. Do not write your own `spring()` or `tween()` for component motion:

```kotlin
val width by animateFloatAsState(
    targetValue = if (expanded) 1f else 0.4f,
    animationSpec = MaterialTheme.motionScheme.defaultSpatialSpec(), // position, size, shape
)
val alpha by animateFloatAsState(
    targetValue = if (expanded) 1f else 0f,
    animationSpec = MaterialTheme.motionScheme.defaultEffectsSpec(), // color, alpha
)
```

- **Compose:** `MaterialExpressiveTheme` uses `MotionScheme.expressive()`. `MaterialTheme` uses `MotionScheme.standard()` unless you pass `motionScheme`.
- **Flutter:** the `Springs` class in `material_ui` has the same values. You run the simulation yourself.
- **Web:** no spring support in Material Web. Use the easing and duration tokens below.
- Respect the system setting for reduced motion on every platform.

### Easing and Duration (Transitions)

The easing/duration system is used for **transitions** (entering, exiting, shared-axis) and as a web fallback:

#### Easing Sets

**Emphasized** (recommended for most transitions — captures the MD3 style):
| Type | CSS Cubic-bezier | Use |
|------|-----------------|-----|
| Emphasized | `cubic-bezier(0.2, 0, 0, 1)` | Begin and end on screen |
| Emphasized Decelerate | `cubic-bezier(0.05, 0.7, 0.1, 1)` | Enter the screen |
| Emphasized Accelerate | `cubic-bezier(0.3, 0, 0.8, 0.15)` | Exit the screen |

**Standard** (for utility transitions, web fallback):
| Type | CSS Cubic-bezier | Use |
|------|-----------------|-----|
| Standard | `cubic-bezier(0.2, 0, 0, 1)` | Begin and end on screen |
| Standard Decelerate | `cubic-bezier(0, 0, 0, 1)` | Enter the screen |
| Standard Accelerate | `cubic-bezier(0.3, 0, 1, 1)` | Exit the screen |

#### Duration Scale

| Token | Value | Use |
|-------|-------|-----|
| Short 1 | 50ms | Micro-interactions |
| Short 2 | 100ms | Small transitions |
| Short 3 | 150ms | Small transitions |
| Short 4 | 200ms | Exit transitions |
| Medium 1 | 250ms | Medium transitions |
| Medium 2 | 300ms | Standard transitions |
| Medium 3 | 350ms | Medium transitions |
| Medium 4 | 400ms | Enter transitions |
| Long 1 | 450ms | Large transitions |
| Long 2 | 500ms | Large, emphasized transitions |
| Long 3 | 550ms | Complex transitions |
| Long 4 | 600ms | Complex transitions |
| Extra Long 1 | 700ms | Page transitions |
| Extra Long 2 | 800ms | Page transitions |
| Extra Long 3 | 900ms | Complex page transitions |
| Extra Long 4 | 1000ms | Complex page transitions |

#### Suggested Pairings

| Transition | Easing | Duration |
|-----------|--------|----------|
| Element stays on screen | Emphasized | 500ms |
| Element enters screen | Emphasized Decelerate | 400ms |
| Element exits permanently | Emphasized Accelerate | 200ms |
| Element exits temporarily | Emphasized | 300ms |
| Small utility transition | Standard | 300ms |

### CSS Implementation

```css
:root {
  /* Easing */
  --md-sys-motion-easing-emphasized: cubic-bezier(0.2, 0, 0, 1);
  --md-sys-motion-easing-emphasized-decelerate: cubic-bezier(0.05, 0.7, 0.1, 1);
  --md-sys-motion-easing-emphasized-accelerate: cubic-bezier(0.3, 0, 0.8, 0.15);
  --md-sys-motion-easing-standard: cubic-bezier(0.2, 0, 0, 1);
  --md-sys-motion-easing-standard-decelerate: cubic-bezier(0, 0, 0, 1);
  --md-sys-motion-easing-standard-accelerate: cubic-bezier(0.3, 0, 1, 1);

  /* Duration */
  --md-sys-motion-duration-short1: 50ms;
  --md-sys-motion-duration-short2: 100ms;
  --md-sys-motion-duration-short3: 150ms;
  --md-sys-motion-duration-short4: 200ms;
  --md-sys-motion-duration-medium1: 250ms;
  --md-sys-motion-duration-medium2: 300ms;
  --md-sys-motion-duration-medium3: 350ms;
  --md-sys-motion-duration-medium4: 400ms;
  --md-sys-motion-duration-long1: 450ms;
  --md-sys-motion-duration-long2: 500ms;
  --md-sys-motion-duration-long3: 550ms;
  --md-sys-motion-duration-long4: 600ms;
  --md-sys-motion-duration-extra-long1: 700ms;
  --md-sys-motion-duration-extra-long2: 800ms;
  --md-sys-motion-duration-extra-long3: 900ms;
  --md-sys-motion-duration-extra-long4: 1000ms;
}

/* Example: dialog enter */
.md3-dialog-enter {
  animation: dialog-enter var(--md-sys-motion-duration-medium4)
             var(--md-sys-motion-easing-emphasized-decelerate);
}

@keyframes dialog-enter {
  from { opacity: 0; transform: scale(0.8); }
  to { opacity: 1; transform: scale(1); }
}

/* Example: fade out */
.md3-fade-out {
  animation: fade-out var(--md-sys-motion-duration-short4)
             var(--md-sys-motion-easing-emphasized-accelerate);
}

@keyframes fade-out {
  from { opacity: 1; }
  to { opacity: 0; }
}
```
