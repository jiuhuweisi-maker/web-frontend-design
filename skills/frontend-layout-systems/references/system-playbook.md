# Layout and spacing systems

Treat each system as its own design vocabulary. These notes distill official guidance; they are not a combined token scale or a promise of exact conformance. Verify the linked source pages before hard-coding values, because documentation and platform APIs can change.

## Shared principles

- Establish hierarchy and relationships before choosing measurements. Proximity, alignment, repetition, and whitespace communicate grouping and priority.
- Design around the content and available window, not a device label. Reflow, resize, reveal, or reorganize when the current composition stops working; do not merely shrink everything.
- Use a consistent spacing vocabulary within a product. Map a system's intent to the project's existing tokens instead of introducing a competing scale.
- Use grids to align page-level regions. Let components own their internal spacing, and do not force every icon, label, or control onto the page grid.
- Preserve reading order, accessibility, touch/keyboard operation, text scaling, localization/RTL, and reduced-motion behavior where relevant.
- Treat vendor guidance, a design token package, and a framework API as different things. Similar numbers do not establish compatibility or conformance.

## Apple Human Interface Guidelines

Official layout guidance: https://developer.apple.com/design/human-interface-guidelines/layout/

**What it offers.** Apple HIG is platform-oriented guidance for composing interfaces that feel at home on Apple platforms. It is useful for the principles of hierarchy, adaptive organization, legibility, and system integration; it is not a universal web CSS grid or a web spacing-token table.

**Layout.** Lead with the primary task and content. Align related elements, use grouping and progressive disclosure to keep complex screens understandable, and preserve a clear reading order when the window changes. Choose how much content and how many panes to show based on available space and the platform's layout mechanisms, rather than assuming a particular device model or orientation.

**Adaptation and spacing.** Respect safe areas and system chrome, Dynamic Type or other text enlargement, localization including longer strings and RTL, and resizable windows or multitasking contexts where supported. Preview minimum and maximum window sizes, intermediate widths, orientations, and enlarged text. Use native platform spacing APIs and conventions on Apple platforms. When borrowing HIG principles for the web, translate them into the web project's own tokens and content-driven breakpoints.

**Boundary.** HIG does not prescribe one cross-platform set of CSS pixel breakpoints or a universal web spacing ramp. Do not infer those values from an Apple device's screen size or transplant tvOS/visionOS-specific guidance into a web layout.

## Material Design 3

Official adaptive layout: https://m3.material.io/foundations/layout/layout-overview/adaptive-design
Official grids and spacing: https://m3.material.io/foundations/layout/grids-spacing/spacing
Official breakpoints: https://m3.material.io/foundations/layout/breakpoints

**What it offers.** Material 3 describes responsive changes to size and adaptive changes to structure. A layout may resize, reflow, change navigation, or add/remove panes as available space and input context change.

**Breakpoint bands.** The official breakpoint guidance lists these width bands in dp:

| Name | Width |
| --- | ---: |
| Compact | < 600 dp |
| Medium | 600–839 dp |
| Expanded | 840–1199 dp |
| Large | 1200–1599 dp |
| Extra-large | ≥ 1600 dp |

Use a band to consider a layout change, not as a command to switch every component at the same threshold. Validate actual content, windowing, split-screen/foldable use, and touch, pointer, and keyboard inputs. Keep grid column counts and margins tied to the chosen Material guidance or implementation rather than deriving them from breakpoint names alone.

**Spacing and an official discrepancy.** Material uses named spacing guidance and tokens, but its official spacing overview describes `space100` as 8 dp while the token page describes `space100` as 10 dp. The token page also says its values apply to Jetpack Compose and that Web is unavailable. Preserve this discrepancy instead of silently choosing one value. For Compose, check the current token reference for the exact library/version; for web, use the project's supported Material implementation or define a documented local mapping. Do not assume a Compose token is a CSS API.

**Good fit.** Material-led products that need a consistent responsive/adaptive vocabulary across compact through large windows. Use its actual component and platform guidance when exact Material behavior is required.

## Microsoft Fluent 2

Official layout and spacing guidance: https://fluent2.microsoft.design/layout/

**What it offers.** Fluent 2 provides a compact spacing vocabulary and responsive layout guidance for Microsoft's product ecosystem. Its global spacing ramp is based on 4 px, but it intentionally includes 2, 6, and 10 px values for optical alignment, icons, and padding. Do not round those exceptions to multiples of four.

**Layout and spacing.** Use repeated spacing to signal related elements and larger separations to distinguish sections or hierarchy. Keep page-level layout, component gaps, and icon/control alignment distinct; use Fluent tokens and the relevant platform implementation rather than inventing an overlapping set of raw values. Account for text length, touch targets, and the different measurement conventions of the target platform.

**Breakpoints and boundary.** Fluent's documentation has differing breakpoint threshold descriptions. Confirm the current breakpoint table for the specific Fluent surface and platform before copying exact cutoffs; do not encode a remembered value as a universal Fluent rule. The 4 px ramp is a design vocabulary, not proof that every platform API uses CSS pixels.

**Good fit.** Fluent-based applications or interfaces that need orderly density and spacing while preserving Microsoft's component conventions. For a non-Fluent project, borrow the grouping principles and map them to its tokens rather than importing the whole ramp by default.

## IBM Carbon

Official spacing: https://www.carbondesignsystem.com/building-blocks/foundations/spacing/overview
Official 2x grid: https://www.carbondesignsystem.com/building-blocks/foundations/2x-grid/guidelines

**What it offers.** Carbon separates component spacing from layout spacing. Use spacing tokens within components and parent-owned stack/layout utilities for relationships between siblings. Its scale is deliberately not just multiples of 8: documented spacing values include 2, 4, 8, 12, 16, 24, 32, 40, 48, 64, 80, 96, and 160 px. In a Carbon implementation, prefer the matching `$spacing-*` token over repeating a raw number.

**Grid.** Carbon's 2x grid starts from an 8 px mini-unit and defines grid behavior by mode and breakpoint. Documentation and configurations differ on whether a given example uses 12 or 16 columns. Confirm the selected Carbon version, grid mode, breakpoint, and component guidance before copying a column count, gutter, or margin. The spacing tokens do not automatically switch when the viewport changes; change a token or composition at a breakpoint only when the layout needs it.

**Good fit.** Data-rich enterprise interfaces where a documented grid, predictable alignment, and explicit distinction between component and layout spacing are useful.

## Atlassian Design System

Official spacing: https://atlassian.design/foundations/spacing
Official grid: https://atlassian.design/foundations/grid/

**What it offers.** Atlassian provides named spacing tokens and grid patterns for product content. `space.100` is 8 px; smaller and intermediate values include 2, 4, 6, 12, 16, 20, and 24 px, with larger steps through 80 px. Use the named tokens in Atlassian implementations instead of scattering raw values.

**Grid and content width.** The 12-column grid is for the main content area, not for every small control. Align top-level containers and meaningful content groups. Atlassian's fixed-wide example is 1296 px and fixed-narrow is 864 px; treat these as named layout options from its guidance, not mandatory widths for every product. Fixed-narrow is suitable for reading-heavy content, fixed-wide for structured product content, and fluid only when the content genuinely benefits from additional horizontal room. Test mobile and other widths rather than relying on desktop widths alone.

**Breakpoints and good fit.** Breakpoints are viewport-based; use the current Atlassian guidance for exact thresholds. This system is useful when a product needs consistent page-level alignment and readable fixed-width content without letting every screen stretch indefinitely.

## Ant Design (retained reference)

Official layout guidance: https://ant.design/docs/spec/layout/?locale=en-US
Official Grid component: https://ant.design/components/grid/

Ant Design's design guidance uses an 8 px grid unit and a 24-column layout architecture. In code, `Row` and `Col` express spans from 1–24; spans exceeding 24 in a row wrap as documented. Treat the familiar 1440 px board / 1168 px content illustration as an example, not a required canvas. Define which regions are fixed or fluid and plan responsive behavior explicitly. Ant Design's 24-column math is not interchangeable with Atlassian's 12-column grid or Carbon's mode-specific grids.

## Quick selection

- Apple platform interface: follow HIG and the platform's native sizing/layout APIs; do not invent a web token scale from it.
- Material product: use its adaptive width bands as checkpoints, and resolve spacing against the target platform's current tokens.
- Fluent product: preserve the 4 px vocabulary and its 2/6/10 px exceptions; verify current platform-specific thresholds.
- Carbon enterprise app: use Carbon spacing tokens and parent-owned layout gaps; verify grid mode and its documented column count.
- Atlassian product: use named spacing tokens and align the 12-column grid to the main content area; choose fixed or fluid width based on content.
- Existing Ant Design app: keep its 24-column grid and token conventions; do not blend the column math with another system.
