---
name: full-feature-sunset
description: Manual-only high-risk workflow for fully removing a deprecated feature. Use only when the user explicitly invokes `$full-feature-sunset` or directly asks to use the full-feature-sunset skill. Do not invoke implicitly for ordinary refactors, cleanups, compatibility work, or bug fixes.
metadata:
  short-description: Fully remove a deprecated feature
---

# Full Feature Sunset

Use this skill only when the user explicitly invokes it. This is a high-risk mode for completely replacing or retiring a legacy feature, not for ordinary refactoring, partial cleanup, or compatibility patches.

## Core Principles

When the user explicitly confirms that a feature is fully retired, assume continued compatibility is unnecessary and may be misleading.

- Do not retain the old UI, state, API calls, submission flow, or fallback display unless the user explicitly identifies a part that must remain.
- Do not preserve legacy behavior "just in case."
- Do not leave unused props, dummy callbacks, hidden legacy tags, unused styles, or comments that imply the old workflow still exists.
- Prefer one clear replacement workflow over parallel old and new implementations.
- Preserve code that still supports the replacement or essential page behavior, including shared layout, incremental loading on scroll, loading indicators, routing, data fetching, and navigation synchronization.

## Workflow

1. Identify the complete impact of the legacy feature before editing.

   Search for related names, API functions, state variables, CSS classes, UI text, tests, mocks, route parameters, model flags, and component props. Inspect parent components, child components, and the call chain, not only the file shown in the user's screenshot.

2. Separate obsolete feature logic from essential page behavior.

   Do not remove required infrastructure merely because the legacy feature used it. Scroll loading, navigation positioning, loading indicators, permissions, the replacement's save and dirty state, and shared rendering utilities may still belong to the current page.

3. Remove the obsolete feature end to end.

   Remove legacy imports, props, state, effects, callbacks, API calls, submit and cancel buttons, conditional branches, styles, tests, mocks, and comments. When a prop exists solely to carry legacy data, remove it from both its caller and receiver.

4. Make the replacement the only active workflow.

   The replacement must own display, editing, dirty state, save parameters, and refresh behavior. If the backend has already migrated or mapped legacy data to the new representation, do not model the legacy data again in the frontend.

5. Check for accidental compatibility remnants.

   Search the legacy feature's keywords again after editing. Remaining matches must belong to business concepts explicitly outside the retirement scope, rather than leftover implementation. Explain why any retained items remain necessary.

6. Perform validation appropriate to the risk.

   For UI changes, prioritize focused page checks: confirm the old UI is absent and verify that the replacement and essential page behavior remain usable.

## Decision Checklist

Before finishing, check:

- Are any legacy API calls or service imports still present?
- Are any React state, model state, refs, or memoized values still tied to the retired feature?
- Are any legacy tags, buttons, footers, dialogs, classes, or UI text still present?
- Are any props retained solely for legacy compatibility?
- Have required shared behaviors been preserved?
- Have you avoided compatibility placeholders that would mislead later reviewers?

## Communication

Explain which legacy feature paths were completely removed and which elements were intentionally retained. If a term resembles the retired feature but belongs to a different business concept, explain the distinction so the user can assess whether the removal is complete.
