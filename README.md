# Flutter Design Plugin

Generates distinctive, production-grade Flutter interfaces that avoid the generic, default-Material "AI slop" look. The Dart/Flutter counterpart to Anthropic's [`frontend-design`](https://github.com/anthropics/claude-code) skill.

## What It Does

Claude automatically uses this skill for Flutter UI work. It produces production-ready Dart with:

- A committed, bold aesthetic direction (not the default Material template)
- Distinctive typography via `TextTheme` + `google_fonts`/bundled fonts
- Cohesive `ColorScheme` + `ThemeExtension` palettes, with a real dark theme
- High-impact, orchestrated animation (implicit + explicit, staggered reveals, `Hero`)
- Atmospheric backgrounds — gradients, `CustomPainter`, `ShaderMask`, `BackdropFilter`
- Correct Flutter craft: disposed controllers, full loading/empty/error states, accessibility

It also respects an existing design system when one is present (shared theme, tokens, component library) instead of overriding it.

## Usage

```
"Build a Flutter dashboard for a cycling-stats app"
"Design a settings screen with a striking dark theme"
"Create an onboarding flow with staggered entrance animations"
```

Claude picks a clear aesthetic direction and implements production Dart with meticulous attention to detail.

## Install

This repository is itself a Claude Code marketplace.

```
/plugin marketplace add <git-url-or-local-path>/flutter-design
/plugin install flutter-design@flutter-design
```

Or drop the `skills/flutter-design/` directory into any project's `.claude/skills/` for a project-local copy.

## Layout

```
flutter-design/
├── .claude-plugin/
│   ├── plugin.json        # plugin manifest
│   └── marketplace.json   # makes this repo an installable marketplace
├── skills/
│   └── flutter-design/
│       └── SKILL.md        # the skill itself
├── LICENSE                 # Apache-2.0
└── README.md
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
