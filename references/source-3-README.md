# Recollia App UI Kit

This kit is a runnable browser example for building Recollia product screens from the packaged design system. It loads `../../colors_and_type.css`, then composes modular React/Babel components under `components/`.

## Structure

- `index.html`: browser entry. Loads React, ReactDOM, Babel, `../../colors_and_type.css`, the component files, and renders `App`.
- `components/App.jsx`: app shell composition and sample data.
- `components/Sidebar.jsx`: source-backed grouped navigation modeled on `RedesignAppSidebar.vue`.
- `components/SourceRail.jsx`: source intake and library rail for articles, videos, books, and conversations.
- `components/AssistantsList.jsx`: conversation-analysis mode rail for extracting vocabulary, idioms, grammar, and review items.
- `components/ChatArea.jsx`: conversation workspace for transcript/source analysis.
- `components/MessageBubble.jsx`: source/comment message unit for learner prompts and Recollia analysis notes.
- `components/InputBar.jsx`: capture/composer input for conversation or transcript analysis.
- `components/LearningWorkspace.jsx`: main workspace for due review and vocabulary context.
- `components/ReviewCard.jsx`: FSRS-style review decision card with natural intervals.
- `components/CaptureComposer.jsx`: analyze/capture composer for text, transcript, or article input.
- `components/VocabularyItem.jsx`: vocabulary row with CEFR badge, source type, and next review interval.

## Usage Workflow

1. Open `ui_kits/app/index.html` in the Open Design preview or a browser.
2. Use `colors_and_type.css` tokens for all additional styling.
3. Copy component structure into future Recollia mockups when the task needs an app shell, capture surface, review queue, vocabulary list, source rail, or CEFR metadata.
4. Inspect `source_examples/web/src/components/layout/` before changing shell/navigation behavior.
5. Keep copy adult and specific. Use natural intervals such as "in 2 days"; do not add XP, streaks, or reward language.

## Design Notes

- Desktop shell uses a grouped left sidebar, sticky topbar, and warm paper content canvas.
- Mobile should collapse to bottom navigation and a More sheet; this kit focuses on the desktop surface while preserving responsive stacking.
- CEFR and review grade colors are domain states, not decoration.
- Shadows are warm-tinted through token variables.
- Motion should stay at 180-300ms ease-out.

## Source Basis

- `source_examples/web/src/components/layout/RedesignAppShell.vue`
- `source_examples/web/src/components/layout/RedesignAppSidebar.vue`
- `source_examples/web/src/components/layout/RedesignAppHeader.vue`
- `source_examples/web/src/components/layout/RedesignAppMobileNav.vue`
- `source_examples/web/src/components/home/ReviewNudgeCard.vue`
- `source_examples/web/src/components/settings/CefrLevelSelector.vue`
- `source_examples/design-export/js/review-app.jsx`
- `source_examples/design-export/js/analyze-app.jsx`
