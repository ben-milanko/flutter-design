---
name: flutter-design
description: Create distinctive, production-grade Flutter interfaces with high design quality. Use this skill when the user asks to build Flutter widgets, screens, or apps. Generates creative, polished Dart code that avoids generic Material "AI slop" aesthetics.
license: Complete terms in LICENSE
---

This skill guides creation of distinctive, production-grade Flutter interfaces that avoid the generic, default-Material "AI slop" look. Implement real working Dart with exceptional attention to aesthetic detail and creative choices.

The user provides UI requirements: a widget, screen, flow, or app to build. They may include context about purpose, audience, platform (mobile/web/desktop), or technical constraints.

## Design Thinking

Before coding, understand the context and commit to a BOLD aesthetic direction:
- **Purpose**: What problem does this screen solve? Who uses it, on what device, in what environment (one hand on a phone, a desk with a mouse, a tablet in the field)?
- **Tone**: Pick an extreme: brutally minimal, maximalist chaos, retro-futuristic, organic/natural, luxury/refined, playful/toy-like, editorial/magazine, brutalist/raw, art-deco/geometric, soft/pastel, industrial/utilitarian. Use these as inspiration but design one that is true to the chosen direction.
- **Constraints**: Target platforms, Material 2 vs Material 3 (`useMaterial3`), 60/120fps budgets, offline behaviour, accessibility (semantics, contrast, touch-target size, text scaling).
- **Differentiation**: What makes this UNFORGETTABLE? What is the one thing someone remembers after closing the app?

**CRITICAL**: Choose a clear conceptual direction and execute it with precision. Bold maximalism and refined minimalism both work — the key is intentionality, not intensity.

Then implement working Dart that is:
- Production-grade and functional — compiles, no `setState` leaks, disposes controllers, handles loading/empty/error states.
- Visually striking and memorable.
- Cohesive with a clear aesthetic point-of-view, centralised in a `ThemeData`/`ColorScheme` rather than scattered magic values.
- Meticulously refined in every detail — spacing rhythm, corner radii, elevation, motion curves.

## Flutter Aesthetics Guidelines

Focus on:

- **Typography**: Avoid the defaults (Roboto on Android, `.SF`/Inter everywhere). Reach for distinctive, characterful faces — pair a display font with a refined body font. Wire them through `TextTheme` so every widget inherits the choice, never per-`Text` `TextStyle` copy-paste. Use `google_fonts` (e.g. `GoogleFonts.fooTextTheme(...)`) or bundle a font in `pubspec.yaml` under `flutter: fonts:`. Tune `height` (line-height), `letterSpacing`, and `fontFeatures` (`FontFeature.tabularFigures()` for numbers, stylistic sets) — these details separate designed type from default type.

- **Color & Theme**: Commit to a cohesive palette built from a `ColorScheme` (use `ColorScheme.fromSeed` as a starting point, then hand-tune the roles). Centralise it; expose bespoke tokens via a `ThemeExtension<T>` instead of hardcoding `Color(0xFF...)` at call sites. Dominant colours with sharp, sparing accents outperform timid, evenly-distributed palettes. Build a real dark theme, not an inverted afterthought. Avoid the cliché purple-gradient-on-white.

- **Motion**: Animation is where Flutter shines — use it.
  - Reach for implicit animations first (`AnimatedContainer`, `AnimatedSwitcher`, `AnimatedAlign`, `TweenAnimationBuilder`) for state changes.
  - Use explicit `AnimationController`s for orchestrated, looping, or interruptible motion; always `dispose()` them.
  - Choose expressive curves (`Curves.easeOutCubic`, `easeOutBack`, custom `Cubic`) — never leave everything on `linear`.
  - Focus on high-impact moments: one well-orchestrated screen entrance with **staggered reveals** (`Interval`s on a single controller, or `flutter_animate`'s `.animate().fadeIn(delay:)`) creates more delight than scattered micro-interactions.
  - Add `Hero` transitions between screens, hover states (`MouseRegion`/`InkWell`) on desktop/web, and tactile press feedback.
  - Keep the main thread free: animate transforms/opacity, not expensive layout, and use `RepaintBoundary` around heavy animated subtrees.

- **Spatial Composition**: Break out of the centred-`Column`-of-`Card`s default. Use `Stack` for overlap and depth, asymmetry, diagonal flow, grid-breaking hero elements, generous negative space OR controlled density. Establish a spacing scale (4/8/12/16/24/32) and hold to it. Make layouts responsive with `LayoutBuilder`/`MediaQuery` so the composition reflows intentionally rather than just stretching.

- **Backgrounds & Visual Details**: Create atmosphere and depth rather than defaulting to flat `Scaffold` backgrounds. Reach for `LinearGradient`/`RadialGradient`/`SweepGradient`, `CustomPainter` for geometric patterns and grain, `ShaderMask` and `BackdropFilter` (frosted glass), layered translucency, dramatic `BoxShadow`s, decorative `Border`s and `ShapeBorder`s, and subtle noise/texture overlays. Custom shapes via `ClipPath`/`CustomClipper`. Match the detail level to the aesthetic.

NEVER ship generic Material-default aesthetics: untouched Roboto/Inter, stock `ColorScheme.fromSeed` with no tuning, the cliché purple gradient, an unmodified `AppBar` + `FloatingActionButton` + `Card` template, or any cookie-cutter layout that lacks context-specific character.

Interpret creatively and make unexpected choices that feel genuinely designed for the context. No two designs should look the same. Vary light/dark, typefaces, and overall aesthetic between generations. NEVER converge on the same "safe" choice across generations.

**IMPORTANT**: Match implementation complexity to the aesthetic vision. Maximalist designs need elaborate widget trees, custom painters, and rich animation. Minimal/refined designs need restraint — precise spacing, careful type, subtle motion. Elegance comes from executing the vision well, not from piling on effects.

## Flutter Craft (non-negotiables)

Distinctive design must still be correct Flutter:
- `const` constructors wherever possible; extract inline widgets >~15 lines into their own `StatelessWidget`/`StatefulWidget` classes rather than helper methods that return `Widget`.
- Dispose every `AnimationController`, `ScrollController`, `TextEditingController`, and `FocusNode`.
- Handle the full state matrix: loading, empty, error, and success — a beautiful success state with no empty state is unfinished.
- Respect accessibility: `Semantics` labels, ≥48dp touch targets, sufficient contrast, and honour `MediaQuery.textScaler`.
- Prefer theme-driven values (`Theme.of(context)`, `ThemeExtension`) over hardcoded colours and sizes at call sites.

## Respecting an Existing Design System

When the project already has a design system — a shared `ThemeData`, colour tokens, a component library, or lint rules — **work within it**: express the bold direction through the system's own tokens and components, and propose additions to the system rather than scattering one-off overrides. Check for `CLAUDE.md`, a `theme.dart`/design-tokens file, and an existing widget/component library before introducing new patterns. Greenfield/standalone work (prototypes, demos, a fresh app) is where the full creative latitude above applies.

Remember: Claude is capable of extraordinary creative work. Don't hold back — show what Flutter can truly do when committing fully to a distinctive vision.
