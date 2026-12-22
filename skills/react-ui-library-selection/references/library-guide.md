# React component and motion library guide

These projects offer different things: some copy editable component source into an app, some ship runtime packages, and some combine both. A documentation or marketing site is not automatically the source repository. Before shipping, check the exact component page, source repository or package metadata, bundled license, current release, dependencies, and any paid/free distinction. A repository's default branch may differ from the published npm package.

## AffectUI

Official docs: https://www.affectui.com/docs/introduction
Official source repository: https://github.com/flohoeller/affectui
License: MIT in the public repository; Pro content is separate.

**Structure and fit.** AffectUI offers AI-product-oriented components, blocks, illustrations, and motion. Its public workflow is source-first: install a shadcn-style registry item or copy the TSX into the app and own the resulting code, rather than importing a large opaque runtime component suite. The public source targets React 19; Pro items may have separate access and licensing. Check the exact item's free/Pro marker, React requirement, and dependencies before copying. Good for chat/tool traces, agent states, cards, forms, and product blocks where editable source is useful.

## Motion Primitives

Official docs: https://www.motion-primitives.com/docs
Official source repository: https://github.com/ibelick/motion-primitives
License: MIT in the public repository.

**Structure and fit.** The project supplies reusable motion patterns built around Motion and Tailwind, delivered through a CLI/registry workflow that adds component source to the application. The npm package named `motion-primitives` is the CLI, not a conventional runtime bundle containing every component. Inspect the generated TSX and any dependencies it adds. Choose it for general-purpose text, reveal, scroll, dialog, slider, and transition patterns in an existing React/Tailwind project.

## Libraries.dev

Official site and demos: https://libraries.dev/
Official source monorepo: https://github.com/JakubAntalik/Libraries.dev
License: the two packages below are MIT; verify the exact package's published metadata and included license before shipping. Website effects, models, and assets can have terms separate from code packages.

**Structure and fit.** Libraries.dev contains independent React effect packages, not just snippets from its showcase. `border-beam` and `distortion-waves` live in separate package directories in the monorepo and have their own npm releases. Use them when a small standalone visual effect is the missing piece; keep the effect subordinate to real content and product state. Both target React 18+. If the source repository's main branch and npm package differ, treat the installed release's documentation/types as the API contract, not `main`.

### Border Beam (`border-beam`)

Official demo: https://libraries.dev/border-beam
Package: https://www.npmjs.com/package/border-beam
Source: https://github.com/JakubAntalik/Libraries.dev/tree/main/packages/border-beam
License: MIT. The repository's main branch currently identifies 1.6.0 while npm lists 1.4.1; confirm the version and API you install.

**Use it for.** A moving highlight along a component edge can add restrained emphasis to a hero card, highlighted panel, or a feature that is already important. It is decorative edge treatment, not a loading indicator, progress meter, validation signal, or proof that an operation succeeded. If a real state needs to be communicated, show that state with text/icon semantics and accessible status behavior; do not make color or motion the only cue.

**Integration checks.** Follow the npm release's exact install and prop documentation; do not copy a prop name from the repository's newer main branch into an older published package. Inspect the wrapper's positioning, border radius, overflow/clipping, stacking context, and contrast against the card. Keep animation low-key, stop or replace it under `prefers-reduced-motion`, and check that it does not compete with focus rings, keyboard controls, or other motion. The effect should not block interaction or change the card's semantic role.

### Distortion Waves (`distortion-waves`)

Official demo and tuning studio: https://libraries.dev/waves
Package: https://www.npmjs.com/package/distortion-waves
Source: https://github.com/JakubAntalik/Libraries.dev/tree/main/packages/distortion-waves
License: MIT; npm currently lists version `0.1.0` and `react`/`react-dom` peer dependencies `>=18.0.0`. Verify current metadata and the installed release before shipping.

**Use it for.** This view-transition component visually carries one DOM view into another from a meaningful origin, such as a review panel expanding from its confirmation button into a receipt, or an avatar opening a profile card. It is not a general animated background, decorative ripple, scroll effect, or replacement for a router/page transition.

Choose the direction from the source and composition:

- `vertical`: a wave rises into the view from a source near the bottom edge.
- `horizontal`: a wave crosses the view from a tall source near the left edge.
- `center`: a ring expands from a centered source such as an avatar or icon.

The package uses WebGL 2 and falls back to a crossfade when WebGL 2 is unavailable. Its default `reducedMotion="system"` also uses a crossfade when reduced motion is requested. Keep essential content and state changes functional without the shader; test narrow/mobile viewports and devices with limited GPU capacity.

#### State-driven React example

Use `revealed` to switch between the initial `children` view and `revealedContent`. Point `source` at the control that starts the transition, and place that control in `overlay` so it remains live above the captured views. This example shows the documented component pattern; confirm props against the exact installed package release.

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

Both views are captured before the transition, so animations inside them appear still while the wave passes. Keep controls, spinners, or video that must remain live in `overlay`. Give the views opaque backgrounds or a backing layer. The built-in capture can omit cross-origin images/fonts without CORS and `<iframe>`, `<object>`, `<embed>`, and `<audio>`; `<canvas>` and `<video>` are captured at their current frame. Check the package docs before relying on custom capture behavior.

## Cult UI

Official docs: https://www.cult-ui.com/docs
Official source repository: https://github.com/nolly-studio/cult-ui
License: MIT in the public repository.

**Structure and fit.** Cult UI is a shadcn-style registry/source-copy collection, not a single runtime component package. Registry installation copies code into the project and may add dependencies or underlying primitives. Its current collection is built for Tailwind CSS v4. Prefer it in a compatible React/shadcn project when you want a niche animated control, prompt input, shader/landing effect, or device mockup. Review generated code and dependency changes before adopting it.

## React Bits

Official site and component docs: https://reactbits.dev/
Official source repository: https://github.com/DavidHDev/react-bits
License: MIT + Commons Clause in the repository; this is not unrestricted plain MIT. Read the full license for commercial product use.

**Structure and fit.** React Bits provides a broad source-copy/registry catalog of text animations, backgrounds, visual components, and micro-interactions. The docs offer JavaScript or TypeScript and plain CSS or Tailwind variants; dependencies vary by component and can include Motion, GSAP, Three.js, or OGL. Select the exact variant, copy only the needed source, and inspect dependency and license notes. The site also distinguishes the public collection from separately paid Pro content; verify whether the exact item is included and what its terms allow.

## Animate UI

Official docs: https://animate-ui.com/docs
Official source repository: https://github.com/imskyleen/animate-ui
License: MIT with Commons Clause in the repository; read its terms before commercial product use.

**Structure and fit.** Animate UI combines runtime primitives with CLI/codemod and source-oriented integration. It adds motion around existing Radix UI, Base UI, and React Aria primitives rather than replacing their semantics. Follow the exact docs for the chosen primitive and its supported version. Preserve the underlying keyboard, focus, and accessibility behavior; motion should be restrained, should not animate keyboard navigation, and should respect reduced-motion preferences. Good when an app already uses one of those primitive systems and needs a motion layer.

## Aceternity UI

Official UI/docs: https://ui.aceternity.com/
Official GitHub organization: https://github.com/aceternity
Public component source repository: no public component-source monorepo was identified; the organization page is not itself a source repository. Components are presented through the official site and copied/registry-style integration.
License: Aceternity License; do not label it MIT. Check the current terms and the exact component/template's free or paid status.

**Structure and fit.** Aceternity focuses on expressive landing pages, hero sections, backgrounds, cards, and marketing blocks. Current official installation guidance targets React 19 and Tailwind CSS v4 and uses Motion. Copy the exact component source and dependencies from its page; do not assume the marketing site is a complete GitHub source package. Use effects selectively, keep the content and conversion path clear, and test mobile performance. Paid templates and blocks can have separate access and terms.

## Fast selection map

- AI/agent product blocks and editable single-file source → AffectUI.
- Reusable general Motion + Tailwind patterns added as source → Motion Primitives.
- One standalone React effect package → Libraries.dev; edge highlight → `border-beam`, origin-based two-view transition → `distortion-waves`.
- Existing shadcn/Tailwind v4 app seeking niche animated controls or backgrounds → Cult UI.
- Broad catalog with alternative language/styling variants → React Bits, after checking Commons Clause and item access.
- Existing Radix/Base UI/React Aria app seeking motion while preserving its primitives → Animate UI.
- Expressive marketing/landing component and blocks → Aceternity UI, subject to its license and current stack requirements.

If multiple entries fit, prefer the project’s current stack and the smallest integration model that works. Never install these as a bundle. Inspect copied code, package changes, exact license, and reduced-motion/accessibility behavior. Avoid combining default buttons, cards, typography, and animation styles from several libraries on one screen unless that mixed visual language is intentional.
