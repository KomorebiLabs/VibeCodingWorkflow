---
name: frontend-ui-engineering
description: Use when building or changing a production-facing web interface, component, layout, or accessibility behavior.
---

# Frontend UI Engineering

Build interfaces that are usable, responsive, accessible, and consistent with the product rather than merely visually impressive.

## Workflow

1. Inspect existing routes, components, design tokens, state patterns, and responsive conventions.
2. Define component boundaries and states: loading, empty, error, success, disabled, and responsive variants.
3. Implement semantic structure, keyboard access, visible focus, readable contrast, and sensible labels.
4. Use the existing design system before inventing new patterns.
5. Verify the real runtime at relevant viewport sizes and interaction states.

## Rules

- Keep state close to the component that owns it unless shared ownership is real.
- Prefer composition and focused components over configuration-heavy abstractions.
- Separate data fetching from presentation where the project convention supports it.
- Do not hide errors or sacrifice accessibility for visual polish.
- Avoid arbitrary gradients, excessive cards, decorative motion, and inconsistent spacing.
- Use `browser-testing-with-devtools` when source inspection cannot prove runtime behavior.

## Workflow Handoff

Report affected components, supported states and viewports, accessibility considerations, runtime evidence, and known limitations.
