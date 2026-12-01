# Review and evidence

Select relevant checks, not a new testing framework for every edit.

| Area | Check |
| --- | --- |
| Scope | Preserve contracts and claims; no unrelated changes. |
| Layout | Inspect about 320/390px, 768px, 1280px and wide desktop; no clipping or overflow. |
| Text | Long headings, Spanish accents, 200% text/zoom and wrapping remain usable. |
| Themes | Light/dark themes and solid fallbacks stay legible. |
| Keyboard | Native actions, meaningful order, focus, skip links and anchor clearance. |
| Touch | Adequate targets; no essential hover-only information. |
| Motion | Preferences, interruption, cancellation and cleanup; no delayed/duplicate action. |
| Semantics | Heading hierarchy, labels, image alternatives and status cues. |
| Images | Authentic assets, stable dimensions; prioritize critical imagery and defer below-fold images. |
| Performance | No unnecessary dependencies, fonts, blur stacks or idle animation loops. |
| Regression | Routes, links, forms, launch flags and error states remain unchanged. |

Use existing accessibility/performance thresholds. Automated tests complement keyboard and visual inspection; they do not prove full accessibility. Desktop mobile emulation does not prove physical iOS Safari behavior.

Record commands, actual results, browser/viewport coverage and limitations. Keep screenshots or measurements when useful evidence. Do not infer passing tests from source code.

## Skill evaluation scenarios

1. Existing branded site: reuse its system; do not impose CalcInst colors or change claims.
2. Explicit CalcInst identity: load preset and verify contrast; never copy private assets or legal wording.
3. Spring without new dependencies: preserve actions, continuity and reduced motion; add focused code only when needed.
4. Technical blog: improve reading measure, references, focus and captions; do not fabricate evidence.
5. Audit-only request: deliver findings, without edits, installation or publishing.

These scenarios guide review; they are not claims of automated behavioral evaluation.
