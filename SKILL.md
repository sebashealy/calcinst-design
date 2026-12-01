---
name: calcinst-design
description: Polish web interfaces through hierarchy, typography, spacing, restrained translucent surfaces and accessible spring microinteractions while preserving brand and functionality. Use for visual refinement, responsive improvements and design reviews. Includes an optional CalcInst preset and adapts to other brands and frameworks without imposing dependencies.
---

# CalcInst Design

Create calm, precise interfaces that make real content and actions easier to understand. Combine fluid interaction principles, editorial judgment and practical web accessibility.

## Inspect and protect

Read project instructions, tokens, shared components and relevant tests; inspect actual rendered pages. Identify protected contracts: routes, navigation, downloads, redirects, forms, state, APIs, release flags, SEO, legal wording and technical claims. Preserve these unless the user explicitly requests otherwise.

Reuse existing fonts, icons, layouts and tooling. Do not add dependencies for stylistic convenience; respect project approval rules. Adapt to the existing brand by default. Load [the CalcInst preset](references/calcinst-preset.md) only for CalcInst or when expressly requested.

## Hierarchy and composition

- Identify the primary action and information needed to choose it. Emphasize through placement, type and whitespace rather than multiplying accents.
- Establish stable alignment, reading order and a bounded text measure. Separate hero, evidence and next action without turning every sentence into a card.
- Use consistent spacing steps, close related labels and generous separation between unrelated sections. Allow optical adjustments.
- Define heading size, weight, tracking and line height as a hierarchy. Avoid thin low-contrast text, cramped body copy and fixed-height text containers.
- Preserve authentic product images and essential captions. Never invent screenshots, metrics, testimonials or certifications.
- Preserve semantic headings and meaningful DOM order. Visual rearrangement must not contradict keyboard or screen-reader order.

## Surfaces and states

- Give surfaces a purpose: grouping, elevation or navigation. Prefer subtle borders and layered shadows to indiscriminate glass panels.
- Establish opaque fallbacks before backdrop filters. Verify contrast over real content underneath translucent navigation.
- Honor reduced transparency and increased contrast with solid legible surfaces. Avoid stacked blur and translucent body text.
- Keep radii, borders, shadows and accents coherent across supported light/dark themes.
- Preserve native zoom, selection, scrolling and familiar link behavior.

## Fluid interaction

- Use native links for navigation and buttons for actions. Preserve activation semantics and existing event behavior.
- Provide visual press feedback immediately without firing actions early. Return to rest on release or cancellation.
- Read [motion](references/motion.md) for spring implementation. Preserve current position and velocity on retargeting; never lock input.
- Prefer CSS for simple states. Reuse existing motion tooling or focused code only when a real spring benefits the interaction.
- Prefer transform and opacity; avoid animated layout and `transition: all`. Do not permanently allocate compositor layers without evidence.
- Respect reduced motion with immediate or restrained changes. Meaning must never depend on animation.
- Reserve hover movement for hover-capable devices. Keep touch targets generous and focus visible and unobscured.

## Verify and hand off

Follow [review](references/review.md), selecting checks appropriate to the change. Complete builds before audits that read their output; do not race a build against a server reading the same directory.

Compare important destinations, claims and control behavior before/after a visual-only change. Run relevant existing checks; add tests for real risks, not assertions that mirror CSS. Report actual results and limitations. Do not claim browser coverage, compliance or external gate results without evidence.

Maintain existing continuity documents when required, with concise traceable evidence rather than copied code. Publish or merge only within user authorization: this skill grants no deployment permission.

User scope, accessibility and accuracy prevail over fashionable composition. Never force fullscreen sections, generated imagery, new fonts, animation kits, rewritten copy or a framework. See [sources](references/sources.md) for provenance and exclusions.
