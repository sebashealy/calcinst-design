# Optional CalcInst preset

Use only for CalcInst or on explicit request. Otherwise map these roles to the project's own identity.

| Role | Dark | Light |
| --- | --- | --- |
| Canvas | `#0b0f14` | `#f6f8fa` |
| Surface | `#11161d` | `#ffffff` |
| Raised | `#182028` | `#eef1f4` |
| Primary text | `#e6edf3` | `#0b0f14` |
| Secondary text | `#9aa7b4` | `#3d4753` |
| Tertiary text | `#7d8894` | `#5a6472` |
| Accent | `#f5b72b` | `#956400` |
| Text on accent | `#0b0f14` | `#ffffff` |
| Link | `#5cc8ff` | `#0969da` |

Verify actual contrast combinations, states and translucent backgrounds. Status must also have text cues.

- Reuse existing CalcInst Sans / CalcInst Mono, self-hosted subsets derived from IBM Plex with renamed internal families. Preserve OFL notices. This package does not include fonts or grant rights to third-party assets.
- Body line height around 1.6; technical prose around 1.75 and measure near 68ch.
- Heading weight 600, H1/H2/H3 tracking starting points -0.035/-0.025/-0.015em. H1 line height near 1.1; check Spanish accents and wrapping.
- Spacing steps: 4, 8, 12, 16, 24, 32, 48, 64, 96, 128px, expressed in rem where suitable. Radii: .375rem, .75rem, 1.25rem.
- Navigation starting point: canvas at 94% opacity, blur 20px, saturation 120%, with solid fallback. Check over real content.
- Light shadow starting point: `0 1px 3px rgb(0 0 0 / .04), 0 12px 40px rgb(0 0 0 / .06)`; adapt to the surface.
- Home/Product may use a roughly 1.2:1 wide split, collapsing to coherent mobile reading order. Do not impose this on articles.
- Respect safe areas without doubling padding. Sticky navigation must not cover anchors, focus or skip links. Aim for 44px controls.

Product evidence should outweigh decorative effects. Preserve screenshots, warnings, normative references, release availability and legal content. In calcinst-web, download/update redirects remain functional contracts even when buttons are hidden; preserve destinations, HTTP statuses and error behavior.
