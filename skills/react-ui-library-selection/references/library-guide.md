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
- One small, isolated visual effect for an AI interface → Libraries.dev.

If multiple entries fit, choose the one already closest to the project's stack, then add the smallest possible component. Avoid combining their default button, card, typography, and animation styles into one screen.
