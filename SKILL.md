# Recollia Design System Workspace

This workspace packages Recollia's source-backed design system for reuse in future Open Design projects. It includes canonical rules, reusable CSS tokens, preserved source assets, focused preview cards, source examples, and an applied app UI kit.

## Product Overview

Recollia is a vocabulary learning platform for processing English content, extracting vocabulary, and reviewing it with spaced repetition. The repository README describes the product as: "process English content -> extract vocabulary -> spaced repetition review." The captured source structure includes:

- `web/`: Vue 3 + TypeScript + Vite single-page app.
- `backend/`: Kotlin/Ktor API server.
- `mobile/`: Expo iOS app folder.
- `shared/`: protocol constants.
- `docs/specs/`: shared specifications.

Primary product surfaces evidenced by the source and uploaded design export include analyzing content, vocabulary/library management, review dashboard/session/settings, conversations, books, videos, library insights, grammar/patterns/learnings, coach flows, pricing, billing, and settings.

## Product Context

Recollia turns articles, books, transcripts, and videos into vocabulary that can be kept and reviewed. The design language is warm editorial software: cream paper surfaces, terracotta amber accent, Source Serif/Literata editorial type moments, Inter-based app chrome, JetBrains Mono metadata, CEFR language bands, FSRS review grade colors, and natural time intervals.

The product should feel adult and focused. Avoid gamification: no streaks, coins, XP, confetti, mascot language, or bouncy motion.

## Source References

- GitHub repository: `https://github.com/erolaksoy/recollia-new`
- Linked local folder: `/Users/erolaksoy/projects/recollia-new`
- GitHub evidence note: `context/github/erolaksoy-recollia-new.md`
- Local evidence note: `context/local-code/recollia-new.md`
- Uploaded design export: `context/design-export/Recollia-Web-New/`
- Provenance: `provenance.md`

## Package Contents

- `DESIGN.md`: canonical design-system rules.
- `colors_and_type.css`: reusable tokens, type stacks, utility classes, and component primitives.
- `SKILL.md`: agent-usable skill entry for future design generation.
- `README.md`: this package guide.
- `provenance.md`: intake commands, source evidence, and preserved asset notes.
- `assets/icons/`: preserved favicon and PWA icons for convenient use.
- `assets/reference/`: preserved uploaded design screenshots.
- `build/web-public/icons/`: source runtime PWA icons copied byte-for-byte from `web/public/icons`.
- `context/`: source intake evidence and uploaded design export snapshots.
- `source_examples/`: high-signal source-backed Vue and JSX examples.
- `preview/`: focused HTML review cards for the Design System tab.
- `ui_kits/app/`: runnable applied interface kit.

## Preview Manifest

Keep this list synchronized with actual `preview/*.html` files.

- `preview/colors-primary.html`: inspect the core light palette, semantic colors, CEFR ramp, and review grade colors from `colors_and_type.css` and source token snapshots.
- `preview/colors-theme-light.html`: inspect a light-theme Recollia app panel using paper surfaces, elevated cards, accent action, and CEFR metadata.
- `preview/colors-theme-dark.html`: inspect the dark warm-brown inversion and check contrast, accent, and review states.
- `preview/typography-specimens.html`: inspect display, title, body, label, mono numerics, and editorial serif usage.
- `preview/spacing-tokens.html`: inspect spacing scale and density rules for app rows, panels, and frame padding.
- `preview/spacing-radius.html`: inspect source-backed radii for inputs, cards, pills, and large editorial panels.
- `preview/spacing-shadows.html`: inspect warm-tinted shadows and focus rings. These demonstrate the no-gray-shadow rule.
- `preview/components-buttons.html`: inspect primary, secondary, ghost, icon, review-grade, and CEFR button/badge states.
- `preview/components-inputs.html`: inspect search field, capture composer, segmented theme toggle, CEFR selector, and metadata chips.
- `preview/brand-assets.html`: inspect preserved real assets from `assets/icons/`, `assets/reference/`, and `build/web-public/icons/`.
- `preview/app-shell.html`: inspect a focused source-backed shell card modeling `RedesignAppShell.vue`, `RedesignAppSidebar.vue`, `RedesignAppHeader.vue`, and `RedesignAppMobileNav.vue`.

## Reuse Workflow

1. Read `DESIGN.md` for product posture, components, layout, voice, and anti-patterns.
2. Load `colors_and_type.css` into the artifact before writing custom CSS.
3. Inspect the focused `preview/*.html` cards for token and component behavior.
4. Use `assets/` and `build/` for real Recollia assets. Do not redraw icons that are already preserved.
5. Inspect `source_examples/` when a generated artifact needs to match source implementation patterns.
6. Start from `ui_kits/app/` when creating Recollia app screens or prototypes.
7. Keep generated copy adult, source-specific, and vocabulary-learning focused.

## UI Kit

`ui_kits/app/` is a browser-runnable React/Babel kit that loads `../../colors_and_type.css` and composes modular components:

- `App.jsx`
- `Sidebar.jsx`
- `SourceRail.jsx`
- `AssistantsList.jsx`
- `ChatArea.jsx`
- `MessageBubble.jsx`
- `InputBar.jsx`
- `LearningWorkspace.jsx`
- `ReviewCard.jsx`
- `CaptureComposer.jsx`
- `VocabularyItem.jsx`

The kit models Recollia's source-backed app shell, grouped navigation, source intake, vocabulary details, review queue, CEFR badges, and capture/analyze flow.

## Source Examples

High-signal source-backed examples are preserved outside `context/` so future agents can inspect patterns without digging into intake snapshots:

- `source_examples/web/src/styles/tokens.css`
- `source_examples/web/src/components/layout/RedesignAppShell.vue`
- `source_examples/web/src/components/layout/RedesignAppSidebar.vue`
- `source_examples/web/src/components/layout/RedesignAppHeader.vue`
- `source_examples/web/src/components/layout/RedesignAppMobileNav.vue`
- `source_examples/web/src/components/home/OnboardingBanner.vue`
- `source_examples/web/src/components/home/ReviewNudgeCard.vue`
- `source_examples/web/src/components/settings/CategoryCard.vue`
- `source_examples/web/src/components/settings/CefrLevelSelector.vue`
- `source_examples/web/src/components/settings/ThemeToggle.vue`
- `source_examples/web/src/utils/itemTypeBadge.ts`
- `source_examples/design-export/js/analyze-app.jsx`
- `source_examples/design-export/js/conversation-detail-app.jsx`
- `source_examples/design-export/js/review-app.jsx`

## Review Notes

- The Design System tab should use the files under `preview/`.
- `DESIGN.md` is the canonical rule document.
- `colors_and_type.css` is the canonical reusable token file.
- Runtime icons are preserved under both `assets/icons/` and `build/web-public/icons/`.
- No local font files were captured, so the package binds source-backed font stacks only.

## Provenance

Formalized by Open Design from candidate f72970c0-5f89-431a-be9e-e51f59938120.
