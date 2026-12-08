# NGHS — Norden Global Handelhus

![HTML5](https://img.shields.io/badge/HTML5-static_site-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-scroll--snap_deck-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=black)
![Design](https://img.shields.io/badge/design-strict_monochrome-000000)
![Typography](https://img.shields.io/badge/type-Anton_%2B_IBM_Plex_Mono-ffffff?labelColor=000000)

Terminal-aesthetic marketing site for a Norway sourcing and supply house:
laboratory supplies, industrial components, workwear and chemical reagents
inbound; foodstuff, spices and FMCG outbound. The site is a 5-slide
fullscreen snap deck — one viewport, one idea, looping — built to a strict
monochrome discipline after the verified June-2022 Arkham Intelligence
marketing site: black canvas, white as the only accent, condensed-grotesque
display type with monospace everything else.

## The five slides

| # | Headline | What it says |
|---|---|---|
| 01 | Sourcing across borders. Supplying business in Norway. | Lab supplies, industrial components, workwear, reagents and hard-to-source items, vetted and cleared for Norwegian buyers |
| 02 | Distance shouldn't decide what you can source. | Finding suppliers is easy; vetting, moving and clearing the goods is what stalls small buyers. NGHS runs that part |
| 03 | Every link monitored. | Procurement integrity, freight-forwarding compliance, last-mile precision |
| 04 | From soil to shelf. | G.I.-tagged produce and a producer network across origins, outbound |
| 05 | Cold, unbroken. | Temperature-controlled logistics with real-time monitoring |

## Design system

The rules live in [`design-system/`](design-system/) — `DESIGN.md` (tokens
and rationale), `PHILOSOPHY.md`, `INSPECTOR.md` (the standing harsh critic),
`SCORECARD.md` (100-point rubric) and `REBUILD-SPEC.md`.

- **Strict monochrome.** Ink `#000000` canvas; paper `#ffffff` is the only
  accent and appears in exactly three roles: chamfered pill CTAs, focus,
  headlines. Everything else is greys and hairlines by rule.
- **Typography.** Anton (uppercase, headlines only) + IBM Plex Mono for
  everything else: body, labels, buttons, microcopy, data.
- **Chamfered white pill CTAs** — octagonal `clip-path`, black mono labels,
  the only chamfered control on the page; all other corners are sharp.
- **Text-scramble decode** on headline reveal (`data-cipher`), dossier-stamp
  rhythm ("SOURCED · VERIFIED · DELIVERED"), full-bleed black-and-white
  media with grayscale enforced in CSS so no colour can enter.
- **Layout.** Full-viewport sections (`100svh`), scroll-snap deck, top nav
  in mono labels, right-edge slide HUD (01/05 ticks), headlines anchored
  to the lower corners.

## Stack and structure

No framework, no build step: hand-written HTML, one stylesheet, four
vanilla-JS modules.

| File | Role |
|---|---|
| `index.html` | The 5-slide snap deck (main page) |
| `product.html` | Product execution matrix |
| `on-field.html` | Operational intel / deployment reports |
| `contact.html` | Cross-border logistics inquiry desk |
| `legals.html` | Terms, privacy and compliance documentation |
| `css/main.css` | The whole design system in one stylesheet: tokens, deck, HUD, modals |
| `js/cipher.js` | Text-scramble decode engine for headlines and links |
| `js/slides.js` | Slide deck controller: snap navigation, HUD ticks, reveal timing |
| `js/scenes.js` | Per-slide scene presence and media behaviour |
| `js/app.js` | Modal, quote-form and interface interactions |
| `design-system/` | Design tokens, philosophy, inspector gate, scorecard, rebuild spec |

## Honest limits

- The quote form has no backend: it composes a `mailto:` message to the
  procurement inbox. Nothing is submitted to a server.
- Four subpages and the footer e-mail still carry the earlier Salsabil
  International name; the rename to NGHS is finished on the main deck only.
- This README describes what is in this repository's `main` branch.

## Keywords

logistics, supply chain, procurement, cross-border sourcing, Norway,
Norden Global Handelhus, NGHS, Salsabil International, freight forwarding,
cold chain, monochrome web design, terminal aesthetic, scroll-snap deck,
text-scramble decode, Anton, IBM Plex Mono, vanilla JavaScript, static site
