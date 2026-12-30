# MD3 Theming and Dynamic Color

Complete guide to creating, applying, and managing Material Design 3 themes.

## Theme Architecture

The same **semantic roles** (primary, onSurface, surface containers, etc.) appear on every platform:

| Platform | Theme surface |
|----------|----------------|
| **Jetpack Compose** | `MaterialTheme` or `MaterialExpressiveTheme` `(colorScheme, motionScheme, shapes, typography)` |
| **Flutter** | `ThemeData` + `ColorScheme` from `package:material_ui` |
| **Web** | CSS custom properties `--md-sys-*` on `:root` or a subtree |

**Web:** [Material Web is maintenance-only; M3 Expressive is not implemented on Web](https://m3.material.io/develop/web). Use `@material/web` + CSS knowing the stack is limited.

---

## Jetpack Compose Theming

Wrap the app in one theme. Use dynamic color on **Android 12+ (API 31+)** when the user or product wants it. Otherwise use `lightColorScheme` / `darkColorScheme` with your roles, or the Kotlin that [Material Theme Builder](https://material-foundation.github.io/material-theme-builder/) generates.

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

**`MaterialExpressiveTheme` or `MaterialTheme`?** Both are stable in `material3` 1.5.0 and take the same parameters. `MaterialExpressiveTheme` defaults to the expressive motion scheme and `expressiveLightColorScheme()`. That color default is light even in dark mode, so always pass a `colorScheme`. There is no `expressiveDarkColorScheme()`; the Compose docs pair it with `darkColorScheme()`. `MaterialTheme` keeps the standard motion scheme and the baseline colors. Neither one switches component styles: you opt in to those per component, for example with `shapes = ButtonDefaults.shapes()`.

For a brand theme, set every role. A role that you leave out keeps its baseline purple value:

```kotlin
val brandLight = lightColorScheme(
    primary = Color(0xFF2A5DA8),
    onPrimary = Color(0xFFFFFFFF),
    // … all other roles from Material Theme Builder
)
```

Migrating from `androidx.compose.material` (Material 2)? That library is deprecated. Move one screen at a time, but do not put Material 2 components inside a Material 3 theme. They read a different `MaterialTheme` and show the wrong colors.

---

## Flutter Theming

Flutter 3.50 deprecates `package:flutter/material.dart`. Material is now the package `material_ui`, with its own release cycle.

```bash
flutter pub add material_ui dynamic_color
dart fix --apply --code=migrate_design_widgets
```

If a dependency still uses the old library, wrap the app with `MaterialUiCompatibilityBridge` in `MaterialApp.builder` until that dependency moves. See the [migration guide](https://docs.flutter.dev/release/breaking-changes/material-ui-and-cupertino-ui).

Theme with dynamic color, a seed fallback, and Expressive buttons. It needs `dynamic_color` 2.0 or later, because 1.x returns the `ColorScheme` of the old library:

```dart
import 'package:dynamic_color/dynamic_color.dart';
import 'package:material_ui/material_ui.dart';

const seed = Color(0xFF6750A4);

ThemeData appTheme(ColorScheme scheme) => ThemeData(
  colorScheme: scheme, // useMaterial3 is true by default since Flutter 3.16
  // Material 3 Expressive is opt-in, one component theme at a time.
  filledButtonTheme: const FilledButtonThemeData(
    variant: StyleVariant.material3Expressive,
  ),
  iconButtonTheme: const IconButtonThemeData(
    variant: StyleVariant.material3Expressive,
  ),
);

class App extends StatelessWidget {
  const App({super.key, required this.home});

  final Widget home;

  @override
  Widget build(BuildContext context) => DynamicColorBuilder(
    builder: (light, dark) => MaterialApp(
      theme: appTheme(light ?? ColorScheme.fromSeed(seedColor: seed)),
      darkTheme: appTheme(
        dark ??
            ColorScheme.fromSeed(seedColor: seed, brightness: Brightness.dark),
      ),
      home: home,
    ),
  );
}
```

**Expressive in `material_ui` 1.14.0** is opt-in and still in development. `StyleVariant.material3Expressive` works for elevated, filled, tonal, outlined, text and icon buttons and for FABs. There is no expressive version yet of chips, text fields, menus, lists, navigation or toolbars.

---

## Web: Theme Builder and CSS

### 1. Choose a Seed Color
Start with a single hex color that represents your brand. The entire scheme generates from this seed.

### 2. Generate the Scheme
Use `@material/material-color-utilities` (0.4.0, with a bundler) to generate light and dark schemes. `SchemeContent` keeps the brand color. Use `SchemeTonalSpot` for the softer Android look.

```bash
npm install @material/material-color-utilities
```

```javascript
import {
  argbFromHex,
  hexFromArgb,
  SchemeContent,
  Hct,
} from '@material/material-color-utilities';

function generateTheme(seedHex, isDark = false, contrast = 0.0) {
  const hct = Hct.fromInt(argbFromHex(seedHex));
  const scheme = new SchemeContent(hct, isDark, contrast);

  return {
    // Primary
    '--md-sys-color-primary': hexFromArgb(scheme.primary),
    '--md-sys-color-on-primary': hexFromArgb(scheme.onPrimary),
    '--md-sys-color-primary-container': hexFromArgb(scheme.primaryContainer),
    '--md-sys-color-on-primary-container': hexFromArgb(scheme.onPrimaryContainer),
    // Secondary
    '--md-sys-color-secondary': hexFromArgb(scheme.secondary),
    '--md-sys-color-on-secondary': hexFromArgb(scheme.onSecondary),
    '--md-sys-color-secondary-container': hexFromArgb(scheme.secondaryContainer),
    '--md-sys-color-on-secondary-container': hexFromArgb(scheme.onSecondaryContainer),
    // Tertiary
    '--md-sys-color-tertiary': hexFromArgb(scheme.tertiary),
    '--md-sys-color-on-tertiary': hexFromArgb(scheme.onTertiary),
    '--md-sys-color-tertiary-container': hexFromArgb(scheme.tertiaryContainer),
    '--md-sys-color-on-tertiary-container': hexFromArgb(scheme.onTertiaryContainer),
    // Error
    '--md-sys-color-error': hexFromArgb(scheme.error),
    '--md-sys-color-on-error': hexFromArgb(scheme.onError),
    '--md-sys-color-error-container': hexFromArgb(scheme.errorContainer),
    '--md-sys-color-on-error-container': hexFromArgb(scheme.onErrorContainer),
    // Surface
    '--md-sys-color-surface': hexFromArgb(scheme.surface),
    '--md-sys-color-on-surface': hexFromArgb(scheme.onSurface),
    '--md-sys-color-on-surface-variant': hexFromArgb(scheme.onSurfaceVariant),
    '--md-sys-color-surface-container-lowest': hexFromArgb(scheme.surfaceContainerLowest),
    '--md-sys-color-surface-container-low': hexFromArgb(scheme.surfaceContainerLow),
    '--md-sys-color-surface-container': hexFromArgb(scheme.surfaceContainer),
    '--md-sys-color-surface-container-high': hexFromArgb(scheme.surfaceContainerHigh),
    '--md-sys-color-surface-container-highest': hexFromArgb(scheme.surfaceContainerHighest),
    '--md-sys-color-surface-dim': hexFromArgb(scheme.surfaceDim),
    '--md-sys-color-surface-bright': hexFromArgb(scheme.surfaceBright),
    // Outline
    '--md-sys-color-outline': hexFromArgb(scheme.outline),
    '--md-sys-color-outline-variant': hexFromArgb(scheme.outlineVariant),
    // Inverse
    '--md-sys-color-inverse-surface': hexFromArgb(scheme.inverseSurface),
    '--md-sys-color-inverse-on-surface': hexFromArgb(scheme.inverseOnSurface),
    '--md-sys-color-inverse-primary': hexFromArgb(scheme.inversePrimary),
  };
}
```

### 3. Apply the Theme

```javascript
function applyTheme(seedHex, isDark = false, contrast = 0.0) {
  const tokens = generateTheme(seedHex, isDark, contrast);
  const root = document.documentElement;
  for (const [prop, value] of Object.entries(tokens)) {
    root.style.setProperty(prop, value);
  }
}

// Apply light theme
applyTheme('#1A73E8');

// Apply dark theme
applyTheme('#1A73E8', true);

// Apply high contrast
applyTheme('#1A73E8', false, 1.0);
```

### 4. Export as CSS

```javascript
function exportAsCSS(seedHex) {
  const light = generateTheme(seedHex, false);
  const dark = generateTheme(seedHex, true);

  let css = ':root {\n';
  for (const [prop, value] of Object.entries(light)) {
    css += `  ${prop}: ${value};\n`;
  }
  css += '}\n\n';
  css += '@media (prefers-color-scheme: dark) {\n  :root {\n';
  for (const [prop, value] of Object.entries(dark)) {
    css += `    ${prop}: ${value};\n`;
  }
  css += '  }\n}\n';
  return css;
}
```

## Brand Color Integration

### Mapping Existing Brand Colors

If you have existing brand colors, map them to MD3 roles:

| Brand concept | MD3 role |
|--------------|----------|
| Primary brand color | Use as seed for `primary` palette |
| Secondary brand color | Override `secondary` or use as custom color |
| Accent color | Map to `tertiary` |
| Alert/danger color | Override `error` (or keep MD3 default) |
| Background | Generated from seed (don't hardcode) |

### Using a Brand Color as Seed

The simplest approach: use your primary brand color as the seed. The algorithm will generate harmonious secondary and tertiary colors automatically.

```javascript
// Your brand's primary blue
applyTheme('#1A73E8');
```

### Color Harmonization for Additional Brand Colors

If you need to integrate a specific brand color that wasn't generated from the seed:

```javascript
import { Blend, argbFromHex, hexFromArgb } from '@material/material-color-utilities';

// Your brand's orange accent color
const brandOrange = argbFromHex('#FF6D00');
// The generated primary color
const schemePrimary = argbFromHex('#1A73E8');

// Harmonize: shifts the hue slightly toward primary
const harmonizedOrange = hexFromArgb(Blend.harmonize(brandOrange, schemePrimary));
// Use harmonizedOrange as a custom color in your theme
```

## Dark Theme

### Automatic Generation

Dark theme is automatically generated from the same seed color. The tonal mapping simply shifts:
- Light theme uses lighter tones (80-100) for surfaces, darker tones (10-40) for accents
- Dark theme inverts: darker tones (4-22) for surfaces, lighter tones (80-90) for accents

### CSS Implementation

```css
/* Light theme (default) */
:root {
  --md-sys-color-primary: #6750A4;
  --md-sys-color-surface: #FEF7FF;
  /* ... all light tokens ... */
}

/* Dark theme via media query */
@media (prefers-color-scheme: dark) {
  :root {
    --md-sys-color-primary: #D0BCFF;
    --md-sys-color-surface: #141218;
    /* ... all dark tokens ... */
  }
}

/* Dark theme via class (for manual toggle) */
.dark-theme {
  --md-sys-color-primary: #D0BCFF;
  --md-sys-color-surface: #141218;
  /* ... all dark tokens ... */
}
```

### Runtime Theme Switching

```javascript
class ThemeManager {
  constructor(seedHex) {
    this.seedHex = seedHex;
    this.isDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
    this.contrast = 0.0; // standard

    // Listen for system theme changes
    window.matchMedia('(prefers-color-scheme: dark)').addEventListener('change', (e) => {
      this.isDark = e.matches;
      this.apply();
    });
  }

  apply() {
    const tokens = generateTheme(this.seedHex, this.isDark, this.contrast);
    const root = document.documentElement;
    for (const [prop, value] of Object.entries(tokens)) {
      root.style.setProperty(prop, value);
    }
    root.setAttribute('data-theme', this.isDark ? 'dark' : 'light');
  }

  toggleDark() {
    this.isDark = !this.isDark;
    this.apply();
  }

  setContrast(level) {
    // 0.0 = standard, 0.5 = medium, 1.0 = high
    this.contrast = level;
    this.apply();
  }

  setSeed(hex) {
    this.seedHex = hex;
    this.apply();
  }
}

// Usage
const theme = new ThemeManager('#6750A4');
theme.apply();

// Toggle dark mode
document.getElementById('theme-toggle').addEventListener('click', () => theme.toggleDark());
```

## High Contrast Themes

MD3 supports 3 contrast levels, adjustable via the `contrast` parameter:

| Level | Value | Effect |
|-------|-------|--------|
| Standard | 0.0 | Default tonal distance |
| Medium | 0.5 | Increased tonal distance, easier to read |
| High | 1.0 | Maximum tonal distance, highest legibility |

```javascript
// Standard contrast
const standard = new SchemeContent(hct, isDark, 0.0);

// Medium contrast
const medium = new SchemeContent(hct, isDark, 0.5);

// High contrast
const high = new SchemeContent(hct, isDark, 1.0);
```

Higher contrast increases the tonal distance between paired color roles (e.g., `primary` and `on-primary`), making text more legible without fundamentally changing the color feel.

## Component-Level Overrides (web)

Override individual **web** component appearance using component-specific CSS custom properties. **Compose** uses `TextFieldDefaults`, `ButtonDefaults`, `MaterialTheme`, etc.

```css
/* Override specific button colors */
md-filled-button {
  --md-filled-button-container-color: var(--md-sys-color-tertiary);
  --md-filled-button-label-text-color: var(--md-sys-color-on-tertiary);
}

/* Override text field shape (the expressive look; the default is extra-small) */
md-outlined-text-field {
  --md-outlined-text-field-container-shape: var(--md-sys-shape-corner-full);
}

/* Override FAB */
md-fab {
  --md-fab-container-color: var(--md-sys-color-tertiary-container);
  --md-fab-icon-color: var(--md-sys-color-on-tertiary-container);
}

/* Override switch colors */
md-switch {
  --md-switch-selected-track-color: var(--md-sys-color-primary);
  --md-switch-selected-handle-color: var(--md-sys-color-on-primary);
}
```

### Component Token Naming Pattern

Component tokens follow: `--md-{component}-{element}-{property}`

Examples:
- `--md-filled-button-container-color`
- `--md-filled-button-container-shape`
- `--md-filled-button-label-text-color`
- `--md-outlined-text-field-outline-color`
- `--md-outlined-text-field-focus-outline-color`
- `--md-fab-container-color`
- `--md-fab-container-shape`
- `--md-switch-selected-track-color`

## Dynamic Color from Content

Extract a color from an image and apply it as the theme:

```javascript
import {
  QuantizerCelebi,
  Score,
  argbFromRgb,
  hexFromArgb,
} from '@material/material-color-utilities';

async function themeFromImage(imageUrl) {
  const img = new Image();
  img.crossOrigin = 'anonymous';
  img.src = imageUrl;
  await img.decode();

  const canvas = document.createElement('canvas');
  canvas.width = img.width;
  canvas.height = img.height;
  const ctx = canvas.getContext('2d');
  ctx.drawImage(img, 0, 0);

  const imageData = ctx.getImageData(0, 0, canvas.width, canvas.height);
  const pixels = [];
  for (let i = 0; i < imageData.data.length; i += 4) {
    pixels.push(argbFromRgb(imageData.data[i], imageData.data[i+1], imageData.data[i+2]));
  }

  // Quantize and score to find best seed color
  const quantized = QuantizerCelebi.quantize(pixels, 128);
  const scored = Score.score(quantized);
  const seedColor = scored[0]; // Best color

  return hexFromArgb(seedColor);
}

// Usage
const seed = await themeFromImage('/album-cover.jpg');
applyTheme(seed);
```

## Scoped Themes

Apply different themes to different sections of the UI:

```css
/* Default theme */
:root {
  --md-sys-color-primary: #6750A4;
  /* ... */
}

/* Scoped theme for a section */
.premium-section {
  --md-sys-color-primary: #B69DF8;
  --md-sys-color-primary-container: #3F2D7A;
  /* Only override what changes */
}
```

```html
<main>
  <!-- Uses default theme -->
  <section class="regular">
    <md-filled-button>Standard</md-filled-button>
  </section>

  <!-- Uses premium theme -->
  <section class="premium-section">
    <md-filled-button>Premium</md-filled-button>
  </section>
</main>
```

CSS custom properties cascade, so child elements automatically inherit the closest ancestor's tokens.
