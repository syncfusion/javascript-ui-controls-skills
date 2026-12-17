# Accessibility

## Table of Contents
- [Overview](#overview)
- [Compliance Summary](#compliance-summary)
- [WAI-ARIA Attributes](#wai-aria-attributes)
- [Keyboard Interaction](#keyboard-interaction)
- [Labels and Accessible Names](#labels-and-accessible-names)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Summary](#summary)

This guide covers the accessibility of the AI AssistView: the standards it follows, the ARIA roles and attributes it sets, and the keyboard behavior.

---

## Overview

The AI AssistView follows the accessibility guidelines of WCAG 2.2 and Section 508, and uses WAI-ARIA roles. Its accessibility is checked in automated tests with accessibility-checker and axe-core.

---

## Compliance Summary

The product documentation states that the component supports the following. These claims are not checked by the source code; they come from the product documentation.

| Criterion | Status |
|---|---|
| WCAG 2.2 | Supported |
| Section 508 | Supported |
| Screen reader | Supported |
| Right-to-left | Supported |
| Color contrast | Supported |
| Mobile devices | Supported |
| Keyboard navigation | Supported |
| Accessibility checker and axe-core validation | Supported |

---

## WAI-ARIA Attributes

The source sets these attributes on the elements listed.

| Attribute | Element | Purpose |
|---|---|---|
| `role="toolbar"` | Response and user action bars, and the zoom control | Groups the action buttons of a message. |
| `role="button"` | File cards | Marks a file card as an activatable element. |
| `role="textbox"` with `aria-multiline="true"` | Prompt input (composer) | Marks the prompt as a multi-line text input. |
| `aria-label` | Launcher, dialog, toolbars, composer and action buttons | Gives each control an accessible name. |
| `aria-disabled` | Edit button of a user message while the assistant is busy; the "Allow all" button of a destructive approval | Shows that the control cannot be used. |
| `aria-expanded` | Modal launcher | Shows whether the modal is open. |
| `role="dialog"` with `aria-modal="true"` | Modal view | Marks the modal as a dialog. |
| `role="tablist"` | File preview Code and Preview tabs | Groups the tabs of a file preview. |
| `role="radiogroup"` | Rewind scope list | Groups the rewind options. |

---

## Keyboard Interaction

| Key | Action |
|---|---|
| <kbd>Enter</kbd> | Activates the focused item. |
| <kbd>Tab</kbd> / <kbd>Shift + Tab</kbd> | Moves focus forward or backward through interactive elements. |
| <kbd>Home</kbd> | Moves focus to the first item of a menu. |
| <kbd>End</kbd> | Moves focus to the last item of a menu. |
| <kbd>Arrow Down</kbd> / <kbd>Arrow Up</kbd> | Moves through the items of a menu. |
| <kbd>Arrow Left</kbd> / <kbd>Arrow Right</kbd> | Moves through the options of a radio group (for example the rewind scope) and switches the Code and Preview tabs of a file preview. |

The product documentation also lists Left Arrow, Right Arrow, Home and End for toolbars. The source confirms Home and End for menus, and arrow keys for radio groups. It does not confirm toolbar arrow navigation, so do not depend on it without testing.

---

## Labels and Accessible Names

Set the accessible name of the component with the properties that the component uses for labels.

- The modal launcher has the label "open" from the localized strings.
- The modal dialog takes its label from `assistantName`.
- Custom views take their label from the view name, or a localized "untitled" name when the name is empty.

Keep `assistantName` short and descriptive, because it is read by screen readers.

---

## Edge Cases and Restrictions

- The compliance table is taken from the product documentation and is not checked by the source.
- Arrow-key navigation of toolbars is not confirmed in the source.
- Custom templates you supply decide their own ARIA attributes. The component does not add roles to content you render.

---

## Best Practices

- Give each custom control a label through `aria-label` in its template.
- Test with a screen reader and the keyboard after you change templates.
- Keep the prompt placeholder short and descriptive.
- Use the accessibility checker and axe-core in your automated tests.

---

## Summary

**Key Concepts:**
- The component sets ARIA roles and labels on toolbars, the prompt input, file cards and dialogs
- Enter, Tab, Shift + Tab, Home, End and the arrow keys are used in menus and groups
- Compliance claims come from the product documentation; arrow keys in toolbars are not confirmed in source
