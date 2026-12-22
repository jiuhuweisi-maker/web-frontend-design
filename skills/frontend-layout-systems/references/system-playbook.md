# System playbook: layout and spacing

Use these as distinct design vocabularies, not as a merged universal standard. The source pages may change; verify current values before claiming exact compliance.

## Shared principles distilled from all six

- Establish hierarchy and relationships before choosing measurements. Proximity, alignment, repetition, and whitespace communicate grouping and priority.
- Make the layout responsive to the actual available space and content. Reflow or reorganize rather than merely shrinking everything.
- Use a spacing scale consistently, but do not let the scale override readability, touchability, or visual balance.
- Apply grids to major containers; use local spacing tokens inside components.
- Prefer existing project tokens and conventions when implementing a named system in a different stack.

## Apple Human Interface Guidelines

Official: https://developer.apple.com/design/human-interface-guidelines/layout/

- Lead with the most important content in reading order; align related content and use progressive disclosure when a screen is crowded.
- Adapt to available window size and size class rather than assuming device type or portrait/landscape predicts usable space.
- Respect safe areas, system guides, Dynamic Type/text enlargement, and localization including RTL and longer strings.
- Preview the smallest and largest layouts, orientations, window states, and text sizes. Platform-specific UI should remain familiar.
- Apple HIG is platform guidance, not a generic web spacing-token table.

## Material Design 3

Official adaptive layout: https://m3.material.io/foundations/layout/layout-overview/adaptive-design
Official grids and spacing: https://m3.material.io/foundations/layout/grids-spacing/spacing
Official breakpoints: https://m3.material.io/foundations/layout/breakpoints

- Distinguish responsive behavior from adaptive structure: a layout may resize, reflow, show/hide panes, or change presentation as space and input context change.
- Consider mobile, desktop, split-screen/foldables, touch, pointer, and keyboard input where relevant.
- Use spacing to group related content, create rhythm, and focus attention; allow density to adapt to breakpoint and user context.
- Use Material's own breakpoint guidance when implementing Material; do not infer its exact breakpoint values from another system.

## Microsoft Fluent 2

Official: https://fluent2.microsoft.design/layout/

- The global ramp uses a 4px base, while including 2px, 6px, and 10px exceptions for alignment and icon padding. Do not force every value to a multiple of four.
- Use repeated patterns to create perceived relationships; vary spacing when needed to distinguish groups or hierarchy.
- Adjust spacing and layout for responsive contexts; account for platform measurement units and touch targets.
- If using Fluent components/tokens, follow the token names and platform-specific units provided by Fluent rather than hard-coding a parallel scale.

## IBM Carbon

Official spacing: https://www.carbondesignsystem.com/building-blocks/foundations/spacing/overview
Official 2x grid: https://www.carbondesignsystem.com/building-blocks/foundations/2x-grid/guidelines

- Carbon spacing tokens include 2, 4, 8, 12, 16, 24, 32, 40, 48, 64, 80, 96, and 160px. Prefer `$spacing-*` tokens in Carbon implementations; the scale is intentionally more detailed than a strict 8px grid.
- Carbon distinguishes component-level spacing from layout spacing and provides stack/layout utilities so parent containers can own gaps.
- Carbon grid configurations are system-specific (for example, 16-column wide-gutter defaults in one mode); verify the selected breakpoint and grid mode before copying exact values.
- The scale is not automatically responsive; changing to another token at a breakpoint is appropriate when the composition requires it.

## Atlassian Design System

Official spacing: https://atlassian.design/foundations/spacing
Official grid: https://atlassian.design/foundations/grid/

- Spacing is built on an 8px base token (`space.100`), with smaller and intermediate tokens such as 2, 4, 6, 12, 16, 20, 24px and larger steps through 80px. Use named tokens rather than raw values in Atlassian implementations.
- The main content grid uses 12 columns; align top-level content containers, not every small button or icon.
- Choose fixed-wide for structured content, fixed-narrow for long reading, and fluid only when content genuinely benefits from more horizontal room.
- Its breakpoints are viewport-based; always include mobile and test additional widths.

## Ant Design

Official layout: https://ant.design/docs/spec/layout/?locale=en-US
Official Grid component: https://ant.design/components/grid/

- Ant Design design guidance uses an 8px grid unit and a 24-grid layout architecture. In code, `Row` and `Col` express spans from 1–24; a row's spans exceeding 24 wrap as documented.
- Treat the familiar 1440px board / 1168px content illustration as an example, not a universal required canvas.
- Define which regions are fixed and fluid, use consistent gutters, and plan responsive behavior explicitly.
- Ant Design's 24-column grid is not the same as Atlassian's 12-column or Carbon's grid modes; do not mix their column math implicitly.
