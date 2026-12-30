# MD3 Navigation Patterns

Guide for choosing and implementing Material Design 3 navigation components.

## Jetpack Compose (primary)

Checked against `material3` 1.5.0, `material3.adaptive` 1.3.0 and Navigation 3 1.2.2.

| Need | Use |
|------|-----|
| Navigation that adapts to the window | `NavigationSuiteScaffold` (code in the App Shell section of `SKILL.md`) |
| Navigation bar | `ShortNavigationBar` + `ShortNavigationBarItem` |
| Navigation rail | `WideNavigationRail`, `ModalWideNavigationRail` + `WideNavigationRailItem` |
| Destinations and back stack | Navigation 3: `NavDisplay`. Existing apps can stay on Navigation Compose (`NavHost`) |
| List-detail, supporting pane | `rememberListDetailSceneStrategy`, `rememberSupportingPaneSceneStrategy` |

`NavigationBar`, `NavigationRail` and the drawer composables still work, but the spec no longer recommends them.

### Navigation 3 with a list-detail scene

Add `androidx.navigation3:navigation3-ui` and `androidx.compose.material3.adaptive:adaptive-navigation3`. The scene strategy shows both panes when there is room and one pane when there is not. The back stack does not change.

```kotlin
@Serializable data object Inbox : NavKey
@Serializable data class Message(val id: String) : NavKey

@OptIn(ExperimentalMaterial3AdaptiveApi::class)
@Composable
fun MailNavigation() {
    val backStack = rememberNavBackStack(Inbox) // survives rotation and process death
    val listDetail = rememberListDetailSceneStrategy<NavKey>()
    NavDisplay(
        backStack = backStack,
        onBack = { backStack.removeLastOrNull() },
        sceneStrategies = listOf(listDetail),
        entryProvider = entryProvider {
            entry<Inbox>(
                metadata = ListDetailSceneStrategy.listPane(
                    detailPlaceholder = { Text("Select a message") },
                ),
            ) {
                InboxScreen(onOpen = { id -> backStack.add(Message(id)) })
            }
            entry<Message>(metadata = ListDetailSceneStrategy.detailPane()) { message ->
                MessageScreen(message.id)
            }
        },
    )
}
```

- The strategy opens two panes from expanded width (840dp). To allow two panes at medium width for low-density content, pass a different `directive`.
- `NavDisplay` supports predictive back.
- `@Serializable` needs the Kotlin serialization Gradle plugin. Do not hold the back stack in a plain `remember`: a rotation would reset it.

---

## Navigation Component Selection

### Decision Tree

```
How many primary destinations?
├── 2 → Primary tabs
├── 3–5
│   ├── Compact (<600dp) → Navigation bar
│   ├── Medium (600–839dp) → Collapsed rail (default). A navigation bar with horizontal items is also allowed
│   ├── Expanded (840–1199dp) → Collapsed rail
│   └── Large and extra-large (1200dp+) → Expanded rail
├── 6–7
│   ├── Compact → Modal expanded rail, opened from a menu button
│   └── Medium and up → Collapsed rail that can expand
└── 8 or more → Too many. Nest some destinations inside others (tabs, lists), then choose again
```

### Quick Reference

| Component | Destinations | Window | Position |
|-----------|-------------|--------|----------|
| Navigation bar | 3–5 | Compact, medium | Bottom |
| Collapsed navigation rail | 3–7 | Medium, expanded | Side (start) |
| Expanded navigation rail | 3–7 | Large and up; modal on any width | Side (start) |
| Tabs | 2+ related views | Any | Below the app bar |
| Toolbar | None. It holds actions | Any. Not together with a navigation bar | Bottom or floating |

The navigation drawer and the bottom app bar are no longer recommended. An expanded rail replaces the drawer. A docked toolbar replaces the bottom app bar.

## Navigation Bar

**Use when**: 3–5 primary destinations on compact and medium windows.
**Position**: Bottom of the window.

- Height: 64dp (flexible). The 80dp baseline bar is no longer recommended.
- Container: `surface-container`.
- Items: icon above label at compact width, icon beside label at medium width.
- Active item: filled icon in `on-secondary-container`, on a full-round `secondary-container` indicator. The indicator is 56×32dp for vertical items and 40dp high for horizontal items. The label is `secondary`.
- Always show labels. Use outlined icons for inactive items.

```kotlin
ShortNavigationBar {
    Destination.entries.forEach { destination ->
        ShortNavigationBarItem(
            selected = destination == current,
            onClick = { onSelect(destination) },
            icon = { Icon(painterResource(destination.icon), contentDescription = null) },
            label = { Text(destination.label) },
        )
    }
}
```

**Web**: `md-navigation-bar` and `md-navigation-tab` exist only in `@material/web/labs` and follow the older style. The web shell at the end of this page uses plain HTML and tokens instead.

## Navigation Rail

**Use when**: 3–7 primary destinations on medium windows and wider.
**Position**: Start edge (left in LTR).

| | Collapsed | Expanded |
|---|-----------|----------|
| Width | 96dp (80dp narrow option) | 220–360dp |
| Item layout | Icon above label | Icon beside label |
| Indicator | 56×32dp, behind the icon | 56dp high, behind icon and label |
| Label style | Label medium, active in `secondary` | Label large, active in `on-secondary-container` |

- Container: `surface`, elevation 0. The modal expanded rail uses `surface-container` with a scrim and large (16dp) corners.
- Put a menu button at the top if the rail can expand, then an optional FAB or extended FAB, then the items.
- A modal expanded rail works at every width, and it is the replacement for a modal drawer on phones.

```kotlin
val railState = rememberWideNavigationRailState()
val scope = rememberCoroutineScope()
val expanded = railState.targetValue == WideNavigationRailValue.Expanded
WideNavigationRail(
    state = railState,
    header = {
        IconButton(onClick = { scope.launch { railState.toggle() } }) {
            Icon(
                painterResource(R.drawable.list),
                contentDescription = if (expanded) "Collapse menu" else "Expand menu",
            )
        }
    },
) {
    Destination.entries.forEach { destination ->
        WideNavigationRailItem(
            railExpanded = expanded,
            selected = destination == current,
            onClick = { onSelect(destination) },
            icon = { Icon(painterResource(destination.icon), contentDescription = null) },
            label = { Text(destination.label) },
        )
    }
}
```

For the modal version, use `ModalWideNavigationRail` with the same items.

## Navigation Drawer

**No longer recommended.** Use an expanded rail (standard or modal). When you maintain an existing drawer: width 360dp, large corners on the end side, `secondary-container` for the active item, dividers and headers between groups.

## App Bar

**Use when**: A screen needs a title and one or two actions. Put more actions in a toolbar.

### Variants

| Variant | Height (with subtitle) | On scroll |
|---------|------------------------|-----------|
| Search | — | Holds a search bar in place of the title |
| Small | 64dp | Container color changes |
| Medium flexible | 112dp (136dp) | Collapses to 64dp |
| Large flexible | 120dp (152dp) | Collapses to 64dp |

- Text can be start-aligned or centered in every variant. "Center-aligned" is no longer a separate variant.
- On scroll the container changes from `surface` to `surface-container`. There is no shadow.
- The baseline medium (112dp) and large (152dp) bars are no longer recommended.
- Compose code: `component-catalog.md`, App Bar.

### Web implementation

```html
<!-- Small app bar -->
<header class="md3-top-app-bar">
  <md-icon-button aria-label="Open menu">
    <md-icon>menu</md-icon>
  </md-icon-button>
  <h1 class="md3-top-app-bar__title">Page Title</h1>
  <md-icon-button aria-label="Search">
    <md-icon>search</md-icon>
  </md-icon-button>
  <md-icon-button aria-label="More options">
    <md-icon>more_vert</md-icon>
  </md-icon-button>
</header>

<!-- Medium flexible app bar (expanded state; collapse to 64px on scroll) -->
<header class="md3-top-app-bar md3-top-app-bar--medium">
  <div class="md3-top-app-bar__row">
    <md-icon-button aria-label="Back"><md-icon>arrow_back</md-icon></md-icon-button>
    <span class="md3-top-app-bar__title-collapsed"></span>
    <md-icon-button aria-label="More"><md-icon>more_vert</md-icon></md-icon-button>
  </div>
  <div class="md3-top-app-bar__expanded-title">
    <h1>Page Title</h1>
  </div>
</header>
```

```css
.md3-top-app-bar {
  display: flex;
  align-items: center;
  height: 64px;
  padding: 0 4px;
  background: var(--md-sys-color-surface);
  color: var(--md-sys-color-on-surface);
}

.md3-top-app-bar__title {
  flex: 1;
  padding: 0 12px;
  font: var(--md-sys-typescale-title-large);
  margin: 0;
}

/* Scrolled state: change the container color, no shadow */
.md3-top-app-bar--scrolled {
  background: var(--md-sys-color-surface-container);
}
```

### Scroll Behavior

```javascript
// Change the container color when content scrolls under the bar.
// In the web shell below, .md3-main scrolls. If your page scrolls, use window and scrollY.
const appBar = document.querySelector('.md3-top-app-bar');
const scroller = document.querySelector('.md3-main');
scroller.addEventListener('scroll', () => {
  appBar.classList.toggle('md3-top-app-bar--scrolled', scroller.scrollTop > 0);
});
```

## Tabs

**Use when**: Switching between related content at the same hierarchy level.

### Primary vs Secondary

- **Primary tabs**: Top-level content switching (Flights / Hotels / Explore)
- **Secondary tabs**: Sub-sections within primary content

Compose: `PrimaryTabRow`, `SecondaryTabRow` and their scrollable versions. `TabRow` and `ScrollableTabRow` are deprecated.

```html
<!-- Primary tabs -->
<md-tabs>
  <md-primary-tab active>
    <md-icon slot="icon">flight</md-icon>
    Flights
  </md-primary-tab>
  <md-primary-tab>Hotels</md-primary-tab>
  <md-primary-tab>Car Rental</md-primary-tab>
</md-tabs>

<!-- Secondary tabs (nested under primary) -->
<md-tabs>
  <md-secondary-tab active>Overview</md-secondary-tab>
  <md-secondary-tab>Reviews</md-secondary-tab>
  <md-secondary-tab>Photos</md-secondary-tab>
</md-tabs>
```

### Tab + Panel Connection

```html
<md-tabs id="my-tabs">
  <md-primary-tab id="tab-1" aria-controls="panel-1" active>Tab 1</md-primary-tab>
  <md-primary-tab id="tab-2" aria-controls="panel-2">Tab 2</md-primary-tab>
</md-tabs>

<div id="panel-1" role="tabpanel" aria-labelledby="tab-1">
  Panel 1 content
</div>
<div id="panel-2" role="tabpanel" aria-labelledby="tab-2" hidden>
  Panel 2 content
</div>

<script>
  document.getElementById('my-tabs').addEventListener('change', (e) => {
    // Hide all panels
    document.querySelectorAll('[role="tabpanel"]').forEach(p => p.hidden = true);
    // Show selected panel
    const activeTab = e.target.querySelector('[active]');
    const panelId = activeTab.getAttribute('aria-controls');
    document.getElementById(panelId).hidden = false;
  });
</script>
```

## Responsive Navigation Pattern

The navigation component changes with the window. The destinations and their order stay the same.

```
Compact (<600dp):                    Navigation bar
Medium and expanded (600–1199dp):    Collapsed rail
Large and extra-large (1200dp+):     Expanded rail
```

`NavigationSuiteScaffold` makes the first two changes for you. It never picks the expanded rail by default. Pass `navigationSuiteType = NavigationSuiteType.WideNavigationRailExpanded` when you want it.

### Web shell

One `<nav>` with one list of links. CSS turns it into a bar, a collapsed rail or an expanded rail, so there is no duplicate markup to keep in sync.

```html
<div class="md3-app">
  <nav class="md3-nav" aria-label="Main">
    <a class="md3-nav__item" href="/" aria-current="page">
      <span class="md3-nav__icon"><md-icon>home</md-icon></span>
      <span class="md3-nav__label">Home</span>
    </a>
    <a class="md3-nav__item" href="/search">
      <span class="md3-nav__icon"><md-icon>search</md-icon></span>
      <span class="md3-nav__label">Search</span>
    </a>
    <a class="md3-nav__item" href="/settings">
      <span class="md3-nav__icon"><md-icon>settings</md-icon></span>
      <span class="md3-nav__label">Settings</span>
    </a>
  </nav>

  <div class="md3-main">
    <header class="md3-top-app-bar">
      <h1 class="md3-top-app-bar__title">Home</h1>
    </header>
    <main class="md3-body"><!-- Page content --></main>
  </div>
</div>
```

```css
.md3-app {
  display: flex;
  flex-direction: column-reverse; /* compact: bar at the bottom */
  height: 100dvh;
  background: var(--md-sys-color-surface);
  color: var(--md-sys-color-on-surface);
}

.md3-main { flex: 1; min-width: 0; min-height: 0; overflow-y: auto; }
.md3-main > .md3-top-app-bar { position: sticky; top: 0; z-index: 1; }
.md3-body { padding: 16px; }

/* Compact: navigation bar */
.md3-nav {
  display: flex;
  flex: none;
  box-sizing: border-box;
  height: calc(64px + env(safe-area-inset-bottom, 0px));
  padding-bottom: env(safe-area-inset-bottom, 0px);
  background: var(--md-sys-color-surface-container);
}

.md3-nav__item {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 4px;
  color: var(--md-sys-color-on-surface-variant);
  font: var(--md-sys-typescale-label-medium);
  text-decoration: none;
}

.md3-nav__icon {
  display: grid;
  place-items: center;
  width: 56px;
  height: 32px;
  border-radius: var(--md-sys-shape-corner-full);
}

.md3-nav__item[aria-current="page"] { color: var(--md-sys-color-secondary); }
.md3-nav__item[aria-current="page"] .md3-nav__icon {
  background: var(--md-sys-color-secondary-container);
  color: var(--md-sys-color-on-secondary-container);
}

/* Medium and expanded: collapsed rail */
@media (min-width: 600px) {
  .md3-app { flex-direction: row; }
  .md3-body { padding: 24px; }
  .md3-nav {
    flex-direction: column;
    gap: 4px;
    width: 96px;
    height: auto;
    padding: 44px 0 0;
    background: var(--md-sys-color-surface);
  }
  .md3-nav__item { flex: none; min-height: 64px; }
}

/* Large and up: expanded rail */
@media (min-width: 1200px) {
  .md3-nav { width: 220px; padding-inline: 20px; }
  .md3-nav__item {
    flex-direction: row;
    justify-content: flex-start;
    gap: 8px;
    min-height: 56px;
    padding-inline: 16px;
    border-radius: var(--md-sys-shape-corner-full);
    font: var(--md-sys-typescale-label-large);
  }
  .md3-nav__icon { width: 24px; }
  .md3-nav__item[aria-current="page"] {
    background: var(--md-sys-color-secondary-container);
    color: var(--md-sys-color-on-secondary-container);
  }
}
```
