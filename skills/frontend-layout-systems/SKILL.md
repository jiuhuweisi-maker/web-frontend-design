---
name: frontend-layout-systems
description: Apply coherent, responsive frontend layout and spacing rules distilled from Apple HIG, Material Design 3, Fluent 2, IBM Carbon, Atlassian Design, and Ant Design. Use when designing or implementing page structure, grids, responsive behavior, spacing tokens, or adapting an existing design system.
---

# Frontend Layout Systems

Use this skill to make layout decisions that are consistent, responsive, and grounded in the existing project—not to blindly copy a named vendor's numbers.

## Workflow

1. Inspect the project before changing it: identify the framework, existing design system, CSS/token conventions, component library, target devices, and content density. Preserve established conventions unless the user explicitly asks to change them.
2. If the user names a design system, use that system's official guidance as the source of truth. Read [the system playbook](references/system-playbook.md) for the relevant entry. If no system is named, select one coherent spacing/grid approach that fits the product; do not combine vendor scales ad hoc.
3. Define the content hierarchy first: primary task, supporting information, related groups, and secondary actions. Use order, alignment, proximity, and progressive disclosure to make that hierarchy legible.
4. Choose a page-level grid only for major content regions. Keep local component spacing on the project's tokens or a small, explicit spacing ramp. Avoid hard-coded one-off gaps when a token exists.
5. Design for available space, not device labels. Reflow, resize, reveal/hide, or change navigation presentation at content-driven breakpoints. Keep functionality and information relationships recognizable.
6. Implement with semantic structure and the project's existing primitives. Respect safe areas, text scaling, localization/RTL, keyboard/focus behavior, touch target sizing, and reduced-motion preferences as appropriate to the target platform.
7. Validate the smallest and largest target widths plus at least one intermediate width. Check clipping, overflow, long text, zoom/text enlargement, focus visibility, and content behind system chrome. Adjust only with a clear reason.

## Decision rules

- Prefer one source of truth for spacing and grid tokens. If adapting a system into a different project, map its intent to the project's tokens rather than introducing a second competing scale.
- Use spacing to express grouping: related items closer; separate sections farther apart. Keep repeated components rhythmically consistent, but allow optical corrections when alignment or visual weight requires them.
- Use columns for page-level containers and alignment, not to force every icon, label, and control onto a grid.
- Treat breakpoints as moments when the current composition stops working: text becomes cramped, controls lose usable size, or panes no longer fit. Do not choose breakpoints solely because a device is called a phone or tablet.
- Use a fixed max-width for reading-heavy content; use fluid width only when the content benefits from horizontal expansion (for example, a board or wide data view).
- Keep measurement units and system scopes distinct. Do not translate dp, platform layout units, CSS px, and design-token names as if they were automatically interchangeable.
- Record disagreements or platform limitations in official sources instead of smoothing them into a false universal rule. If exact conformance matters, verify the current documentation linked in the playbook.

## System-specific guidance

Read `references/system-playbook.md` when the user asks for Apple HIG, Material Design 3, Fluent 2, IBM Carbon, Atlassian Design, Ant Design, exact token values, or a side-by-side comparison. The reference differentiates the five primary systems and retains Ant Design as a separate existing entry; their scales and grid math are not interchangeable.
