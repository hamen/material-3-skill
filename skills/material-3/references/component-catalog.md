# MD3 Component Catalog

Complete reference for Material Design 3 components. **Primary mappings:** Jetpack Compose (`androidx.compose.material3`) where most users ship UIs today; **web** uses `@material/web` element names and imports — [Material Web is maintenance-only](https://m3.material.io/develop/web).

## Status: Q4 2026

Compose snippets on this page compile against `material3` 1.5.0 (BOM `2026.12.00`) with no deprecated calls. `R.drawable.*` stands for your own icons. Snippets that need an opt-in show it.

- **No longer recommended by the spec:** segmented buttons, navigation drawers, bottom app bars, baseline navigation bars and rails, medium and large app bars, small and surface-colored FABs, assist and suggestion chips. Each section names the replacement.
- **Web:** `@material/web` is in maintenance mode and has no supported Expressive components. Elements marked *(labs)* are experiments that can change in any release.
- **Shapes parameter:** in Compose, passing `shapes = …` (plural) selects the expressive version of a component. It morphs when pressed or selected. The overload with `shape = …` keeps the baseline look. Text fields are the exception: they have no `shapes`, so set the expressive style with `shape` and `colors`.

## Actions

### Buttons

MD3 has 5 button colors ordered by emphasis: Filled > Filled Tonal > Elevated > Outlined > Text. Each comes in 5 sizes and 2 shapes (round, square), as a default or a toggle button.

#### Jetpack Compose

`Button`, `FilledTonalButton`, `ElevatedButton`, `OutlinedButton` and `TextButton` share the same parameters.

```kotlin
val size = ButtonDefaults.MediumContainerHeight // 56dp
Button(
    onClick = onClick,
    shapes = ButtonDefaults.shapesFor(size), // round at rest, squarer when pressed
    modifier = Modifier.heightIn(size),
    contentPadding = ButtonDefaults.contentPaddingFor(size),
) {
    Text("Get started", style = ButtonDefaults.textStyleFor(size))
}
```

For toggle buttons, use `ToggleButton(checked, onCheckedChange, buttonSize = ToggleButtonSize.Medium)`. It also comes in elevated, tonal and outlined versions.

#### Web attributes (shared by all button types)

| Attribute | Type | Description |
|-----------|------|-------------|
| `disabled` | boolean | Disables the button |
| `href` | string | Turns button into a link |
| `target` | string | Link target (`_blank`, etc.) |
| `trailing-icon` | boolean | Moves icon to trailing position |
| `type` | string | Form type: `button`, `submit`, `reset` |

#### Filled Button
**Element**: `md-filled-button` | **Import**: `@material/web/button/filled-button.js`
**Use when**: Primary action, highest emphasis.

```html
<md-filled-button>Get started</md-filled-button>
<md-filled-button href="/signup">
  <md-icon slot="icon">arrow_forward</md-icon>
  Sign up
</md-filled-button>
```

**Customize**: `--md-filled-button-container-color`, `--md-filled-button-label-text-color`, `--md-filled-button-container-shape`, `--md-filled-button-container-height`

#### Filled Tonal Button
**Element**: `md-filled-tonal-button` | **Import**: `@material/web/button/filled-tonal-button.js`
**Use when**: Medium emphasis, softer than filled. Secondary actions alongside a filled button.

```html
<md-filled-tonal-button>Save draft</md-filled-tonal-button>
```

**Customize**: `--md-filled-tonal-button-container-color`, `--md-filled-tonal-button-label-text-color`

#### Elevated Button
**Element**: `md-elevated-button` | **Import**: `@material/web/button/elevated-button.js`
**Use when**: Medium emphasis with shadow. Use on colored backgrounds where tonal button blends in.

```html
<md-elevated-button>Add to cart</md-elevated-button>
```

#### Outlined Button
**Element**: `md-outlined-button` | **Import**: `@material/web/button/outlined-button.js`
**Use when**: Medium emphasis, neutral. Good for secondary actions.

```html
<md-outlined-button>Cancel</md-outlined-button>
```

**Customize**: `--md-outlined-button-outline-color`, `--md-outlined-button-outline-width`

#### Text Button
**Element**: `md-text-button` | **Import**: `@material/web/button/text-button.js`
**Use when**: Lowest emphasis. Inline actions, dialog actions, less important options.

```html
<md-text-button>Learn more</md-text-button>
```

#### Button Sizes (Expressive)

| Size | Height | Icon | Square corner | Compose constant |
|------|--------|------|---------------|------------------|
| Extra small | 32dp | 20dp | 12dp | `ButtonDefaults.ExtraSmallContainerHeight` |
| Small (default) | 40dp | 20dp | 12dp | `ButtonDefaults.MinHeight` |
| Medium | 56dp | 24dp | 16dp | `ButtonDefaults.MediumContainerHeight` |
| Large | 96dp | 32dp | 28dp | `ButtonDefaults.LargeContainerHeight` |
| Extra large | 136dp | 40dp | 28dp | `ButtonDefaults.ExtraLargeContainerHeight` |

`@material/web` has no size attribute. To approximate a size, set the height (and the label size to match):
```css
md-filled-button.medium { --md-filled-button-container-height: 56px; }
```

**A11y**: Buttons have built-in button role. Use `aria-label` when using icon-only buttons. Minimum touch target 48x48dp.

### Button Group
**Compose**: `ButtonGroup` (standard), or a row of `ToggleButton` with connected shapes | **Web**: no element
**Use when**: Grouping related actions, or picking one or more options. A **connected** group replaces the segmented button.

```kotlin
@Composable
fun ViewPicker(selected: Int, onSelect: (Int) -> Unit) {
    val options = listOf("Day", "Week", "Month")
    Row(
        modifier = Modifier.selectableGroup(),
        horizontalArrangement = Arrangement.spacedBy(ButtonGroupDefaults.ConnectedSpaceBetween),
    ) {
        options.forEachIndexed { index, label ->
            ToggleButton(
                checked = index == selected,
                onCheckedChange = { onSelect(index) },
                modifier = Modifier.weight(1f).semantics { role = Role.RadioButton },
                shapes = when (index) {
                    0 -> ButtonGroupDefaults.connectedLeadingButtonShapes()
                    options.lastIndex -> ButtonGroupDefaults.connectedTrailingButtonShapes()
                    else -> ButtonGroupDefaults.connectedMiddleButtonShapes()
                },
            ) { Text(label) }
        }
    }
}
```

The role above is for single choice. For multiple choice, set `Role.Checkbox` and remove `selectableGroup()`. The standard `ButtonGroup` takes an `overflowIndicator` and moves items that do not fit into a menu.

### Split Button
**Compose**: `SplitButtonLayout` with `SplitButtonDefaults.LeadingButton` / `TrailingButton` (also tonal, elevated, outlined) | **Web**: no element
**Use when**: One main action has a few close alternatives.

```kotlin
var menuOpen by remember { mutableStateOf(false) }
SplitButtonLayout(
    leadingButton = {
        SplitButtonDefaults.LeadingButton(onClick = onSend) { Text("Send") }
    },
    trailingButton = {
        SplitButtonDefaults.TrailingButton(
            checked = menuOpen,
            onCheckedChange = { menuOpen = it },
        ) {
            Icon(painterResource(R.drawable.more), contentDescription = "More send options")
        }
    },
)
// While menuOpen is true, show a menu with the alternatives (see Menu)
```

### FAB (Floating Action Button)
**Compose**: `FloatingActionButton` (56dp), `MediumFloatingActionButton` (80dp), `LargeFloatingActionButton` (96dp)
**Element**: `md-fab` | **Import**: `@material/web/fab/fab.js`
**Use when**: The single most important action on a screen.

The spec no longer recommends the small FAB (40dp) or surface-colored FABs. Use a primary, secondary or tertiary color, or one of their container colors.

| Attribute | Type | Description |
|-----------|------|-------------|
| `size` | string | `small`, `medium` (default), `large` |
| `variant` | string | `surface`, `primary`, `secondary`, `tertiary` |
| `label` | string | Text label (for extended FAB) |

```html
<md-fab aria-label="Create new">
  <md-icon slot="icon">add</md-icon>
</md-fab>

<md-fab size="large" variant="tertiary" aria-label="Edit">
  <md-icon slot="icon">edit</md-icon>
</md-fab>
```

**Customize**: `--md-fab-container-color`, `--md-fab-container-shape`, `--md-fab-icon-color`
**A11y**: Always provide `aria-label` since FABs are icon-only.

### Extended FAB
**Compose**: `SmallExtendedFloatingActionButton` (56dp), `MediumExtendedFloatingActionButton` (80dp), `LargeExtendedFloatingActionButton` (96dp)
**Element**: `md-fab` with a `label` (there is no separate element)
**Use when**: The primary action needs text to be clear. The baseline `ExtendedFloatingActionButton` is replaced by the small size.

```html
<md-fab label="New message">
  <md-icon slot="icon">edit</md-icon>
</md-fab>
```

### FAB Menu
**Compose**: `FloatingActionButtonMenu` | **Web**: no element
**Use when**: A FAB opens a few related actions. It replaces custom "speed dial" menus.

```kotlin
var expanded by rememberSaveable { mutableStateOf(false) }
FloatingActionButtonMenu(
    expanded = expanded,
    button = {
        ToggleFloatingActionButton(checked = expanded, onCheckedChange = { expanded = it }) {
            // checkedProgress and animateIcon come from the scopes of this lambda and the defaults
            val icon by remember {
                derivedStateOf { if (checkedProgress > 0.5f) R.drawable.close else R.drawable.add }
            }
            with(ToggleFloatingActionButtonDefaults) {
                Icon(
                    painterResource(icon),
                    contentDescription = if (expanded) "Close menu" else "Create",
                    modifier = Modifier.animateIcon({ checkedProgress }),
                )
            }
        }
    },
) {
    FloatingActionButtonMenuItem(
        onClick = { expanded = false; onNewMail() },
        icon = { Icon(painterResource(R.drawable.mail), contentDescription = null) },
        text = { Text("Mail") },
    )
    FloatingActionButtonMenuItem(
        onClick = { expanded = false; onNewEvent() },
        icon = { Icon(painterResource(R.drawable.edit), contentDescription = null) },
        text = { Text("Event") },
    )
}
```

### Icon Button
**Compose**: `IconButton`, `FilledIconButton`, `FilledTonalIconButton`, `OutlinedIconButton`, and `…IconToggleButton` versions. Sizes match the button heights (32–136dp), each in narrow, default and wide: `IconButtonDefaults.mediumContainerSize()`.
**Element**: `md-icon-button` | **Import**: `@material/web/iconbutton/icon-button.js`

4 variants with separate elements:

| Variant | Element | Import |
|---------|---------|--------|
| Standard | `md-icon-button` | `@material/web/iconbutton/icon-button.js` |
| Filled | `md-filled-icon-button` | `@material/web/iconbutton/filled-icon-button.js` |
| Filled Tonal | `md-filled-tonal-icon-button` | `@material/web/iconbutton/filled-tonal-icon-button.js` |
| Outlined | `md-outlined-icon-button` | `@material/web/iconbutton/outlined-icon-button.js` |

| Attribute | Type | Description |
|-----------|------|-------------|
| `toggle` | boolean | Enables toggle behavior |
| `selected` | boolean | Selected state (when toggle) |

```html
<md-icon-button aria-label="Settings">
  <md-icon>settings</md-icon>
</md-icon-button>

<!-- Toggle icon button (like/unlike) -->
<md-icon-button toggle aria-label="Favorite">
  <md-icon>favorite_border</md-icon>
  <md-icon slot="selected">favorite</md-icon>
</md-icon-button>
```

**A11y**: Always provide `aria-label`. Toggle buttons should have descriptive labels for both states.

### Segmented Buttons
**No longer recommended.** Use a connected button group (see [Button Group](#button-group)).

Compose still has `SingleChoiceSegmentedButtonRow` and `MultiChoiceSegmentedButtonRow` for existing screens. On the web, build the group with buttons and tokens:

```html
<div class="md3-connected-group" role="group" aria-label="View">
  <button class="md3-connected-button" aria-pressed="true">List</button>
  <button class="md3-connected-button" aria-pressed="false">Grid</button>
</div>
```

```css
.md3-connected-group { display: flex; gap: 2px; }
.md3-connected-button {
  flex: 1;
  height: 40px;
  padding: 0 16px;
  border: none;
  border-radius: var(--md-sys-shape-corner-small, 8px);
  background: var(--md-sys-color-surface-container);
  color: var(--md-sys-color-on-surface-variant);
  font: var(--md-sys-typescale-label-large);
  cursor: pointer;
}
.md3-connected-button:first-child { border-start-start-radius: 20px; border-end-start-radius: 20px; }
.md3-connected-button:last-child { border-start-end-radius: 20px; border-end-end-radius: 20px; }
.md3-connected-button[aria-pressed="true"] {
  border-radius: 20px;
  background: var(--md-sys-color-primary);
  color: var(--md-sys-color-on-primary);
}
```

## Communication

### Badge
**Compose**: `BadgedBox(badge = { Badge { Text("3") } }) { … }` | **Web**: `md-badge` *(labs)*, or CSS:

```html
<div class="md3-badge-container">
  <md-icon>notifications</md-icon>
  <span class="md3-badge md3-badge--large">3</span>
</div>
```

```css
.md3-badge-container { position: relative; display: inline-flex; }
.md3-badge {
  position: absolute;
  top: -4px;
  right: -4px;
  background: var(--md-sys-color-error);
  color: var(--md-sys-color-on-error);
  border-radius: var(--md-sys-shape-corner-full);
  font: var(--md-sys-typescale-label-small);
}
.md3-badge--small { width: 6px; height: 6px; padding: 0; } /* dot only */
.md3-badge--large { min-width: 16px; height: 16px; padding: 0 4px; text-align: center; }
```

### Loading Indicator
**Compose**: `LoadingIndicator`, `ContainedLoadingIndicator` (experimental) | **Web**: no element
**Use when**: A wait is under about 5 seconds, or for pull to refresh. It is a shape that morphs, not a bar or a ring. Do not use it when progress can change from indeterminate to determinate.

```kotlin
@OptIn(ExperimentalMaterial3ExpressiveApi::class)
@Composable
fun RefreshableList(isRefreshing: Boolean, onRefresh: () -> Unit, content: @Composable () -> Unit) {
    val state = rememberPullToRefreshState()
    PullToRefreshBox(
        isRefreshing = isRefreshing,
        onRefresh = onRefresh,
        state = state,
        indicator = {
            PullToRefreshDefaults.LoadingIndicator(
                state = state,
                isRefreshing = isRefreshing,
                modifier = Modifier.align(Alignment.TopCenter),
            )
        },
    ) { content() }
}
```

### Progress Indicator
**Compose**: flat (`LinearProgressIndicator`, `CircularProgressIndicator`) or wavy. `progress` is a lambda, so reading it does not recompose the caller.

```kotlin
LinearWavyProgressIndicator(progress = { fraction })
CircularWavyProgressIndicator() // indeterminate
```

**Elements**: `md-linear-progress`, `md-circular-progress`
**Import**: `@material/web/progress/linear-progress.js`, `@material/web/progress/circular-progress.js`

| Attribute | Type | Description |
|-----------|------|-------------|
| `value` | number | Current progress (0–1) |
| `max` | number | Maximum value (default 1) |
| `indeterminate` | boolean | Shows indeterminate animation |
| `four-color` | boolean | Four-color indeterminate variant |

```html
<!-- Determinate -->
<md-linear-progress value="0.6"></md-linear-progress>
<md-circular-progress value="0.75"></md-circular-progress>

<!-- Indeterminate -->
<md-linear-progress indeterminate></md-linear-progress>
<md-circular-progress indeterminate></md-circular-progress>
```

**Customize**: `--md-linear-progress-active-indicator-color`, `--md-circular-progress-active-indicator-color`
**A11y**: Has built-in `progressbar` role. Add `aria-label` for context (e.g., "Loading messages").

### Snackbar
**Compose**: `SnackbarHost(hostState)` in the `Scaffold`, then `hostState.showSnackbar(…)` | **Web**: no element. Implement with standard HTML:

```html
<div class="md3-snackbar" role="status" aria-live="polite">
  <span class="md3-snackbar__text">Message sent</span>
  <md-text-button class="md3-snackbar__action">Undo</md-text-button>
  <md-icon-button class="md3-snackbar__close" aria-label="Dismiss">
    <md-icon>close</md-icon>
  </md-icon-button>
</div>
```

```css
.md3-snackbar {
  background: var(--md-sys-color-inverse-surface);
  color: var(--md-sys-color-inverse-on-surface);
  border-radius: var(--md-sys-shape-corner-extra-small);
  padding: 12px 16px;
  display: flex;
  align-items: center;
  gap: 8px;
  min-height: 48px;
  max-width: 560px;
}
```

### Tooltip
**Compose**: `TooltipBox` with `PlainTooltip` or `RichTooltip` (experimental) | **Web**: no element

Two types:
- **Plain**: Short text label, appears on hover/focus. Use for icon buttons and truncated text.
- **Rich**: Multi-line with optional actions. Use for complex explanations.

## Containment

### Card
**Compose**: `Card`, `ElevatedCard`, `OutlinedCard` | **Web**: `md-filled-card`, `md-elevated-card`, `md-outlined-card` *(labs)*, or CSS. Three variants:

| Variant | Appearance | Elevation |
|---------|-----------|-----------|
| Filled | Surface-container-highest fill, no border | Level 0 |
| Outlined | Surface fill, outline-variant border | Level 0 |
| Elevated | Surface-container-low fill, shadow | Level 1 |

```html
<!-- Outlined card -->
<div class="md3-card md3-card--outlined">
  <div class="md3-card__content">
    <h3 style="font: var(--md-sys-typescale-title-medium)">Title</h3>
    <p style="font: var(--md-sys-typescale-body-medium); color: var(--md-sys-color-on-surface-variant)">
      Supporting text
    </p>
  </div>
  <div class="md3-card__actions">
    <md-filled-tonal-button>Action</md-filled-tonal-button>
  </div>
</div>

<!-- Filled card -->
<div class="md3-card md3-card--filled">...</div>

<!-- Elevated card -->
<div class="md3-card md3-card--elevated">...</div>
```

```css
.md3-card {
  border-radius: var(--md-sys-shape-corner-medium, 12px);
  overflow: hidden;
}
.md3-card--outlined {
  background: var(--md-sys-color-surface);
  border: 1px solid var(--md-sys-color-outline-variant);
}
.md3-card--filled {
  background: var(--md-sys-color-surface-container-highest);
}
.md3-card--elevated {
  background: var(--md-sys-color-surface-container-low);
  box-shadow: 0 1px 2px rgba(0,0,0,0.3), 0 1px 3px 1px rgba(0,0,0,0.15);
}
.md3-card__content { padding: 16px; }
.md3-card__actions { padding: 16px; display: flex; gap: 8px; justify-content: flex-end; }
```

### Dialog
**Compose**: `AlertDialog` for a title, text and buttons; `BasicAlertDialog` for your own content
**Element**: `md-dialog` | **Import**: `@material/web/dialog/dialog.js`

| Attribute | Type | Description |
|-----------|------|-------------|
| `open` | boolean | Shows the dialog |
| `type` | string | `alert` (default) |

```html
<md-dialog id="confirm-dialog">
  <div slot="headline">Confirm action</div>
  <form slot="content" id="confirm-form" method="dialog">
    Are you sure you want to proceed?
  </form>
  <div slot="actions">
    <md-text-button form="confirm-form" value="cancel">Cancel</md-text-button>
    <md-filled-tonal-button form="confirm-form" value="confirm">Confirm</md-filled-tonal-button>
  </div>
</md-dialog>
```

**A11y**: Dialog traps focus automatically. Use `slot="headline"` for accessible title.

### Bottom Sheet
**Compose**: `ModalBottomSheet`, `BottomSheetScaffold` (experimental). `ModalBottomSheet` opens itself when it enters the composition | **Web**: no element
Two variants: Standard (persistent, coexists with content) and Modal (blocks interaction, has scrim).

Use `rememberBottomSheetState`. `rememberModalBottomSheetState(skipPartiallyExpanded)` is deprecated; list the allowed values instead. A short sheet no longer drops the half-open stop by itself, so leave `PartiallyExpanded` out when you do not want it.

```kotlin
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun FilterSheet(onDismiss: () -> Unit) {
    val sheetState = rememberBottomSheetState(
        initialValue = SheetValue.Hidden,
        enabledValues = setOf(SheetValue.Hidden, SheetValue.Expanded), // no half-open stop
    )
    val scope = rememberCoroutineScope()
    ModalBottomSheet(onDismissRequest = onDismiss, sheetState = sheetState) {
        Button(
            onClick = {
                scope.launch { sheetState.hide() }.invokeOnCompletion {
                    if (!sheetState.isVisible) onDismiss()
                }
            },
        ) { Text("Apply") }
    }
}
```

### Side Sheet
**No component in Compose or @material/web.** On expanded windows, use a supporting pane (see `layout-and-responsive.md`). Two variants: Standard (docked alongside content) and Modal (overlays content with scrim).

### Divider
**Compose**: `HorizontalDivider`, `VerticalDivider` (`Divider` is deprecated)
**Element**: `md-divider` | **Import**: `@material/web/divider/divider.js`

| Attribute | Type | Description |
|-----------|------|-------------|
| `inset` | boolean | Adds inset on both sides |
| `inset-start` | boolean | Adds inset on start side |
| `inset-end` | boolean | Adds inset on end side |

```html
<md-divider></md-divider>
<md-divider inset></md-divider>
```

### Carousel
**Compose**: `HorizontalMultiBrowseCarousel`, `HorizontalUncontainedCarousel`, `HorizontalCenteredHeroCarousel` | **Web**: no element. Three configurations:
- **Multi-browse**: Multiple items visible, scrollable
- **Uncontained**: Items extend beyond viewport edges
- **Hero**: One large featured item with smaller previews

## Input

### Checkbox
**Compose**: `Checkbox`, `TriStateCheckbox`
**Element**: `md-checkbox` | **Import**: `@material/web/checkbox/checkbox.js`

| Attribute | Type | Description |
|-----------|------|-------------|
| `checked` | boolean | Checked state |
| `indeterminate` | boolean | Indeterminate state |
| `disabled` | boolean | Disabled state |
| `required` | boolean | Required for form validation |

```html
<label>
  <md-checkbox></md-checkbox>
  Accept terms
</label>

<label>
  <md-checkbox checked></md-checkbox>
  Remember me
</label>
```

**A11y**: Wrap in `<label>` or use `aria-label`. Checkbox has built-in checkbox role.

### Chips
**Compose**: `FilterChip`, `ElevatedFilterChip`, `InputChip`

The 2026 expressive update covers **filter** and **input** chips: 12dp corners at rest, fully rounded when selected. Input chips for people are always fully rounded. The spec recommends replacing **assist** and **suggestion** chips with extra-small buttons (square shape, outlined or elevated).

```kotlin
FilterChip(
    selected = selected,
    onClick = onToggle,
    label = { Text("Unread") },
    shapes = FilterChipDefaults.shapes(), // 12dp corners, fully rounded when selected
)
```

**Elements**: `md-chip-set`, `md-assist-chip`, `md-filter-chip`, `md-input-chip`, `md-suggestion-chip`
**Import**: `@material/web/chips/*.js`

| Variant | Element | Use |
|---------|---------|-----|
| Assist (use a button instead) | `md-assist-chip` | Smart suggestions, shortcuts |
| Filter | `md-filter-chip` | Filtering content, multi-select |
| Input | `md-input-chip` | User input tokens (email recipients) |
| Suggestion (use a button instead) | `md-suggestion-chip` | Suggested responses, queries |

```html
<md-chip-set>
  <md-filter-chip label="Vegetarian" selected></md-filter-chip>
  <md-filter-chip label="Vegan"></md-filter-chip>
  <md-filter-chip label="Gluten-free"></md-filter-chip>
</md-chip-set>

<md-chip-set>
  <md-input-chip label="user@example.com"></md-input-chip>
</md-chip-set>
```

### Menu
**Compose**: the baseline `DropdownMenu`, or the expressive **vertical menu** (recommended for new designs), which has groups with gaps and a clear selected state.

```kotlin
var open by remember { mutableStateOf(false) }
Box {
    IconButton(onClick = { open = true }) {
        Icon(painterResource(R.drawable.more), contentDescription = "Sort")
    }
    DropdownMenuPopup(expanded = open, onDismissRequest = { open = false }) {
        DropdownMenuGroup(shapes = MenuDefaults.groupShapes()) {
            options.forEachIndexed { index, label ->
                SelectableDropdownMenuItem(
                    selected = index == sort,
                    onClick = { onSort(index); open = false },
                    text = { Text(label) },
                    shapes = MenuDefaults.itemShape(index, options.size),
                )
            }
        }
    }
}
```

For vibrant colors, pass `containerColor = MenuDefaults.groupVibrantContainerColor` to the group and `colors = MenuDefaults.selectableItemVibrantColors()` to the items. For a menu attached to a text field, use `ExposedDropdownMenuBox`.

**Elements**: `md-menu`, `md-menu-item`, `md-sub-menu`
**Import**: `@material/web/menu/menu.js`, `@material/web/menu/menu-item.js`

| Attribute (menu) | Type | Description |
|-----------------|------|-------------|
| `anchor` | string | ID of the anchor element |
| `open` | boolean | Shows the menu |
| `positioning` | string | `absolute`, `fixed`, `popover` |

```html
<span style="position: relative;">
  <md-filled-button id="menu-trigger">Options</md-filled-button>
  <md-menu id="options-menu" anchor="menu-trigger">
    <md-menu-item>
      <div slot="headline">Edit</div>
      <md-icon slot="start">edit</md-icon>
    </md-menu-item>
    <md-menu-item>
      <div slot="headline">Delete</div>
      <md-icon slot="start">delete</md-icon>
    </md-menu-item>
  </md-menu>
</span>

<script>
  document.getElementById('menu-trigger').addEventListener('click', () => {
    document.getElementById('options-menu').open = !document.getElementById('options-menu').open;
  });
</script>
```

### Radio Button
**Compose**: `RadioButton`; put `Modifier.selectableGroup()` on the parent
**Element**: `md-radio` | **Import**: `@material/web/radio/radio.js`

```html
<div role="radiogroup" aria-label="Size">
  <label><md-radio name="size" value="s"></md-radio> Small</label>
  <label><md-radio name="size" value="m" checked></md-radio> Medium</label>
  <label><md-radio name="size" value="l"></md-radio> Large</label>
</div>
```

**A11y**: Group radios in a container with `role="radiogroup"` and `aria-label`.

### Slider
**Compose**: `Slider(state, onValueChange)`, `RangeSlider(state, onValueChange)`, `VerticalSlider`. Create the state with `rememberSliderState(value, steps, trackRange)`. The overloads that take a raw `value` are deprecated in 1.5.0.
**Element**: `md-slider` | **Import**: `@material/web/slider/slider.js`

| Attribute | Type | Description |
|-----------|------|-------------|
| `value` | number | Current value |
| `min` | number | Minimum value |
| `max` | number | Maximum value |
| `step` | number | Step increment (makes discrete) |
| `labeled` | boolean | Shows value label |
| `range` | boolean | Enables range selection |
| `value-start` | number | Start value (range mode) |
| `value-end` | number | End value (range mode) |

```html
<!-- Continuous -->
<md-slider value="50" min="0" max="100" aria-label="Volume"></md-slider>

<!-- Discrete with label -->
<md-slider value="3" min="1" max="10" step="1" labeled aria-label="Rating"></md-slider>

<!-- Range -->
<md-slider range value-start="20" value-end="80" min="0" max="100" aria-label="Price range"></md-slider>
```

### Switch
**Compose**: `Switch(checked, onCheckedChange, thumbContent = { … })`
**Element**: `md-switch` | **Import**: `@material/web/switch/switch.js`

| Attribute | Type | Description |
|-----------|------|-------------|
| `selected` | boolean | On state |
| `icons` | boolean | Show on/off icons |
| `disabled` | boolean | Disabled state |

```html
<label>
  <md-switch></md-switch>
  Dark mode
</label>

<label>
  <md-switch selected icons></md-switch>
  Notifications
</label>
```

**Customize**: `--md-switch-selected-handle-color`, `--md-switch-selected-track-color`

### Text Field
**Elements**: `md-filled-text-field`, `md-outlined-text-field`
**Import**: `@material/web/textfield/filled-text-field.js`, `@material/web/textfield/outlined-text-field.js`

| Attribute | Type | Description |
|-----------|------|-------------|
| `label` | string | Label text |
| `value` | string | Current value |
| `type` | string | Input type (text, email, password, number, textarea, etc.) |
| `placeholder` | string | Placeholder text |
| `required` | boolean | Required validation |
| `disabled` | boolean | Disabled state |
| `error` | boolean | Error state |
| `error-text` | string | Error message |
| `supporting-text` | string | Helper text |
| `prefix-text` | string | Prefix text |
| `suffix-text` | string | Suffix text |
| `maxlength` / `minlength` | number | Character limits (`maxlength` shows a counter) |
| `rows` | number | Rows (for textarea) |

```html
<!-- Outlined (recommended for most uses) -->
<md-outlined-text-field
  label="Email"
  type="email"
  required
  supporting-text="We'll never share your email">
</md-outlined-text-field>

<!-- Filled -->
<md-filled-text-field
  label="Search"
  type="text"
  placeholder="Type to search...">
  <md-icon slot="leading-icon">search</md-icon>
</md-filled-text-field>

<!-- With error -->
<md-outlined-text-field
  label="Password"
  type="password"
  error
  error-text="Password must be at least 8 characters"
  minlength="8">
</md-outlined-text-field>

<!-- Textarea -->
<md-outlined-text-field
  label="Message"
  type="textarea"
  rows="4"
  maxlength="500">
</md-outlined-text-field>
```

**Customize**: `--md-outlined-text-field-container-shape`, `--md-outlined-text-field-focus-outline-color`, `--md-filled-text-field-container-color`

#### Jetpack Compose

Use **`OutlinedTextField`** / **`TextField`** with a `TextFieldState`. The `value` / `onValueChange` overloads still work in 1.5.0 and are deprecated in the 1.6.0 alphas, so write new code with state. For passwords, use `SecureTextField` or `OutlinedSecureTextField`.

```kotlin
val email = rememberTextFieldState()
OutlinedTextField(
    state = email,
    modifier = Modifier.fillMaxWidth(),
    label = { Text("Email") },
    supportingText = { if (isError) Text("Enter a valid email") },
    isError = isError,
    lineLimits = TextFieldLineLimits.SingleLine,
)

// Expressive style: fully rounded, tonal, label inside the container
TextField(
    state = rememberTextFieldState(),
    label = { Text("City") },
    labelPosition = TextFieldLabelPosition.Inside(),
    shape = TextFieldDefaults.roundedShape,
    colors = TextFieldDefaults.tonalColors(),
)
```

The expressive style (June 2026) is fully rounded, has no active indicator line, and keeps the label inside the container for both filled and outlined fields.

### Date Picker
**Compose**: `DatePicker` or `DateRangePicker` in a `DatePickerDialog` | **Web**: no element. Three configurations:
- **Docked**: Inline calendar attached to input
- **Modal**: Full dialog for date selection
- **Range**: Select a date range

### Time Picker
**Compose**: see below | **Web**: no element. Three variants:

| Variant | Use | Compose |
|---------|-----|---------|
| Scroll | Inline, in a page, list or sheet | `TimeScroll` |
| Dial | In a modal | `TimePicker` in a `TimePickerDialog` |
| Input | Typing; offer it as a switch from the other two | `TimeInput` |

The overloads with `shapes` use the expressive style from October 2026, which Compose calls "vibrant".

```kotlin
val time = rememberTimePickerState(initialHour = 9, initialMinute = 30)
TimeScroll(state = time, shapes = TimePickerDefaults.shapes()) // inline
TimePicker(state = time, shapes = TimePickerDefaults.shapes()) // dial, inside a dialog
```

### Scroll Field
**Compose**: `ScrollField` | **Web**: no element
New in 2026. The user scrolls or types a number. Sizes: small (1–2 digits), medium (3), large (4). The list can be finite or loop. Combine several fields for values such as minutes and seconds.

```kotlin
val minutes = rememberScrollFieldState(itemCount = 60, index = 30)
ScrollField(state = minutes, contentDescription = "Minutes")
```

## Navigation

### App Bar
Four variants. The medium and large bars from before May 2025 are replaced by the flexible versions, which are shorter, wrap long titles, and support a subtitle and a centered title.

| Variant | Height (with subtitle) | Compose |
|---------|------------------------|---------|
| Search | — | `AppBarWithSearch` (experimental) |
| Small | 64dp | `TopAppBar` |
| Medium flexible | 112dp (136dp) | `MediumFlexibleTopAppBar` |
| Large flexible | 120dp (152dp) | `LargeFlexibleTopAppBar` |

On scroll, the bar changes from `surface` to `surface-container`. It has no shadow.

```kotlin
val scrollBehavior = TopAppBarDefaults.exitUntilCollapsedScrollBehavior()
Scaffold(
    modifier = Modifier.nestedScroll(scrollBehavior.nestedScrollConnection),
    topBar = {
        MediumFlexibleTopAppBar(
            title = { Text("Trips") },
            subtitle = { Text("3 upcoming") },
            navigationIcon = {
                IconButton(onClick = onBack) {
                    Icon(painterResource(R.drawable.arrow_back), contentDescription = "Back")
                }
            },
            scrollBehavior = scrollBehavior,
        )
    },
) { innerPadding -> body(innerPadding) }
```

Use an app bar for the title and one or two actions. Put page actions in a [toolbar](#toolbar).

**Web**: no element.

```html
<header class="md3-top-app-bar md3-top-app-bar--small">
  <md-icon-button aria-label="Menu"><md-icon>menu</md-icon></md-icon-button>
  <span class="md3-top-app-bar__title" style="font: var(--md-sys-typescale-title-large)">
    Page Title
  </span>
  <md-icon-button aria-label="Search"><md-icon>search</md-icon></md-icon-button>
  <md-icon-button aria-label="More"><md-icon>more_vert</md-icon></md-icon-button>
</header>
```

```css
.md3-top-app-bar {
  height: 64px;
  padding: 0 4px;
  display: flex;
  align-items: center;
  gap: 4px;
  background: var(--md-sys-color-surface);
  color: var(--md-sys-color-on-surface);
}
.md3-top-app-bar__title { flex: 1; padding: 0 12px; }
/* Scrolled state */
.md3-top-app-bar--scrolled { background: var(--md-sys-color-surface-container); }
```

### Navigation Bar
**Compose**: `ShortNavigationBar` (64dp, the flexible bar). The baseline `NavigationBar` (80dp) is no longer recommended.
**Element**: `md-navigation-bar`, `md-navigation-tab` *(labs)* | **Import**: `@material/web/labs/navigationbar/navigation-bar.js`, `@material/web/labs/navigationtab/navigation-tab.js`
**Use when**: 3–5 primary destinations, compact or medium windows.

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

At medium width, set `iconPosition = NavigationItemIconPosition.Start` to place the icon beside the label.

```html
<md-navigation-bar>
  <md-navigation-tab label="Home" active>
    <md-icon slot="active-icon">home</md-icon>
    <md-icon slot="inactive-icon">home</md-icon>
  </md-navigation-tab>
  <md-navigation-tab label="Explore">
    <md-icon slot="active-icon">explore</md-icon>
    <md-icon slot="inactive-icon">explore</md-icon>
  </md-navigation-tab>
  <md-navigation-tab label="Profile">
    <md-icon slot="active-icon">person</md-icon>
    <md-icon slot="inactive-icon">person</md-icon>
  </md-navigation-tab>
</md-navigation-bar>
```

### Navigation Rail
**Compose**: `WideNavigationRail`, `ModalWideNavigationRail` | **Web**: no element. CSS version in `navigation-patterns.md`
**Use when**: 3–7 destinations, medium windows and wider.

The rail is **collapsed** (96dp) or **expanded** (220–360dp) and can animate between the two. The expanded rail replaces the navigation drawer. See `navigation-patterns.md` for code.

### Navigation Drawer
**No longer recommended.** Use an expanded navigation rail. For existing screens, Compose keeps `ModalNavigationDrawer`, `DismissibleNavigationDrawer` and `PermanentNavigationDrawer`. The web has `md-navigation-drawer` and `md-navigation-drawer-modal` in `@material/web/labs/navigationdrawer/`.

### Search
**Compose**: `SearchBar` (collapsed) with `ExpandedFullScreenSearchBar` or `ExpandedDockedSearchBar` | **Web**: no element
Styles: **contained** (recommended, keeps a filled search container when open: `ExpandedFullScreenContainedSearchBar`) or **divided**. Use the docked version on expanded windows.

```kotlin
val searchState = rememberSearchBarState()
val query = rememberTextFieldState()
val inputField = @Composable {
    SearchBarDefaults.InputField(
        textFieldState = query,
        searchBarState = searchState,
        onSearch = onSearch,
        placeholder = { Text("Search mail") },
        leadingIcon = { Icon(painterResource(R.drawable.search), contentDescription = null) },
    )
}
SearchBar(state = searchState, inputField = inputField)
ExpandedFullScreenSearchBar(state = searchState, inputField = inputField) {
    // Suggestions or results
}
```

### Tabs
**Compose**: `PrimaryTabRow`, `SecondaryTabRow`, and `PrimaryScrollableTabRow` / `SecondaryScrollableTabRow` (`TabRow` is deprecated)
**Elements**: `md-tabs`, `md-primary-tab`, `md-secondary-tab`
**Import**: `@material/web/tabs/tabs.js`, `@material/web/tabs/primary-tab.js`, `@material/web/tabs/secondary-tab.js`

| Variant | Element | Use |
|---------|---------|-----|
| Primary | `md-primary-tab` | Top-level navigation within a page |
| Secondary | `md-secondary-tab` | Sub-sections within primary tabs |

```html
<md-tabs>
  <md-primary-tab active>
    <md-icon slot="icon">flight</md-icon>
    Flights
  </md-primary-tab>
  <md-primary-tab>
    <md-icon slot="icon">hotel</md-icon>
    Hotels
  </md-primary-tab>
  <md-primary-tab>
    <md-icon slot="icon">explore</md-icon>
    Explore
  </md-primary-tab>
</md-tabs>
```

**A11y**: Tab set has built-in tablist role. Connect tabs to panels with `aria-controls`.

### Toolbar
**Compose**: docked `FlexibleBottomAppBar` (64dp), floating `HorizontalFloatingToolbar` / `VerticalFloatingToolbar` | **Web**: no element
**Use when**: The page has several actions. The docked toolbar replaces the bottom app bar (80dp). Do not show a toolbar and a navigation bar at the same time.

```kotlin
HorizontalFloatingToolbar(
    expanded = true,
    floatingActionButton = {
        FloatingToolbarDefaults.VibrantFloatingActionButton(onClick = onAdd) {
            Icon(painterResource(R.drawable.add), contentDescription = "Add")
        }
    },
    colors = FloatingToolbarDefaults.vibrantFloatingToolbarColors(),
) {
    IconButton(onClick = onEdit) {
        Icon(painterResource(R.drawable.edit), contentDescription = "Edit")
    }
    IconButton(onClick = onShare) {
        Icon(painterResource(R.drawable.share), contentDescription = "Share")
    }
}
```

Use the standard colors by default, and vibrant (as above) to stress the actions.

## Data Display

### List
**Compose**: `ListItem`, `SegmentedListItem`. Expressive lists are recommended for new designs, in a standard or segmented style.

```kotlin
LazyColumn(verticalArrangement = Arrangement.spacedBy(ListItemDefaults.SegmentedGap)) {
    itemsIndexed(mails) { index, mail ->
        SegmentedListItem(
            selected = mail.id == selectedId,
            onClick = { onOpen(mail.id) },
            shapes = ListItemDefaults.segmentedShapes(index = index, count = mails.size),
            leadingContent = { Icon(painterResource(R.drawable.mail), contentDescription = null) },
            supportingContent = { Text(mail.subject) },
        ) { Text(mail.sender) }
    }
}
```

There are overloads for a plain row, `onClick`, `selected` and `checked`. The old `ListItem(headlineContent = …)` is deprecated; the headline is now the trailing `content` lambda.

**Elements**: `md-list`, `md-list-item`
**Import**: `@material/web/list/list.js`, `@material/web/list/list-item.js`

| Attribute (list-item) | Type | Description |
|----------------------|------|-------------|
| `type` | string | `text` (default), `button`, `link` |
| `href` | string | URL (when type="link") |
| `disabled` | boolean | Disabled state |

```html
<md-list>
  <!-- One-line -->
  <md-list-item>Single line item</md-list-item>

  <!-- Two-line with icon -->
  <md-list-item>
    <md-icon slot="start">person</md-icon>
    <div slot="headline">Jane Smith</div>
    <div slot="supporting-text">Senior Developer</div>
  </md-list-item>

  <!-- Three-line -->
  <md-list-item>
    <md-icon slot="start">mail</md-icon>
    <div slot="headline">Meeting notes</div>
    <div slot="supporting-text">Please review the attached notes from today's standup meeting and provide feedback.</div>
    <div slot="trailing-supporting-text">3 min ago</div>
  </md-list-item>

  <md-divider></md-divider>

  <!-- Clickable item -->
  <md-list-item type="button" onclick="handleClick()">
    <md-icon slot="start">settings</md-icon>
    <div slot="headline">Settings</div>
    <md-icon slot="end">chevron_right</md-icon>
  </md-list-item>
</md-list>
```

**Slots**: `start` (leading element), `end` (trailing element), `headline` (primary text), `supporting-text` (secondary text), `trailing-supporting-text` (trailing metadata), `overline` (above headline)
