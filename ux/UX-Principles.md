# UX Principles

## Overview

This document defines general user experience principles and standards that apply across all Load!64 screens and interfaces.

---

## Date and Time Display

All timestamps must be displayed in the user's local timezone as determined by the operating system.

- Dates should use a concise format appropriate for the locale (e.g., "12 Feb 2026" or "Feb 12, 2026").
- Times should include hours and minutes in 24-hour or 12-hour format based on system locale preferences.
- ISO 8601 UTC timestamps are stored internally but never shown to the user.

---

## Controller-First Design

Load!64 is designed for controller-first interaction.

- No mouse cursor is displayed in the main UI.
- All navigation and actions must be accessible via controller.
- Focus states must be clear and unambiguous.
- Only one focus region is active at any time per screen.

---

## Error and Status Messaging

- Error messages should be clear, actionable, and displayed in a consistent location.
- Blocking errors take priority over non-blocking warnings.
- Status information should be informative but never cluttering.
- Errors should suggest remediation paths where possible (e.g., "Use Manage to repair this game").

---

## Visual Hierarchy

- Primary actions should be immediately obvious.
- Secondary information should be available without cluttering the main interface.
- Preview images and metadata should support decision-making without requiring interaction.

---

## Navigation Consistency

- Back/Escape always returns to the previous screen or closes the current sub-view.
- Confirmation actions use A/Select consistently.
- Directional navigation (Up/Down/Left/Right) should behave predictably within each screen context.

---

## Performance and Responsiveness

- UI must remain responsive during background operations.
- Loading states should be communicated clearly.
- Screen transitions should be smooth and purposeful.
