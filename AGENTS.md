# Prompt Builder Agent Guide

## Architecture
- **Monolith**: Main UI and logic are in `index.html` (~3500+ lines). 
- **Script/Styles**: `script.js` and `styles.css` are placeholders and NOT used for the main application logic.

## Template System
- **Category Filtering**: Templates in the `TEMPLATES` array must have a `category` property matching the selected `categorySelect.value`.
- **Carousel**: If no templates match a category, the entire `#template-section` is hidden via `renderTemplates(category)`.
- **Adaptive UI**: Additional inputs/options are category-specific and handled via `.adaptive-panel` in HTML and `updateAdaptivePanel()` in JS.

## Language Conventions
- **UI/User Content**: Indonesian (`id`).
- **AI Instructions**: Roles, tasks, and generated prompt templates are in English to ensure better AI performance.

## Operational Notes
- **Verification**: No build system or package manager. Test changes by validating JS syntax with `node --check` or manual browser testing.
- **Persistence**: Drafts and history use `localStorage` (`prompt_builder_draft`, `prompt_builder_history`).
- **Translations**: Uses a server-side endpoint if `TRANSLATE_ENDPOINT` is configured, otherwise falls back to asking the target AI to translate.
