# React component and motion library guide

The entries below describe how to choose among the listed resources. Counts, versions, pricing, license labels, and commands change; verify the specific component page and current license before installing or shipping.

## AffectUI

Official: https://www.affectui.com/docs/introduction

- Best fit: AI-product interfaces, agent states, chat/tool traces, polished cards/forms, and standalone React components/blocks/illustrations/motion.
- The docs describe single-file TSX source installable by shadcn CLI or copied manually. React version requirements and free/Pro markings can vary by item; check the specific page.
- Use when the target is a React UI and you want editable source, not a black-box runtime.

## Motion Primitives

Official: https://www.motion-primitives.com/docs

- Best fit: reusable, general-purpose motion components such as dialogs, text effects, sliders, reveal/scroll effects, and transition patterns.
- Official docs describe components built around Motion and Tailwind CSS and open source. Check current dependencies and the component example before copying.
- Good when the project already uses Tailwind and needs motion rather than a complete visual system.

## Libraries.dev

Official: https://libraries.dev/

- Best fit: distinctive, focused visual effects for AI interfaces—thinking indicators, animated borders, liquid effects, voice-reactive visuals, bot avatars, and loaders.
- The official site describes React 18+ packages and says most listed npm libraries are MIT; the Image Generation effect has a `three` peer dependency. Read the exact package docs and terms.
- Keep a strict distinction between code libraries and the site's on-device models: model licenses have separate commercial-use limits. Do not apply the npm package license to model assets.

### Distortion Waves (`distortion-waves`)

Official demo and tuning studio: https://libraries.dev/waves

Package: https://www.npmjs.com/package/distortion-waves

Source: https://github.com/Jakubantalik/Libraries.dev/tree/main/packages/distortion-waves

Choose this effect when a user action should visually carry one DOM view into another from a meaningful origin—for example, a review panel opening into a receipt from its confirm button, or an avatar opening a profile card. It is a view-transition component, not a general-purpose animated background, decorative ripple, scroll effect, or replacement for a router/page transition.

Pick the wave direction from the source and composition:

- `vertical`: a wave rises into the view from a button near the bottom edge.
- `horizontal`: a wave crosses the view from a tall source near the left edge.
- `center`: a ring expands from a centered source such as an avatar or icon.

The npm package metadata currently lists version `0.1.0`, MIT licensing, and `react`/`react-dom` peer dependencies of `>=18.0.0`; verify the package page and exact license again before shipping. Install only if it fits the project's React version and package manager (`npm install distortion-waves` is the npm form). The effect uses WebGL 2; where WebGL 2 is unavailable, the package falls back to a crossfade. Its default `reducedMotion="system"` also uses a crossfade when reduced motion is requested. Keep the transition decorative: state changes and essential information must work without the shader, and test it on a narrow/mobile viewport and a device with limited GPU capacity.

#### State-driven React example

Use the `revealed` state to switch between the initial `children` view and `revealedContent`. Point `source` at the control that starts the transition. Put that control in `overlay` so it remains live and above the wave. The example uses project-owned view markup; replace the short sections with the real screen content and adapt the styling to the project tokens.

```tsx
import { useRef, useState } from "react";
import { DistortionWave } from "distortion-waves";

export function ReviewToReceipt() {
  const [showReceipt, setShowReceipt] = useState(false);
  const actionRef = useRef<HTMLButtonElement>(null);

  return (
    <DistortionWave
      type="vertical"
      palette="ocean"
      revealed={showReceipt}
      source={actionRef}
      revealedContent={
        <section aria-labelledby="receipt-title" style={{ minHeight: 280, padding: 24, background: "#fff" }}>
          <h2 id="receipt-title">Receipt</h2>
          <p>Your confirmation details go here.</p>
        </section>
      }
      overlay={
        <button
          ref={actionRef}
          type="button"
          aria-pressed={showReceipt}
          onClick={() => setShowReceipt((value) => !value)}
          style={{ position: "absolute", right: 16, bottom: 16, zIndex: 1 }}
        >
          {showReceipt ? "Back to review" : "Show receipt"}
        </button>
      }
      style={{
        position: "relative",
        width: "min(100%, 620px)",
        minHeight: 280,
        borderRadius: 24,
        overflow: "hidden",
        background: "#fff",
      }}
    >
      <section aria-labelledby="review-title" style={{ minHeight: 280, padding: 24, background: "#fff" }}>
        <h2 id="review-title">Review</h2>
        <p>Review the details before confirming.</p>
      </section>
    </DistortionWave>
  );
}
```

Changing `showReceipt` to `true` plays the wave forward; changing it back to `false` collapses it toward the source. Both views are captured before the run, so animations inside them appear still while the wave passes. Keep controls, spinners, or video that must remain live in `overlay`. Give the views an opaque background (or provide a backing layer) so the stacked screens do not show through each other. The built-in capture has limits: cross-origin images/fonts without CORS may be missing, `<iframe>`/`<object>`/`<embed>`/`<audio>` are omitted, and `<canvas>`/`<video>` are captured as their current frame. Check the package docs before relying on custom capture behavior.

## Cult UI

Official: https://www.cult-ui.com/docs

- Best fit: niche animated controls, AI prompt inputs, shader/landing effects, device mockups, and other shadcn-style components.
- It is a shadcn registry, not a single runtime package; the CLI copies source into the project and may add dependencies or underlying primitives.
- Prefer it when the project already uses shadcn/ui, Tailwind, and compatible React primitives. Inspect the generated dependency changes.

## React Bits

Official: https://reactbits.dev/

- Best fit: a broad menu of text animations, backgrounds, visual components, and micro-interactions for React sites.
- The official site offers JavaScript or TypeScript and plain CSS or Tailwind variants; dependencies can vary by component (for example, motion, GSAP, Three.js, or OGL). Select the exact flavor and inspect its install notes.
- The site distinguishes its free open-source collection from a separately paid Pro catalogue. Verify the item's current license and do not assume every page block/template is free.

## Animate UI

Official: https://animate-ui.com/docs

- Best fit: adding motion to an existing primitive-based app without replacing its component structure.
- It animates underlying Radix UI, Base UI, and React Aria primitives; the docs emphasize preserving their API and accessibility behavior while swapping imports.
- Motion is intentionally restrained, avoids animating keyboard navigation, and respects reduced-motion preferences. Verify supported primitive package/version in the exact docs.

## Aceternity UI

Official: https://ui.aceternity.com/

- Best fit: expressive landing pages, hero sections, backgrounds, cards, and marketing blocks.
- Built around React, Tailwind CSS, and Motion; the site offers free components and separate paid templates/blocks/access. Confirm each item's price/license and dependencies.
- Use selectively: its visual effects can dominate a product interface. Keep the core content and conversion path clear, and test mobile performance.

## Fast selection map

- Existing Radix/Base UI/React Aria primitives + want restrained motion → Animate UI.
- AI/agent product UI or single-file React building blocks → AffectUI.
- Existing shadcn/Tailwind project + niche animated controls or backgrounds → Cult UI.
- Want many alternative effects/text/backgrounds and implementation flavors → React Bits.
- General reusable Motion + Tailwind animation patterns → Motion Primitives.
- Landing-page hero/marketing components → Aceternity UI.
- A state change between two DOM views should expand from a button, edge, avatar, or icon → `distortion-waves` under Libraries.dev.
- One small, isolated visual effect for an AI interface → Libraries.dev.

If multiple entries fit, choose the one already closest to the project's stack, then add the smallest possible component. Avoid combining their default button, card, typography, and animation styles into one screen.
