# Sorting of Assets — V2

## Overview
Evolved version of the PowerPoint-like prototype. Key changes: sort bar moved inline above content, breadcrumb navigation supports deep folder nesting, and improved visual alignment with Figma design specs.

## Changes from V1

### Sort Bar (new)
- **Location**: Moved from the browse header toolbar into a standalone bar above folders/content
- **Design**: Rounded bar with #fafafa background, subtle shadow (matching Figma spec)
- **Label**: Displays current sort mode text (e.g. "Name A–Z", "Newest first") — 12px Open Sans semibold, #464646
- **Icon**: Dynamic sort icon button on the right, updates with current sort
- **Dropdown**: Same behavior as V1 — opens on click with checkmark on active option
- **Sort options renamed**: "Last modified: Newest/Oldest" → "Newest first" / "Oldest first"

### Breadcrumb Navigation (redesigned)
- **Same bar**: Breadcrumb and sort share a single action bar
- **When inside a folder**: Breadcrumb appears on the left, sort label hides (icon-only remains on right)
- **Depth indicator**:
  - 1 level deep: `← 📁 / Folder Name`
  - 2+ levels deep: `← 📁 /…/ Folder Name`
- **Back arrow** (←): Goes up one level
- **/…/ path**: Clickable, navigates straight to root
- **Font**: 12px Open Sans semibold, #464646

### Folder Structure (expanded)
- **Commercial (NEW)** folder now has 3 levels of nesting:
  - Level 1: EMEA, North America, APAC (region folders) + slides
  - Level 2 (EMEA): UK & Ireland, DACH, Nordics (country folders) + slides
  - Level 3: Slides only (e.g. "UK market entry plan", "DACH expansion strategy")
- Navigation uses a history stack — back button goes up one level, not to root

### Other Changes
- Removed Templafy, ChatGPT, and Claude branding from the interface
- Task pane title changed to "Content Library"
- Sort dropdown options use shorter labels

## Features (carried over from V1)

### Drag & Drop
- Slide cards draggable from right pane
- Drop on left slide panel with position indicator
- Drop on center canvas inserts after selected slide

### Asset Display
- Grid layout (2 columns) for slide cards
- Folder cards with #f1f1f1 background, #dfdfdf border, 6px radius, 64px height
- Search and sorting work at all folder levels

---

## Tech Stack
- Vanilla HTML/CSS/JS
- HTML5 Drag and Drop API
- No external dependencies
