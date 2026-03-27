[Home](Home) > [Features](Features) > Hand Footer Buttons

# Hand Footer Buttons

**Shipped:** 2026-03-27
**PR:** [#59](https://github.com/bh679/carkedit-online/pull/59)

## Overview

All action buttons that appear in the bottom/hand area of the screen now render inside a consistent `.hand__footer` subsection of the hand component. They share a unified white background, position, and spacing — visually part of the hand UI panel rather than floating separately on the dark game screen.

## Problem

Three different patterns were used for hand-area buttons:

| Pattern | Where used |
|---|---|
| Manual `<div class="hand"><div class="phase1__hand-actions">` | Phase 1: Flip Card, Done Dying |
| Raw `footer` prop passed to `renderHand()` | Phase 2/3: Redraw Hand |
| Separate `.phase-actions` div outside the hand | Phase 2/3: Start Round, Reveal Cards, Start Pitching, Done Pitching |

## Solution

All buttons now pass through `renderHand(cards, { footer: buttonHtml })`. The component wraps the footer in `<div class="hand__footer">`, which provides consistent padding and positioning inside the white hand panel.

The `renderHand()` function was extended to:
- Render footer-only (no card fan) when `cards` is empty but `footer` is provided
- Support `footer` alongside the `livingDeadMessage` path

## Buttons Unified

| Button | Screen/State |
|---|---|
| Flip Card | Phase 1 — unrevealed |
| Done Dying | Phase 1 — revealed |
| Start Round | Phase 2/3 — living-dead |
| Reveal Cards | Phase 2/3 — all-submitted |
| Start Pitching | Phase 2/3 — revealed |
| Done Pitching | Phase 2/3 — pitching |
| Redraw Hand | Phase 2/3 — selecting |

## Implementation

| File | Change |
|---|---|
| `js/components/hand.js` | Wrap `footer` in `.hand__footer`; support footer-only and livingDead+footer renders |
| `css/components/hand.css` | Add `.hand__footer` (padding, full-width btn); remove `.hand__redraw-btn` one-off rule |
| `js/screens/phase1.js` | Use `renderHand([], { footer })` instead of manual hand div |
| `js/screens/phase2-3.js` | Move Start Round, Reveal Cards, Start Pitching, Done Pitching from `.phase-actions` into `renderHand` footer |
| `css/screens/phase.css` | Remove `.phase-actions` and `.phase1__hand-actions` rules |
