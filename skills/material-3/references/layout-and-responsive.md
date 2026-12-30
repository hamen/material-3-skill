# MD3 Layout and Responsive Design

Reference for Material Design 3's layout system: breakpoints, canonical layouts, and responsive implementation.

## Jetpack Compose and Android

- **Window information:** `currentWindowAdaptiveInfoV2()` from `androidx.compose.material3.adaptive:adaptive` gives the breakpoints (including Large and Extra-large) and the fold posture. It replaces `currentWindowAdaptiveInfo()`, which is deprecated, and `calculateWindowSizeClass(activity)`, which knows only three widths.
- **Navigation:** `NavigationSuiteScaffold`. See `navigation-patterns.md`.
- **Panes:** Navigation 3 scene strategies from `adaptive-navigation3`, or `ListDetailPaneScaffold` / `SupportingPaneScaffold` without Navigation 3. Do not branch on raw `BoxWithConstraints` widths.
- **Edge-to-edge:** call `enableEdgeToEdge()`, then let `Scaffold` give you the insets. Add `imePadding()` where the user types.

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            AppTheme {
                Scaffold { innerPadding -> // status bar, navigation bar and cutout
                    Column(
                        Modifier
                            .padding(innerPadding)
                            .consumeWindowInsets(innerPadding)
                            .imePadding(),
                    ) { Greeting() }
                }
            }
        }
    }
}
```

---

## Layout Scaffold

The spec (2026) describes a screen as four kinds of region: **bars** (app bar, navigation bar, toolbar), **rails**, **panes**, and a **safety region** that keeps content away from system bars, cutouts and hinges.

Panes can be **co-planar** (side by side), **floating**, or **docked**. When the window changes, a pane uses one of three strategies:

| Strategy | What happens | Example |
|----------|--------------|---------|
| Show and hide | The pane appears only when there is room | List-detail on a phone shows one pane |
| Levitate | The pane floats over the others | A supporting pane becomes a sheet |
| Reflow | The pane moves below or beside another one | Comments go under the video |

**Watch and XR** are not small or large phones. Watches use containers that follow the round edge, arc text, and `androidx.wear.compose:compose-material3`. XR uses spatial panels and real depth, with `androidx.xr.compose.material3` (alpha).

---

## Breakpoints

The spec now says "breakpoint" for what Android APIs call a window size class. The five ranges did not change.

| Breakpoint | Width | Typical devices | Panes (recommended) |
|------------|-------|-----------------|---------------------|
| Compact | < 600dp | Phone in portrait | 1 |
| Medium | 600–839dp | Tablet in portrait, unfolded foldable | 1 (2 only for low-density content) |
| Expanded | 840–1199dp | Tablet in landscape, small desktop window | 2 |
| Large | 1200–1599dp | Desktop window | 2 |
| Extra-large | 1600dp+ | Large or ultra-wide monitor | 3 |

Compose's default `calculatePaneScaffoldDirective` allows 1 pane at medium, 2 at expanded, and up to 3 from 1200dp.

Measure the **window**, not the device. In split screen or a desktop window, a tablet can be compact.

### CSS Media Queries (web)

```css
/* Compact (default — mobile-first) */
/* No media query needed, this is the base */

/* Medium */
@media (min-width: 600px) { }

/* Expanded */
@media (min-width: 840px) { }

/* Large */
@media (min-width: 1200px) { }

/* Extra-large */
@media (min-width: 1600px) { }
```

### dp to px Conversion
On the web, 1dp ≈ 1px at standard density. The breakpoint values translate directly to CSS pixels.

## Layout Anatomy

### Key Terms

- **Window**: The visible area of the app
- **Pane**: A layout container within the window. A pane is fixed, flexible, floating, or semi-permanent
- **Column**: A vertical content block within a pane
- **Margin**: Space between screen edge and content
- **Gutter**: Space between columns
- **Spacer**: Space between panes (in multi-pane layouts)

### Margin and Gutter Values

| Window Size | Margins | Gutters |
|-------------|---------|---------|
| Compact | 16dp | 8dp |
| Medium | 24dp | 16dp |
| Expanded | 24dp | 16dp |
| Large | 24dp | 24dp |
| Extra-large | 24dp | 24dp |

## Canonical Layouts

MD3 defines 3 canonical layouts as starting points. Always begin from one of these rather than from a raw grid.

### Feed Layout

**Use when**: Displaying a large collection of browsable items (social feed, news, product grid).

```
Compact:    Single column of cards
Medium:     2-column grid
Expanded:   3-column grid
Large:      4-column grid + optional side panel
```

```html
<div class="md3-feed">
  <div class="md3-feed__item">
    <!-- Card content -->
  </div>
  <div class="md3-feed__item">
    <!-- Card content -->
  </div>
  <!-- More items -->
</div>
```

```css
.md3-feed {
  display: grid;
  gap: 8px;
  padding: 16px;
  grid-template-columns: 1fr; /* Compact: 1 column */
}

@media (min-width: 600px) {
  .md3-feed {
    grid-template-columns: repeat(2, 1fr);
    gap: 16px;
    padding: 24px;
  }
}

@media (min-width: 840px) {
  .md3-feed {
    grid-template-columns: repeat(3, 1fr);
  }
}

@media (min-width: 1200px) {
  .md3-feed {
    grid-template-columns: repeat(4, 1fr);
    gap: 24px;
  }
}
```

### List-Detail Layout

**Use when**: Browsing a list of items where each has detailed content (email, file browser, contacts).

```
Compact, medium:   List view OR detail view (navigate between them)
Expanded and up:   Side by side, list (360dp) + detail (the rest)
```

Compose code with Navigation 3: `navigation-patterns.md`.

```html
<div class="md3-list-detail">
  <aside class="md3-list-detail__list">
    <md-list>
      <md-list-item type="button" class="active">
        <div slot="headline">Item 1</div>
        <div slot="supporting-text">Description</div>
      </md-list-item>
      <md-list-item type="button">
        <div slot="headline">Item 2</div>
        <div slot="supporting-text">Description</div>
      </md-list-item>
    </md-list>
  </aside>
  <main class="md3-list-detail__detail">
    <h2>Item 1 Detail</h2>
    <p>Full content here...</p>
  </main>
</div>
```

```css
.md3-list-detail {
  display: flex;
  flex-direction: column;
  min-height: 100%;
}

.md3-list-detail__list {
  background: var(--md-sys-color-surface-container);
  border-radius: var(--md-sys-shape-corner-large);
  overflow: auto;
}

.md3-list-detail__detail {
  flex: 1;
  padding: 24px;
}

/* Compact and medium: show one at a time */
@media (max-width: 839px) {
  .md3-list-detail__detail { display: none; }
  .md3-list-detail--detail-active .md3-list-detail__list { display: none; }
  .md3-list-detail--detail-active .md3-list-detail__detail { display: block; }
}

/* Expanded+: side by side */
@media (min-width: 840px) {
  .md3-list-detail {
    flex-direction: row;
    gap: 24px;
    padding: 24px;
  }
  .md3-list-detail__list {
    width: 360px;
    flex-shrink: 0;
  }
}
```

### Drag Handle for Resizable Panes

In list-detail and supporting pane layouts, users can resize panes with a drag handle:

```html
<div class="md3-list-detail">
  <aside class="md3-list-detail__list">...</aside>
  <div class="md3-drag-handle" role="separator" aria-orientation="vertical" tabindex="0"></div>
  <main class="md3-list-detail__detail">...</main>
</div>
```

```css
.md3-drag-handle {
  width: 4px;
  cursor: col-resize;
  background: transparent;
  position: relative;
}
.md3-drag-handle::after {
  content: '';
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 4px;
  height: 24px;
  background: var(--md-sys-color-outline);
  border-radius: 2px;
}
```

### Supporting Pane Layout

**Use when**: Primary content needs supplementary information (document + properties panel, video + comments).

```
Compact, medium:   Stacked: primary on top, supporting below (or in a bottom sheet)
Expanded and up:   Side by side, primary (the rest) + supporting (360dp)
```

```html
<div class="md3-supporting-pane">
  <main class="md3-supporting-pane__primary">
    <!-- Primary content -->
  </main>
  <aside class="md3-supporting-pane__secondary">
    <!-- Supporting content -->
  </aside>
</div>
```

```css
.md3-supporting-pane {
  display: flex;
  flex-direction: column;
  gap: 16px;
  padding: 16px;
}

/* Expanded+: side by side */
@media (min-width: 840px) {
  .md3-supporting-pane {
    flex-direction: row;
    gap: 24px;
    padding: 24px;
  }
  .md3-supporting-pane__primary { flex: 1; }
  .md3-supporting-pane__secondary { width: 360px; }
}
```

## CSS Container Queries

For component-level responsive behavior (independent of viewport), use container queries:

```css
/* Define a container */
.md3-card-container {
  container-type: inline-size;
  container-name: card;
}

/* Respond to container width */
@container card (min-width: 400px) {
  .md3-card {
    flex-direction: row; /* Horizontal layout when container is wide */
  }
}

@container card (max-width: 399px) {
  .md3-card {
    flex-direction: column; /* Vertical layout when narrow */
  }
}
```

## Adaptive Component Behavior

Components transform across breakpoints:

| Component | Compact | Medium | Expanded and up |
|-----------|---------|--------|-----------------|
| Navigation | Navigation bar | Collapsed rail | Collapsed rail; expanded rail from 1200dp |
| App bar | Small, or medium/large flexible | Small | Small |
| Dialog | Full-screen or basic | Basic, centered | Basic, centered (max 560dp wide) |
| Extra options | Bottom sheet | Bottom sheet or menu | Menu or supporting pane |
| Search | Full-screen search view | Docked search view | Docked search view |
| Cards | One column | Two columns | Three or more columns |
| Panes | One | One | Two; three at extra-large |
| Input | Touch | Touch, stylus | Touch, stylus, pointer, keyboard |

## Complete App Layout Example

```html
<div class="md3-app-layout">
  <!-- Navigation (responsive — see navigation-patterns.md) -->
  <nav class="md3-nav" aria-label="Main navigation">
    <!-- Nav content varies by breakpoint -->
  </nav>

  <!-- Main area -->
  <div class="md3-main-area">
    <!-- Top app bar -->
    <header class="md3-top-app-bar">
      <h1 class="md3-top-app-bar__title">Dashboard</h1>
    </header>

    <!-- Content area with canonical layout -->
    <main class="md3-content-area">
      <!-- Use feed, list-detail, or supporting pane here -->
    </main>
  </div>
</div>
```

```css
.md3-app-layout {
  display: flex;
  min-height: 100vh;
  background: var(--md-sys-color-surface);
  color: var(--md-sys-color-on-surface);
}

.md3-main-area {
  flex: 1;
  display: flex;
  flex-direction: column;
  min-width: 0; /* Prevent flex overflow */
}

.md3-content-area {
  flex: 1;
  overflow-y: auto;
}

/* Compact: stack vertically */
@media (max-width: 599px) {
  .md3-app-layout { flex-direction: column; }
  .md3-content-area { padding: 16px; }
}

/* Medium */
@media (min-width: 600px) and (max-width: 839px) {
  .md3-content-area { padding: 24px; }
}

/* Expanded+ */
@media (min-width: 840px) {
  .md3-content-area { padding: 24px; }
}

/* Large+: constrain max content width */
@media (min-width: 1200px) {
  .md3-content-area {
    max-width: 1040px;
    margin: 0 auto;
    padding: 24px;
  }
}
```

## Foldables and Large Screens

MD3 provides specific guidance for foldable devices, tablets, and large-screen form factors.

### Foldable Postures

Foldable devices introduce postures that don't exist on traditional phones:

| Posture | Description | Layout behavior |
|---------|-------------|----------------|
| **Flat (unfolded)** | Device fully open, single large screen | Use the breakpoint for the window width |
| **Half-opened (tabletop)** | Folded ~90° horizontally, bottom half on table | Split content at the hinge — video/image on top half, controls/info on bottom half |
| **Half-opened (book)** | Folded ~90° vertically, held like a book | Split content at the hinge — list on one side, detail on the other |
| **Folded** | Device closed, outer/cover screen | Treat as Compact — show essential content only |

### Hinge-Aware Layouts

The fold/hinge is a physical divider. Never place interactive content or critical information across the hinge area.

**Web — CSS Viewport Segments API:**

```css
/* Detect a dual-screen / foldable device with two horizontal segments */
@media (horizontal-viewport-segments: 2) {
  .md3-list-detail {
    flex-direction: row;
  }
  .md3-list-detail__list {
    /* Span the left segment */
    width: env(viewport-segment-width 0 0);
    margin-right: calc(env(viewport-segment-left 1 0, 0px) - env(viewport-segment-right 0 0, 0px));
  }
  .md3-list-detail__detail {
    flex: 1;
  }
}

/* Detect tabletop posture (two vertical segments) */
@media (vertical-viewport-segments: 2) {
  .md3-media-player {
    display: flex;
    flex-direction: column;
  }
  .md3-media-player__video {
    height: env(viewport-segment-height 0 0);
  }
  .md3-media-player__controls {
    flex: 1;
  }
}
```

**Flutter, `MediaQuery` and display features:**

```dart
// import 'dart:ui' show DisplayFeatureState, DisplayFeatureType;
// import 'package:material_ui/material_ui.dart';
Widget build(BuildContext context) {
  // Bounds are window coordinates, so this widget must fill the window
  final hinge = MediaQuery.displayFeaturesOf(context)
      .where((f) =>
          f.type == DisplayFeatureType.hinge ||
          f.state == DisplayFeatureState.postureHalfOpened) // a flat fold is one screen
      .firstOrNull;

  if (hinge != null && hinge.bounds.height > hinge.bounds.width) {
    // Vertical fold (book): one pane on each side of the hinge
    return Row(
      children: [
        SizedBox(width: hinge.bounds.left, child: const ListPane()),
        SizedBox(width: hinge.bounds.width),
        const Expanded(child: DetailPane()),
      ],
    );
  }

  if (hinge != null) {
    // Horizontal fold (tabletop): one pane above and one below the hinge
    return Column(
      children: [
        SizedBox(height: hinge.bounds.top, child: const ListPane()),
        SizedBox(height: hinge.bounds.height),
        const Expanded(child: DetailPane()),
      ],
    );
  }

  // No fold: one pane below 840dp, two panes from 840dp
  final isExpanded = MediaQuery.sizeOf(context).width >= 840;
  return isExpanded
      ? const Row(
          children: [
            SizedBox(width: 360, child: ListPane()),
            Expanded(child: DetailPane()),
          ],
        )
      : const ListPane();
}
```

**Jetpack Compose, posture and width in one call:**

```kotlin
@Composable
fun PlayerScreen() {
    val info = currentWindowAdaptiveInfoV2()
    val isExpanded = info.windowSizeClass
        .isWidthAtLeastBreakpoint(WindowSizeClass.WIDTH_DP_EXPANDED_LOWER_BOUND) // 840dp
    when {
        info.windowPosture.isTabletop -> TabletopPlayer() // video above the hinge, controls below
        // Book posture: keep content off a separating hinge at any width
        info.windowPosture.separatingVerticalHingeBounds.isNotEmpty() -> TwoColumns()
        isExpanded -> TwoColumns()
        else -> OneColumn()
    }
}
```

`windowPosture.hingeList` gives the bounds of each hinge, its orientation, and whether it separates the screen. The pane scaffolds and scene strategies already keep panes off a separating hinge.

### Tabletop Posture Pattern

When the device is in tabletop posture (horizontal fold, bottom half resting on a surface), the content naturally divides into two halves:

```
┌─────────────────────┐
│                     │  ← Top half: visual content
│   Video / Image /   │     (camera viewfinder, video player,
│   Primary content   │      image gallery, map)
│                     │
├─ ─ ─ hinge ─ ─ ─ ─ ┤
│                     │  ← Bottom half: controls & info
│  Controls / Text /  │     (playback controls, chat input,
│  Supporting info    │      product details, toolbar)
│                     │
└─────────────────────┘
```

### Book Posture Pattern

When the device is in book posture (vertical fold, held like a book), it naturally maps to list-detail:

```
┌──────────┬──────────┐
│          │          │
│  List /  │  Detail  │
│  Nav /   │  Content │
│  Browse  │  / Edit  │
│          │          │
└──────────┴──────────┘
         hinge
```

### Large Screen Layout Guidance

For tablets, Chromebooks, desktop, and large foldables (Expanded, Large, Extra-large):

**Content width constraints:**
- Keep text lines at 40–60 characters
- When a page has only one pane, give it a maximum width (typically 840–1040dp) and center it
- Use the extra space for more panes, not for wider columns

```css
/* Constrain content on large screens */
@media (min-width: 1200px) {
  .md3-content-area {
    max-width: 1040px;
    margin-inline: auto;
  }
}
```

**Desktop, Chromebook and connected displays** ([guidance](https://m3.material.io/foundations/desktop/overview)):
- Start from a canonical layout and use a denser version of it. Do not scale up the phone screen.
- Support every input at the same time: touch, pointer and keyboard.
- Open context menus on secondary click, and offer the same actions through long press or an overflow button. Never make hover the only way to find an action.
- Multi-select: Ctrl/Cmd+click to toggle, Shift+click for a range, drag to select, Ctrl/Cmd+A for all.
- Pull to refresh is a touch gesture. Also add a refresh button and Ctrl/Cmd+R.
- With a pointer, a drag starts at once, without a long press. Give every drag action an alternative that needs only single clicks.
- Touch targets stay at least 48dp.

```css
/* Add hover states for pointer devices */
@media (hover: hover) {
  .md3-card:hover {
    background: color-mix(
      in srgb,
      var(--md-sys-color-on-surface) 8%,
      var(--md-sys-color-surface)
    );
  }

  .md3-list-item:hover {
    background: color-mix(
      in srgb,
      var(--md-sys-color-on-surface) 8%,
      transparent
    );
  }
}

/* Ensure pointer-specific affordances */
@media (pointer: fine) {
  /* Scrollbars, resize handles, tighter spacing are acceptable */
  .md3-drag-handle { cursor: col-resize; }
}
```

**Flutter, adaptive navigation:**

Import `package:material_ui/material_ui.dart`. Version 1.14.0 has the baseline rail and bar only. `extended: true` is the closest match for the expanded rail.

```dart
const destinations = [
  (label: 'Home', icon: Icons.home_outlined, selectedIcon: Icons.home),
  (label: 'Search', icon: Icons.search, selectedIcon: Icons.search),
  (label: 'Settings', icon: Icons.settings_outlined, selectedIcon: Icons.settings),
];

class AppShell extends StatefulWidget {
  const AppShell({super.key});

  @override
  State<AppShell> createState() => _AppShellState();
}

class _AppShellState extends State<AppShell> {
  int index = 0;

  void select(int value) => setState(() => index = value);

  @override
  Widget build(BuildContext context) {
    final width = MediaQuery.sizeOf(context).width;
    final useRail = width >= 600;

    return Scaffold(
      body: Row(
        children: [
          if (useRail)
            NavigationRail(
              extended: width >= 1200,
              labelType: width >= 1200
                  ? NavigationRailLabelType.none // extended items have their own label
                  : NavigationRailLabelType.all,
              selectedIndex: index,
              onDestinationSelected: select,
              destinations: [
                for (final d in destinations)
                  NavigationRailDestination(
                    icon: Icon(d.icon),
                    selectedIcon: Icon(d.selectedIcon),
                    label: Text(d.label),
                  ),
              ],
            ),
          Expanded(child: screenFor(index)),
        ],
      ),
      bottomNavigationBar: useRail
          ? null
          : NavigationBar(
              selectedIndex: index,
              onDestinationSelected: select,
              destinations: [
                for (final d in destinations)
                  NavigationDestination(
                    icon: Icon(d.icon),
                    selectedIcon: Icon(d.selectedIcon),
                    label: d.label,
                  ),
              ],
            ),
    );
  }
}
```

### Foldable-Aware Canonical Layouts

The three canonical layouts adapt naturally to foldables:

| Layout | Foldable behavior |
|--------|------------------|
| **Feed** | Unfolded: multi-column grid fills both halves. Tabletop: grid on top, selected item preview on bottom. |
| **List-detail** | Book posture: list on left half, detail on right half. Tabletop: list on top, detail on bottom. |
| **Supporting pane** | Book posture: primary on left, supporting on right. Tabletop: primary on top, supporting controls on bottom. |

### Testing Large Screens and Foldables

**Web:**
- Use Chrome DevTools responsive mode to test at 600, 840, 1200, and 1600px breakpoints
- Test with pointer: coarse (touch) and pointer: fine (mouse) media queries
- Verify content doesn't stretch beyond readable line lengths at 1600px+

**Flutter:**
- Use `DevicePreview` package to simulate foldables and tablets
- Test with `MediaQuery` overrides for `displayFeatures`
- Run on Android emulators: Pixel Fold, 7.6" foldable, 10" tablet, Chromebook

**Compose:**
- Use the Resizable and foldable emulators in Android Studio (Pixel Fold, 7.6" Foldable)
- Test posture changes: flat → half-opened → folded
- Resize the app in a desktop window and check that state survives

### Audit Checklist for Foldable/Large Screen Support

When auditing, check these specific items:

- [ ] Layout depends on the window width (`currentWindowAdaptiveInfoV2()`, `MediaQuery.sizeOf`, media or container queries), not on the device type
- [ ] List-detail and supporting-pane screens: one pane below 840dp, two panes from 840dp, up to three at 1600dp
- [ ] Navigation changes from bar to collapsed rail to expanded rail across breakpoints. No navigation drawer in new UI
- [ ] Content has max-width constraint on large screens (not stretching to fill)
- [ ] No critical content or interactive elements placed across a fold/hinge
- [ ] Foldable postures handled (if targeting foldable devices): tabletop and book modes
- [ ] Hover states exist for pointer devices (`@media (hover: hover)`)
- [ ] Touch targets remain 48dp minimum even on large screens
- [ ] Dialogs are centered (not full-screen) on medium+ screens
- [ ] Bottom sheets become menus or supporting panes on expanded+ screens
- [ ] Every action works with touch, with a pointer and with the keyboard

## Spacing System

The spec has spacing tokens on an 8dp scale (`md.sys.measurement.space100` = 8dp). The number is a percentage of 8dp.

| Token | dp | Token | dp | Token | dp |
|-------|----|-------|----|-------|----|
| `space0` | 0 | `space150` | 12 | `space450` | 36 |
| `space25` | 2 | `space175` | 14 | `space500` | 40 |
| `space50` | 4 | `space200` | 16 | `space600` | 48 |
| `space75` | 6 | `space250` | 20 | `space700` | 56 |
| `space100` | 8 | `space300` | 24 | `space800` | 64 |
| `space125` | 10 | `space400` | 32 | `space900` | 72 |

Compose `material3` 1.5.0 does not expose these tokens. Define the ones you use once:

```kotlin
// Values of the md.sys.measurement tokens
object Spacing {
    val space50 = 4.dp
    val space100 = 8.dp
    val space150 = 12.dp
    val space200 = 16.dp
    val space300 = 24.dp
    val space400 = 32.dp
    val space600 = 48.dp
}
```

| Use | Tokens |
|-----|--------|
| Inside a component | `space50` to `space300` |
| Between components | `space100` to `space300` |
| Between sections | `space300` to `space600` |
| Window margins | `space200` (compact), `space300` (medium and up) |
| Between panes | `space300` |

Prefer padding on the container and gaps between children (`Arrangement.spacedBy`, CSS `gap`) over margins on each child.
