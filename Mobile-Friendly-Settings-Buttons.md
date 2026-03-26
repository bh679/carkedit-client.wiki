[Home](Home) > [Features](Features) > Mobile-Friendly Settings Buttons

# Mobile-Friendly Settings Buttons

**Shipped:** 2026-03-26
**PR:** [#52](https://github.com/bh679/carkedit-online/pull/52)

## Overview

All buttons in the Settings area have been updated to meet mobile touch target minimums (44×44px), following Apple HIG and Material Design guidelines.

## Changes

| Button | Before | After |
|---|---|---|
| Stepper buttons (−/+) in Advanced Settings | 2.5rem wide, no height | 44×44px minimum |
| Phase header settings icon button | 32×32px | 44×44px |

## Implementation

| File | Change |
|---|---|
| `css/screens/lobby.css` | `.lobby__stepper-btn` — increased to `2.75rem` / `min 44px` square |
| `css/components/phase-header.css` | `.phase-header__settings-btn` — increased from `32px` to `44px` square |
