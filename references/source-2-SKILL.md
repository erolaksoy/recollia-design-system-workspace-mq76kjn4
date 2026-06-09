---
name: recollia-design-system
description: Use when generating Recollia web, responsive app, vocabulary learning, review, analysis, library, or coach UI artifacts that should follow the Recollia source-backed design system.
user-invocable: true
---

# Recollia Design System

This Claude Design-style skill is grounded in source evidence and explains what is inside, source context, when to use this skill, how to use it, and design system highlights.

## What's inside

This skill package contains the source-backed Recollia design system:

- `README.md`: package guide, product context, preview manifest, reuse workflow.
- `DESIGN.md`: canonical visual, layout, component, motion, voice, and anti-pattern rules.
- `colors_and_type.css`: reusable CSS tokens and component primitives.
- `preview/`: focused review cards for colors, typography, spacing, radius, shadows, components, assets, and app shell.
- `assets/`: preserved favicon, PWA icons, and reference screenshots.
- `build/`: preserved runtime PWA icons from the source web public icon path.
- `fonts/`: optional folder; no source font binaries were captured in this package.
- `source_examples/`: selected Vue and JSX source examples.
- `ui_kits/app/`: runnable app UI kit composed from modular browser-loaded React components.
- `context/`: intake evidence from GitHub, local code, and the uploaded design export.

## Source context

Recollia is a vocabulary learning platform that processes English content, extracts vocabulary, and supports spaced repetition review. The source evidence was collected from:

- `https://github.com/erolaksoy/recollia-new`
- `/Users/erolaksoy/projects/recollia-new`
- `assets_Recollia-Web-New.zip`, extracted under `context/design-export/Recollia-Web-New/`

Key source-backed surfaces include analyze/capture, review dashboard and session, vocabulary/library, conversations, books, videos, grammar/patterns, coach flows, billing, settings, desktop app shell, and mobile navigation.

## When to use this skill

Use this skill when creating or reviewing:

- Recollia desktop web app screens, prototypes, interfaces, or artifacts.
- Responsive Recollia product mockups and production-oriented design builds.
- Vocabulary, CEFR, FSRS review, source analysis, library, conversation, or coach UI.
- Design-system previews or package documentation for Recollia.
- Future mobile/iOS-adjacent Recollia concepts that need the same visual language.

Do not use it for unrelated brands or generic language-learning products unless the user explicitly asks to borrow Recollia's visual system.

## How to use

1. Read `README.md` for product context and package structure.
2. Read `DESIGN.md` for canonical rules.
3. Load `colors_and_type.css` before writing artifact-specific CSS.
4. Inspect relevant `preview/*.html` cards for focused token and component behavior.
5. Use real files from `assets/` and `build/` when brand/icon assets are needed.
6. Inspect `source_examples/` before modeling source-backed app shell, navigation, review, CEFR, or capture patterns.
7. Start from `ui_kits/app/` for applied Recollia app screens.
8. Keep `README.md`, `DESIGN.md`, `SKILL.md`, preview manifests, and UI-kit docs synchronized when extending the package.

## Design System Highlights

- Color: warm cream paper canvas, white elevated surfaces, terracotta amber accent, warm dark mode, CEFR ramp, and grade colors.
- Typography: Inter/Literata/Source Serif/JetBrains-style stacks; serif for editorial reading moments, sans for UI, mono for labels and numerics.
- Spacing and radius: 4px-compatible spacing, 44px controls, 6/10/14/20/28px radius scale, and pill buttons.
- Shadows and layout: warm-tinted shadows only, grouped desktop sidebar, sticky topbar, dense app frame, mobile bottom navigation and More sheet.
- Components: pill buttons, sunken inputs, elevated cards, CEFR badges, grade buttons, review cards, source/capture modules, quiet progress states.
- Interaction: 180-300ms ease-out transitions, page-turn feel, reduced-motion support.
- Anti-patterns: no gamification, no streaks, no XP, no coins, no confetti, no mascot copy, no bounce, no spring, and no gray shadows.
