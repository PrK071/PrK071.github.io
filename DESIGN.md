---
name: "Luiz Gabriel — PRK-071"
description: "Dual-world 2001–2003 PS2 survival-horror portfolio system pairing visceral Silent Hill 3 Otherworld darkness (crushed blacks, oxidized rust, dirty ochre-gold smears) with an eerie high-key Silent Hill 2 Fog World spread."
colors:
  rust-dark: "#3a1f12"
  rust: "#6c351a"
  sepia: "#523b26"
  ochre: "#9c7a40"
  gold-dirty: "#c8a45c"
  sh2-olive-acid: "#9ca578"
  sh2-moss: "#5d6a49"
  sh2-moss-dark: "#343d29"
  blood-oxidized: "#8c2318"
  black: "#040302"
  void: "#070605"
  soot: "#120e0b"
  bone-hi: "#f0e9da"
  bone: "#d4cab7"
  bone-ash: "#9a8f7d"
  rule-rust: "rgba(200, 164, 92, 0.24)"
  rule-bone: "rgba(240, 233, 218, 0.34)"
  sh2-bloom: "#e6ebd7"
  sh2-cream: "#d7dec3"
  sh2-ink: "#11150e"
  sh2-body: "#252c1f"
  sh2-rule: "rgba(17, 21, 14, 0.26)"
typography:
  display-otherworld:
    fontFamily: "'Antonio', sans-serif"
    fontSize: "clamp(2.9rem, 6vw, 5.15rem)"
    fontWeight: 700
    lineHeight: 0.96
    letterSpacing: "0.12em"
  display-surname:
    fontFamily: "'Special Elite', monospace"
    fontSize: "clamp(1rem, 1.9vw, 1.42rem)"
    fontWeight: 400
    letterSpacing: "0.22em"
  headline-fog:
    fontFamily: "'Antonio', sans-serif"
    fontSize: "clamp(2.5rem, 5vw, 3.9rem)"
    fontWeight: 700
    lineHeight: 0.94
    letterSpacing: "0.04em"
  headline-otherworld:
    fontFamily: "'Antonio', sans-serif"
    fontSize: "clamp(2.4rem, 4.6vw, 3.6rem)"
    fontWeight: 700
    lineHeight: 0.95
    letterSpacing: "0.12em"
  title-plate:
    fontFamily: "'Antonio', sans-serif"
    fontSize: "1.65rem"
    fontWeight: 700
    lineHeight: 1.04
    letterSpacing: "0.08em"
  subhead:
    fontFamily: "'Antonio', sans-serif"
    fontSize: "1.15rem"
    fontWeight: 700
    letterSpacing: "0.12em"
  body:
    fontFamily: "'Spectral', Georgia, serif"
    fontSize: "16.5px"
    fontWeight: 400
    lineHeight: 1.62
  action-display:
    fontFamily: "'Antonio', sans-serif"
    fontSize: "0.96rem"
    fontWeight: 700
    letterSpacing: "0.16em"
  typewriter-visor:
    fontFamily: "'Special Elite', monospace"
    fontSize: "0.96rem"
    fontWeight: 400
  typewriter-meta:
    fontFamily: "'Special Elite', monospace"
    fontSize: "0.8rem"
    fontWeight: 400
    letterSpacing: "0.1em"
  mono-nav:
    fontFamily: "'Courier Prime', monospace"
    fontSize: "0.8rem"
    fontWeight: 400
    letterSpacing: "0.2em"
  mono-meta:
    fontFamily: "'Courier Prime', monospace"
    fontSize: "0.76rem"
    fontWeight: 400
    letterSpacing: "0.08em"
    fontFeature: "tnum"
rounded:
  none: "0px"
  full: "50%"
spacing:
  xs: "8px"
  sm: "12px"
  md: "18px"
  lg: "24px"
  xl: "34px"
  2xl: "50px"
  section-mobile: "72px"
  section: "112px"
components:
  ps2-top:
    backgroundColor: "{colors.black}"
    textColor: "{colors.bone}"
    height: "52px"
    padding: "0 34px"
  pal-stamp:
    backgroundColor: "{colors.black}"
    textColor: "{colors.bone-hi}"
    typography: "{typography.mono-meta}"
    rounded: "{rounded.none}"
    padding: "4px 7px"
  rating-dot:
    backgroundColor: "{colors.blood-oxidized}"
    textColor: "{colors.bone-hi}"
    rounded: "{rounded.full}"
    size: "22px"
  button-primary:
    backgroundColor: "{colors.bone-hi}"
    textColor: "{colors.black}"
    typography: "{typography.action-display}"
    rounded: "{rounded.none}"
    padding: "12px 24px"
  button-primary-hover:
    backgroundColor: "{colors.gold-dirty}"
    textColor: "{colors.black}"
  button-iron:
    backgroundColor: "rgba(12, 9, 7, 0.84)"
    textColor: "{colors.bone-hi}"
    typography: "{typography.action-display}"
    rounded: "{rounded.none}"
    padding: "12px 24px"
  button-iron-hover:
    backgroundColor: "rgba(108, 53, 26, 0.45)"
    textColor: "#ffffff"
  contact-button:
    backgroundColor: "rgba(12, 9, 7, 0.88)"
    textColor: "{colors.bone-hi}"
    typography: "{typography.action-display}"
    rounded: "{rounded.none}"
    padding: "13px 24px"
    width: "164px"
  contact-button-hover:
    backgroundColor: "{colors.bone-hi}"
    textColor: "{colors.black}"
  type-visor:
    backgroundColor: "rgba(6, 5, 4, 0.86)"
    textColor: "{colors.bone-hi}"
    typography: "{typography.typewriter-visor}"
    rounded: "{rounded.none}"
    padding: "8px 14px"
    height: "40px"
  sh3-dossier:
    backgroundColor: "rgba(9, 7, 6, 0.88)"
    textColor: "{colors.bone}"
    rounded: "{rounded.none}"
  evidence-plate:
    backgroundColor: "rgba(11, 8, 6, 0.90)"
    textColor: "{colors.bone}"
    rounded: "{rounded.none}"
    padding: "20px 20px 22px"
  filter-pill:
    backgroundColor: "rgba(12, 9, 7, 0.82)"
    textColor: "{colors.bone-ash}"
    rounded: "{rounded.none}"
    padding: "8px 16px"
  filter-pill-active:
    backgroundColor: "{colors.bone-hi}"
    textColor: "{colors.black}"
  sync-button:
    backgroundColor: "rgba(12, 9, 7, 0.85)"
    textColor: "{colors.gold-dirty}"
    typography: "{typography.mono-meta}"
    rounded: "{rounded.none}"
    padding: "8px 14px"
  sync-button-hover:
    backgroundColor: "rgba(108, 53, 26, 0.42)"
    textColor: "{colors.bone-hi}"
  sh2-tag:
    backgroundColor: "rgba(242, 246, 232, 0.72)"
    textColor: "{colors.sh2-ink}"
    rounded: "{rounded.none}"
    padding: "5px 10px"
  sh2-tag-hover:
    backgroundColor: "{colors.sh2-ink}"
    textColor: "{colors.sh2-bloom}"
  sh2-tag-core:
    backgroundColor: "rgba(156, 165, 120, 0.34)"
    textColor: "{colors.sh2-ink}"
---

# Design System: Luiz Gabriel — PRK-071

## Overview

**Creative North Star: "Fog World & Otherworld (PS2 Survival Horror 2001–2003)"**

Every section behaves like a weathered early-2000s PlayStation 2 survival-horror sleeve, save-memo screen, and physical manual spread, deliberately splitting the portfolio into two opposing psychological realities. The Hero, Projects archive, and Contact close inhabit the visceral *Silent Hill 3* Otherworld: crushed ink blacks (`#040302`, `#070605`), oxidized rust (`#3a1f12`, `#6c351a`), sepia-ochre gold (`#9c7a40`, `#c8a45c`), corroded plaster-and-steel photography (`assets/sh3-otherworld.jpg`), aggressive edge vignettes, and horizontal camera-shake golden smears across distressed bone-white typography. Interrupting that darkness, the `#sobre` profile shifts abruptly into the eerie high-key *Silent Hill 2* Fog World: overexposed greenish-cream (`#e6ebd7`, `#d7dec3`), sickly olive-moss shadows (`#9ca578`, `#5d6a49`, `#343d29`), blurred double-exposure fog photography (`assets/sh2-fog.jpg`), scratched 16mm monitor lines, and condensed charcoal ink display type threaded with chaotic analog wire hairlines and a translucent blurred ghost echo.

This system explicitly rejects glossy cyber-noir cobalt/mint palettes, frosted glassmorphism cards, rounded SaaS pills, Win98 beveled-window chrome, and decorative 3D widgets. Raw analog degradation replaces polish: fixed coarse 35mm SVG fractal-noise grain (`0.11`), subtle vertical film scratches (`0.16`), sharp `0px` orthogonal boxes (broken only by a single `22px` circular `18` PS2 rating dot), dashed ochre ledger rules, and distressed typewriter memos guide recruiters cleanly from the live GitHub Evidence Dossier to featured repositories and direct contact channels.

**Key Characteristics:**
- Fixed `52px` (`50px` mobile) crushed-black (`#040302`) PS2 survival-horror top banner sealed by a `1px` bone divider (`rgba(212, 202, 183, 0.62)`), a split monochrome `[PAL|BR]` box, and a circular `18` oxidized-blood rating dot (`#8c2318`).
- Dual-world tonal polarity: dark visceral *Silent Hill 3* Otherworld spreads (`#040302` / `#070605` with rust `#6c351a`, dirty gold `#c8a45c`, and desaturated bone `#f0e9da`) framing a claustrophobic high-key *Silent Hill 2* Fog World spread (`#d7dec3` / `#e6ebd7` with charcoal `#11150e` and dark moss `#343d29`).
- Authentic 35mm/16mm analog overlays layered globally and per-spread: fixed fractal-noise grain (`0.11` overlay), vertical film scratches and horizontal scanlines (`0.16`), corroded metal plates (`assets/sh3-otherworld.jpg`), blurred fog plates (`assets/sh2-fog.jpg`), and chaotic SVG wire threads across `#sobre`.
- Four-font literary-and-analog voice uniting condensed `Antonio` display titles, distressed `Special Elite` typewriter memos, `Spectral` serif reading prose, and tabular `Courier Prime` navigation and archive metadata.
- Surgical `8px × 8px` oxidized-blood square registration pips (`#8c2318`) marking the Evidence Dossier, Status memo, Projects sync header, and colophon footer without overwhelming the rust-and-ochre spectrum.

## Colors

A weathered dual-world analog palette pairing crushed blacks, oxidized rust, dirty ochre-gold, and desaturated bone across dark Otherworld spreads with sickly moss-olive and blown-out greenish-cream ink surfaces inside the Fog World profile, punctuated by a restrained oxidized-blood stamp.

### Primary
- **Oxidized Rust Dark** (`#3a1f12` / `--rust-dark`): Deep corroded iron base driving the left stop of the `.dossier-head` gradient (`rgba(58, 31, 18, 0.65)`).
- **Oxidized Rust** (`#6c351a` / `--rust`): Visceral industrial rust powering the `2px` left edge of `.type-visor`, lateral title smear shadows (`rgba(108, 53, 26, 0.45–0.65)`), hovered `.btn.iron` (`0.45`), `.sync-btn:hover` (`0.42`), `.dossier-row` active/hover washes (`0.34`), and `.ledger-row:hover` (`0.22`).
- **Corroded Sepia** (`#523b26` / `--sepia`): Muted brown-ochre tail of the `.evidence-banner` diagonal header wash (`rgba(82, 59, 38, 0.42)`).
- **Weathered Ochre** (`#9c7a40` / `--ochre`): Mid-value aged brass used for hero `<strong>` underline decoration, hovered scrollbar thumb, dark-spread text selection (`rgba(156, 122, 64, 0.42)`), and surname camera-shake shadow (`0.45`).
- **Dirty Gold** (`#c8a45c` / `--gold-dirty`): Primary Otherworld interactive accent for global `:focus-visible` outlines (`2px`), caret color, topnav underline reveals, surname display text, visor prompt and cursor, `.btn.primary:hover` fill, `.dossier-idx`, `.dossier-tag`, `.sync-btn` ink, `.evidence-icon`, `.star-val`, `.evidence-tag.ochre`, `.ledger-head`, `.ledger-num`, horizontal display smears, and footer link hover.

### Secondary
- **Sickly Acid Olive** (`#9ca578` / `--sh2-olive-acid`): Overcast greenish-olive tint marking core stack tags (`.sh2-tag.core`: `rgba(156, 165, 120, 0.34)`) inside the Fog World profile.
- **Fog World Moss** (`#5d6a49` / `--sh2-moss`): Mid-tone mossy green driving Fog World text selection highlights (`.sh2-fog ::selection` at `rgba(93, 106, 73, 0.38)`).
- **Deep Fog Moss** (`#343d29` / `--sh2-moss-dark`): High-contrast dark olive ink for numbered focus prefixes (`01.`–`04.` `.sh2-idx`) and outer `.sh2-bloom-veil` edge vignette darkening (`rgba(52, 61, 41, 0.42)` desktop / `0.38` mobile).

### Tertiary
- **Oxidized Blood** (`#8c2318` / `--blood-oxidized`): Dried crimson registration ink reserved exclusively for `8px × 8px` `.blood-pip` squares (outlined in `rgba(240, 233, 218, 0.4)`) and the single `22px` circular `18` `.rating-dot` badge in the top banner.

### Neutral
- **Crushed Black** (`#040302` / `--black`): Solid ground for `html`, `.ps2-top`, `.sh3-hero`, `.sh3-contact`, `footer`, scrollbar track, and inverted ink on bone-white buttons, `[PAL|BR]` region badge, and active filter pills.
- **Otherworld Void** (`#070605` / `--void`): Primary document `body` and `.sh3-projects` background ground.
- **Charred Soot** (`#120e0b` / `--soot`): Deep charcoal-umber interior tone used for `.dossier-row:hover` and `.dossier-row.active` trailing gradient washes (`rgba(18, 14, 11, 0.85)`).
- **Bone Highlight** (`#f0e9da` / `--bone-hi`): Peak desaturated parchment ink for Otherworld headlines, brand mark, primary button fills, active filter fills, plate titles, hovered contact buttons, and high-emphasis `<strong>` text.
- **Desaturated Bone** (`#d4cab7` / `--bone`): Primary Otherworld body prose, topnav default text, dossier preview descriptions, project descriptions, ledger entries, and footer barcode bars.
- **Bone Ash** (`#9a8f7d` / `--bone-ash`): Secondary faded-paper ink for `ARCHIVE // 2001–2026`, live clock, dossier subtitles, hero colophon, inactive filter pills, update dates, and footer colophon text.
- **Rust Hairline Rule** (`rgba(200, 164, 92, 0.24)` / `--rule-rust`): Dashed `1px` dirty-gold divider under `.sh3-toolbar` and around `.projects-empty` boxes.
- **Bone Hairline Rule** (`rgba(240, 233, 218, 0.34)` / `--rule-bone`): Solid `1px` structural rule separating `.sh3-head` and `.ledger-wrap`.
- **Fog High-Key Bloom** (`#e6ebd7` / `--sh2-bloom`): Blown-out pale greenish-cream highlight used as inverted hover ink on `.sh2-tag:hover` and atmospheric halo behind `#sobre`.
- **Fog Greenish Cream** (`#d7dec3` / `--sh2-cream`): Base ground color of the `.sh2-fog` (`#sobre`) section beneath `assets/sh2-fog.jpg`.
- **Fog Charcoal Ink** (`#11150e` / `--sh2-ink`): Deep near-black organic ink for `.sh2-head h2`, chaotic wire SVG strokes, subheads, focus outlines inside `.sh2-fog`, `1px` header divider, `2px` status memo left bar, and `.sh2-tag` text/hover fills.
- **Fog Olive Charcoal** (`#252c1f` / `--sh2-body`): Comfortable literary reading ink for `#sobre` biographical prose, `.sh2-meta`, numbered focus list items, and stack group labels.
- **Fog Hairline Rule** (`rgba(17, 21, 14, 0.26)` / `--sh2-rule`): Crisp `1px` solid and dashed dividers structuring `.sh2-status-memo`, `.sh2-focus`, `.sh2-list`, and `.sh2-stack-col`.

### Named Rules
**The Dual-World Polarity Rule.** Otherworld sections (`.sh3-hero`, `.sh3-projects`, `.sh3-contact`, `.ps2-top`, `footer`) operate exclusively on crushed blacks (`#040302`, `#070605`), desaturated bone (`#f0e9da`, `#d4cab7`, `#9a8f7d`), oxidized rust (`#3a1f12`, `#6c351a`), and dirty ochre-gold (`#9c7a40`, `#c8a45c`), whereas the Fog World `#sobre` section (`.sh2-fog`) strictly switches to greenish-cream high-key surfaces (`#e6ebd7`, `#d7dec3`), sickly moss-olive accents (`#9ca578`, `#5d6a49`, `#343d29`), and charcoal-ink copy (`#11150e`, `#252c1f`). Audit by confirming no dirty-gold or pale-bone ink leaks onto `.sh2-fog` and no fog-cream fills appear inside Otherworld surfaces.

**The Oxidized Blood Registration Rule.** Confine `#8c2318` (`--blood-oxidized`) strictly to the `8px × 8px` `.blood-pip` square stamps (at most one per header, status memo, or colophon bar) and the single `22px` circular `18` `.rating-dot` in the top banner. Never use red for CTA fills, prose highlights, or broad borders so its dried-stamp restraint remains intact.

**The Dirty-Gold Smear Boundary Rule.** Reserve horizontal dirty-ochre/rust `text-shadow` camera-shake smears (`-20px`/`22px` hero, `-14px`/`14px` projects, `-22px`/`22px` contact) exclusively for `Antonio` display titles, the topbar brand mark, and featured plate headings. Keep `Spectral` prose, `Special Elite` memos, and `Courier Prime` metadata crisp without horizontal bleed.

## Typography

**Display / Typewriter / Body / Label-Mono Fonts:** `Antonio` (500, 700) provides tall, compressed industrial display titling and punchy uppercase controls reminiscent of 2001–2003 survival-horror box spines; `Special Elite` (400) delivers distressed analog typewriter ink for archive headers, save-memo indices, role visors, and project subtitles; `Spectral` (400, 500, 600, italic 400) grounds multi-sentence Portuguese prose with literary, haunted-novel legibility; `Courier Prime` (400, 700) supplies crisp tabular monospace discipline for topbar navigation, clocks, `[PAL|BR]` stamps, tags, and repository ledgers.

### Hierarchy
- **Display — Otherworld** (`Antonio`, 700, `clamp(2.9rem, 6vw, 5.15rem)`, line-height `0.96`, tracking `0.12em`, uppercase, `text-wrap: balance`): Hero title (`LUIZ GABRIEL`) in `--bone-hi` over a blurred `clamp(3.6rem, 7.6vw, 6.4rem)` ghost echo, driven by horizontal dirty-gold/rust camera-shake shadows and a subtle stepped tremor.
- **Display Surname** (`Special Elite`, 400, `clamp(1rem, 1.9vw, 1.42rem)`, tracking `0.22em`, uppercase): Distressed typewriter surname lockup (`DE ANDRADE SOUZA`) in `--gold-dirty` directly below the hero name.
- **Headline — Fog World** (`Antonio`, 700, `clamp(2.5rem, 5vw, 3.9rem)`, line-height `0.94`, tracking `0.04em`, uppercase): Condensed charcoal heading (`SOBRE MIM`) in `--sh2-ink` backed by a blurred `clamp(3.6rem, 7.2vw, 5.8rem)` ghost echo and overlaid by chaotic `0.6px`–`1px` SVG wire threads.
- **Headline — Otherworld** (`Antonio`, 700, `clamp(2.4rem, 4.6vw, 3.6rem)`, line-height `0.95`, tracking `0.12em`, uppercase): Dark-spread section title (`PROJETOS`) with dirty-gold/rust lateral smear and blurred ghost echo; `.contact-frame h2` scales at `clamp(2.25rem, 4.6vw, 3.5rem)` (`line-height: 1`, `0.12em` tracking) with `text-wrap: balance`.
- **Plate Title** (`Antonio`, 700, `1.65rem`, line-height `1.04`, tracking `0.08em`, uppercase, `overflow-wrap: anywhere`): Featured Evidence Plate repository headings (`JARVIS`, `Kari`, `Ichthus`) paired with `0.8rem` `Special Elite` uppercase `--gold-dirty` subtitles.
- **Subhead** (`Antonio`, 700, `1.15rem`, tracking `0.12em`, uppercase): Fog World section subheads (`QUEM SOU EU`, `STATUS`, `FOCO TÉCNICO`, `STACK & HABILIDADES`); `.brand-mark` sits at `1.25rem` (`0.16em`), `.dossier-name` at `1.15rem` (`0.08em`), and `.ledger-name` at `1.18rem` (`0.06em`).
- **Body** (`Spectral`, 400, `16.5px`, line-height `1.62`): Document default serif prose (`1.08rem` in hero lead capped at `56ch` and contact intro capped at `50ch`, `1.04rem` in `#sobre` capped at `60ch`, `0.96rem` inside Evidence Plates, `0.92rem` 2-line clamped in ledger rows, and `0.86rem` italic in dossier subtitles).
- **Action Display** (`Antonio`, 700, `0.96rem`, tracking `0.16em`, uppercase): Primary bone buttons (`.btn.primary`), weathered iron buttons (`.btn.iron`), and `.contact-btn` channels; `.filter-pill` steps to `0.88rem` (`0.14em`) and `.mini-btn` to `0.82rem` (`0.14em`).
- **Typewriter Visor** (`Special Elite`, 400, `0.96rem`): Rotating engineering specialty readout inside `.type-visor`.
- **Typewriter Meta** (`Special Elite`, 400, `0.8rem`, tracking `0.08em`–`0.12em`): `.brand-sub` (`0.78rem`), `.dossier-head`, `.dossier-idx`, `.sh2-meta`, `.sh2-idx` (`0.82rem`), `.sh2-group-label` (`0.78rem`), `.sh3-sync-meta`, `.evidence-banner` (`0.78rem`), `.ledger-head`, and `.ledger-num` (`0.82rem`).
- **Mono Navigation** (`Courier Prime`, 400, `0.8rem`, tracking `0.2em` desktop / `0.76rem` and `0.12em` mobile, uppercase): Top banner section triggers (`Sobre`, `Projetos`, `Contato`).
- **Mono Meta** (`Courier Prime`, 400–700, `0.76rem`, tracking `0.08em`–`0.12em`, `tabular-nums`): Live clock, `[PAL|BR]` box (`0.75rem`, weight 700), hero colophon, sync button (`0.78rem`), dossier/evidence/ledger metadata and stack chips (`0.76rem`–`0.8rem`), and footer colophon (`0.78rem`).

### Named Rules
**The Four-Voice Survival-Horror Cast Rule.** Assign each of the four fonts a non-overlapping narrative role: `Antonio` (700, uppercase) for condensed display headlines, buttons, and titles; `Special Elite` (400) for distressed typewriter memos, subtitles, and index prefixes; `Spectral` (400/600) for literary body prose; and `Courier Prime` (400/700, `tabular-nums`) for topbar navigation, timestamps, `[PAL|BR]` stamps, and repository metadata. Never set multi-sentence prose in `Antonio` or `Special Elite`.

**The Tabular Archive Ledger Rule.** Pair every live clock reading, star count, file counter, repository total, and update date (`00:00:00`, `FILE 01 // AI`, `★ 1`, `OUT 2026`) with `.tabular` (`font-variant-numeric: tabular-nums`) so live ticks and GitHub API syncs never jitter column alignment.

## Layout

A centered `1180px` single-page editorial spread alternating full-bleed dark Otherworld spreads with an interrupted high-key Fog World profile, framed by `2px` hard black transitions (`#1c140e` and `#040302`).

- **Page Container:** `max-width: 1180px` centered with `34px` horizontal gutters on desktop (`18px` at `<=700px`), sitting at `z-index: 4` above photographic plates and vignettes.
- **Fixed PS2 Top Banner:** Full viewport width at `height: 52px` (`50px` at `<=700px`), constraining `.ps2-top-inner` to `1180px` with `20px` flex gaps and `28px` nav spacing (`14px` mobile).
- **Otherworld Hero Spread (`.sh3-hero`):** Full-bleed `min-height: 100vh` (`padding-top: 52px`) arranged as a vertical flex spread with `.hero-stage` (`padding: 54px 0 38px`; `32px 0 28px` mobile) pinned above `.hero-colophon` (`padding: 13px 34px`). Inside `.hero-layout`, an asymmetric two-column grid (`minmax(0, 1.24fr) minmax(0, 0.76fr)`, `50px` gap) pairs the title block, typewriter visor, prose, and CTAs with the right-hand `.sh3-dossier`.
- **Fog World Profile Spread (`#sobre` / `.sh2-fog`):** `112px` vertical padding (`72px` mobile) divided into a full-width bottom-ruled `.sh2-head` (`margin-bottom: 48px`) and an asymmetric two-column `.sh2-grid` (`minmax(0, 1.24fr) minmax(0, 0.76fr)`, `58px` gap). The left bio column splits into `1.12fr / 0.88fr` (`34px` gap) above a `42px / 1fr` numbered focus list; the right `.sh2-stack-col` separates via a `1px` `--sh2-rule` left border (`padding-left: 34px`, `24px` vertical gaps).
- **Otherworld Projects Archive (`#projetos` / `.sh3-projects`):** `112px` vertical padding (`72px` mobile) stacking `.sh3-head`, dashed-border `.sh3-toolbar` (`margin-bottom: 34px`), and a dual-tier `.projects-stack` (`44px` gap): a 3-column `.featured-grid` (`repeat(3, minmax(0, 1fr))`, `24px` gap) above a 5-column `.ledger-row` archive (`60px minmax(0, 1.45fr) 138px 106px auto`, `16px` gap).
- **Otherworld Contact Close (`#contato` / `.sh3-contact`) & Footer:** `118px` vertical padding (`72px` mobile) centering a `max-width: 760px` top-and-bottom ruled `.contact-frame` (`padding: 54px 38px`; `36px 20px` mobile), closed by a `26px` crushed-black `footer`.
- **Responsive Breakpoints:**
  - `<= 1024px`: Single-column `.hero-layout` (`36px` gap) and `.sh2-grid` (`40px` gap, moving `.sh2-stack-col` border from left to top), 2-column `.featured-grid`, 3-column `.ledger-row` (`52px 1fr auto`, hiding language and date columns), and hidden `.brand-sub` and `.top-clock`.
  - `<= 700px`: `18px` gutters, `50px` top banner, hidden `.pal-stamp`, `.rating-dot`, `.dossier-tag`, and decorative `.sh3-title-echo` / `.sh2-title-echo` / `.contact-echo`, `72px` section padding, recentered `.sh2-bg-plate` (`36% center`) and softened `.sh2-bloom-veil`, single-column `.sh2-lead-split`, `.featured-grid`, and `.ledger-row`, and full-width `.contact-btn` rows.

## Elevation & Depth

Depth relies on photographic corrosion plates, heavy directional vignettes, dark interior inset shadows, and fixed analog film layers rather than elevated modern drop cards or frosted blur glass.

- **Layer 0 (`z-index: 0`):** Full-bleed art plates — `.sh3-bg-plate` (`assets/sh3-otherworld.jpg`, `0.78` opacity, `contrast(1.25) brightness(0.84) sepia(0.16)`, subtle pointer drift), `.sh2-bg-plate` (`assets/sh2-fog.jpg`, `0.95` opacity, `contrast(1.04) saturate(1.06)`), `.sh3-projects-bg` (`0.24` opacity), and horizontally mirrored `.sh3-contact-bg` (`0.36` opacity).
- **Layer 1 (`z-index: 1`):** Non-interactive radial/linear vignettes (`.sh3-vignette`, `.sh3-projects-vignette`, `.sh3-contact-vignette`) and `.sh2-bloom-veil` combining high-key center bloom, dark moss edge falloff, `3px` horizontal monitor scanlines, and faint vertical film scratches.
- **Layer 2–4 (`z-index: 2–4`):** Foreground `.container`, crisp titles over blurred ghost echoes, chaotic `.sh2-wire-svg` (`z-index: 3`), and deep-inset dark dossier/evidence/contact frames.
- **Layer 49–50 (`z-index: 49–50`):** Fixed full-viewport `.analog-scratches` (`opacity: 0.16`) and `.analog-grain` (`opacity: 0.11`, `mix-blend-mode: overlay`, inline SVG `feTurbulence` at `baseFrequency="0.92"`).
- **Layer 60 (`z-index: 60`):** Fixed solid `#040302` `.ps2-top` banner anchored cleanly over every scrolled spread.

### Shadow Vocabulary
- **Evidence Dossier Frame:** `inset 0 0 38px rgba(0, 0, 0, 0.92), 0 24px 56px rgba(0, 0, 0, 0.85)` — hollows the right-hand hero memo box like an aged CRT/industrial terminal plate.
- **Corroded Evidence Plate:** `inset 0 0 42px rgba(0, 0, 0, 0.88), 0 18px 44px rgba(0, 0, 0, 0.76)` — darkens plate interiors while grounding featured projects over the rusted steel backdrop.
- **Contact Frame Well:** `inset 0 0 48px rgba(0, 0, 0, 0.92)` — recesses the closing contact box into the crushed-black background.
- **Weathered Iron & Contact Buttons:** `inset 0 0 18px rgba(0, 0, 0, 0.85), 0 8px 22px rgba(0, 0, 0, 0.7)` (`.btn.iron`) and `inset 0 0 18px rgba(0, 0, 0, 0.85)` (`.contact-btn`); `.btn.primary` casts `0 10px 26px rgba(0, 0, 0, 0.78)`.
- **Hero Camera-Shake Smear (`text-shadow`):** `-20px 0 18px rgba(200, 164, 92, 0.56), 22px 0 22px rgba(156, 114, 46, 0.52), -5px 0 3px rgba(240, 233, 218, 0.36), 5px 0 4px rgba(108, 53, 26, 0.65), 0 3px 6px #000000` — recreates *Silent Hill 3*'s horizontal golden-ochre motion blur behind bone-white display letters.
- **Projects & Contact Lateral Smear (`text-shadow`):** `-14px 0 16px rgba(200, 164, 92, 0.46), 14px 0 18px rgba(108, 53, 26, 0.55), 0 2px 6px #000000` on `.sh3-head h2`, expanding to `-22px 0 22px rgba(200, 164, 92, 0.54), 22px 0 24px rgba(156, 114, 46, 0.50), 0 3px 6px #000000` on `.contact-frame h2`.
- **Fog World Bloom Halo (`text-shadow`):** `0 0 18px rgba(242, 246, 232, 0.9)` behind `.sh2-head h2` so condensed charcoal type cuts cleanly against blurred fog photography.

### Named Rules
**The Analog Film-Behind-Content Rule.** Keep all full-bleed artwork plates (`sh3-otherworld.jpg`, `sh2-fog.jpg`), directional vignettes, the `.sh2-bloom-veil` scanline/scratch overlay, and global `.analog-grain` (`0.11`) / `.analog-scratches` (`0.16`) overlays strictly `pointer-events: none` so physical degradation enriches mood without blocking clicks or collapsing text contrast.

## Shapes

Hard-edged `0px` analog archive geometry accented by dashed ochre dividers, `2px` directional bars, chaotic organic wire hairlines, and a single circular PS2 rating badge.

- **Orthogonal `0px` Standard:** Every topbar, button, filter pill, `[PAL|BR]` box, typewriter visor, dossier, evidence plate, stack chip, and `8px × 8px` blood pip uses sharp `0px` corners.
- **Singular Circular Exception (`50%`):** Only `.rating-dot` (`22px × 22px` oxidized-blood `18` circle in `.ps2-top`) uses `border-radius: 50%`, mirroring physical PAL PlayStation 2 age-classification badges.
- **Solid vs. Dashed Hairline Hierarchy:** Major structural frames use `1px solid` rules (`--rule-bone`, `--sh2-ink`, `rgba(200, 164, 92, 0.30–0.44)`), while internal archive subdivisions use `1px dashed` rules (`.dossier-preview-foot`, `.sh2-list li`, `.sh3-toolbar`, `.evidence-meta`, `.ledger-row`, `.projects-empty`) to evoke physical case files and printed ledgers.
- **2px Left Accent Anchor:** Status and live-readout blocks gain directional weight from a `2px` left edge (`.type-visor` in `--rust`, `.sh2-status-memo` in `--sh2-ink`).
- **Analog Graphic Motifs:** Chaotic `.sh2-wire-svg` tangles crossing the Fog World title, `8px × 8px` oxidized-blood registration pips, a split `[PAL|BR]` region stamp, and an 11-bar bone `.barcode` (`15px` tall, `0.72` opacity) in the footer.

## Components

### PS2 Survival-Horror Top Banner, `[PAL|BR]` Stamp & `18` Rating Dot
A fixed crushed-black console header sealing the viewport with weathered bone dividers and physical PAL case markings.
- **Shape & Padding:** Full-width `52px` (`50px` mobile) `#040302` bar with `0 34px` (`0 18px` mobile) padding and `1px solid rgba(212, 202, 183, 0.62)` bottom rule.
- **Color Roles:** Left `.brand-btn` pairs smeared `PRK·071` (`--bone-hi`, `Antonio` `1.25rem`) beside a `1px` bone vertical divider and `ARCHIVE // 2001–2026` (`--bone-ash`, `Special Elite`). Center `.top-nav` renders uppercase `Courier Prime` links (`--bone`) with `1px` `--gold-dirty` underline reveals. Right `.top-right` joins the tabular clock (`--bone-ash`), zero-radius `.pal-stamp` (`1px solid var(--bone)`, inverted `--bone-hi`/`--black` `PAL` and `--black`/`--bone-hi` `BR` at `4px 7px`), and circular `22px` `.rating-dot` (`--blood-oxidized`, `1px solid rgba(240, 233, 218, 0.55)`).
- **States:** `.top-nav button:hover` brightens to `--bone-hi` (`0.18s ease`) and expands its `--gold-dirty` underline via `scaleX(0 -> 1)` (`0.22s var(--ease-raw)`); `:focus-visible` shows a `2px solid #c8a45c` outline (`3px` offset).

### Primary Bone, Weathered Iron, Mini & Contact Buttons
Sharp zero-radius `Antonio` triggers contrasting desaturated bone fill against dark iron surfaces with deep inset shadows.
- **Shape & Padding:** `0px` corners throughout; `.btn` uses `12px 24px` padding, `.contact-btn` uses `13px 24px` (`min-width: 164px`, full-width on `<=700px`), and `.mini-btn` uses `6px 12px` (`0.82rem`).
- **Color Roles:** `.btn.primary` and `.mini-btn.live` fill with `--bone-hi`, `--black` ink, and `1px solid var(--gold-dirty)`. `.btn.iron` (`rgba(12, 9, 7, 0.84)`, `rgba(212, 202, 183, 0.42)` border), `.contact-btn` (`rgba(12, 9, 7, 0.88)`, `rgba(200, 164, 92, 0.46)` border), and default `.mini-btn` (`rgba(16, 12, 9, 0.9)`) render `--bone-hi` text over inset-shadowed iron wells.
- **States:** `.btn.primary:hover` shifts to `--gold-dirty` fill (`--black` ink, `--bone-hi` border) and lifts `-2px`; `.btn.iron:hover` washes in `rgba(108, 53, 26, 0.45)` with `--gold-dirty` border, `#ffffff` ink, and `-2px` lift; `.contact-btn:hover` inverts to `--bone-hi` fill (`--black` ink, `--gold-dirty` border, `-2px` lift); `.mini-btn:hover` and `.mini-btn.live:hover` fill `--gold-dirty` with `--black` ink. Focus uses `2px solid var(--gold-dirty)` (`3px` offset).

### Typewriter Role Visor
A rust-anchored dark analog readout cycling engineering specialties in distressed typewriter ink.
- **Shape & Padding:** `0px` corners, `8px 14px` padding, `min-height: 40px`, `rgba(6, 5, 4, 0.86)` fill framed by `1px` dirty-gold top/bottom rules (`0.34`), `2px solid var(--rust)` left bar, and faint right edge (`0.16`).
- **Color Roles & States:** Pairs `--gold-dirty` `>_` prompt, `--bone-hi` `Special Elite` text (`0.96rem`), and an `8px` `--gold-dirty` block cursor blinking at `0.88s step-end`. Under `prefers-reduced-motion: reduce`, cursor blink and typing loop halt on `desenvolvedor python`.

### Otherworld Evidence Dossier
A right-column hero save-memo selector indexing live GitHub spotlight builds (`JARVIS`, `Kari`, `Ichthus`).
- **Shape & Padding:** `0px` corners, `rgba(9, 7, 6, 0.88)` fill, `1px solid rgba(200, 164, 92, 0.34)`, deep inset shadow. Stacks `.dossier-head` (`12px 18px` rust-to-black gradient with `8px` `.blood-pip`), `.dossier-row` listbox options (`13px 18px`, `44px / 1fr / auto` grid), and `.dossier-preview` (`16px 18px 18px` over `rgba(5, 4, 3, 0.92)` with a dashed ochre footer rule).
- **Color Roles & States:** Indices (`01.`–`03.`) and tags render in `--gold-dirty`, names in `--bone-hi` (`Antonio`), and italic subtitles in `--bone-ash` (`Spectral`). `.dossier-row:hover` and `.dossier-row.active` wash in a rust-to-soot horizontal gradient (`rgba(108, 53, 26, 0.34)` to `rgba(18, 14, 11, 0.85)`).

### Fog World Bio Matrix, Status Memo & Stack Tags
High-key psychological dossier typography and stark ink-bordered mono chips grounded on `#d7dec3`.
- **Shape & Padding:** `.sh2-status-memo` (`16px 18px`, `rgba(240, 244, 228, 0.54)`) uses a `2px solid var(--sh2-ink)` left anchor and `1px` `--sh2-rule` sides. `.sh2-list li` uses `42px / 1fr` rows (`12px 0`, `1px dashed var(--sh2-rule)`). `.sh2-tag` uses sharp `0px` corners (`5px 10px` padding, `7px` wrap gap).
- **Color Roles & States:** Default `.sh2-tag` renders `--sh2-ink` on `rgba(242, 246, 232, 0.72)` with `1px solid rgba(17, 21, 14, 0.34)`, inverting completely to `--sh2-ink` fill and `--sh2-bloom` text on `:hover`. Core technologies (`.sh2-tag.core`: `Python`, `FastAPI`, `React / Vite`) wash in `rgba(156, 165, 120, 0.34)` with `1px solid var(--sh2-ink)` and bold weight (`700`). Focus outlines inside `.sh2-fog` switch to `var(--sh2-ink)`.

### Otherworld Filter Tabs & GitHub Live Sync Toolbar
A dashed-rule control bar switching repository filters (`Todos`, `Destaques`, `Com Demo ao Vivo`) and triggering manual GitHub REST refreshes.
- **Shape & Padding:** `.sh3-toolbar` spans the container above a `1px dashed var(--rule-rust)` divider (`padding-bottom: 16px`, `margin-bottom: 34px`). `.filter-pill` uses `8px 16px` padding (`0px` corners); `.sync-btn` uses `8px 14px` with an inline `13px` refresh icon.
- **Color Roles & States:** Inactive `.filter-pill` renders `--bone-ash` on `rgba(12, 9, 7, 0.82)` (`rgba(200, 164, 92, 0.24)` border), brightening to `--bone-hi` and `--gold-dirty` border on `:hover`, and inverting to `--bone-hi` fill / `--black` ink / `--gold-dirty` border on `.active`. `.sync-btn` uses `--gold-dirty` ink and `rgba(200, 164, 92, 0.42)` border, washing in `rgba(108, 53, 26, 0.42)` with `--bone-hi` ink/border on `:hover` and spinning its SVG (`0.85s linear infinite`) while `.loading`.

### Corroded Evidence Plate & Oxidized Repository Ledger
Dual-tier repository presentation pairing 3-column featured Evidence Plates with a dashed-line 5-column public archive ledger.
- **Shape & Padding:** `.evidence-plate` (`0px` corners, `rgba(11, 8, 6, 0.90)`, `1px solid rgba(200, 164, 92, 0.30)`) stacks a rust-to-sepia `.evidence-banner` (`13px 18px`) over a `20px 20px 22px` body, top/bottom dashed `.evidence-meta`, `3px 8px` `.evidence-tag` chips (first two in `.ochre` `--gold-dirty`), and `.mini-btn` actions. `.ledger-row` (`17px 10px`) separates secondary repositories with `1px dashed rgba(200, 164, 92, 0.20)` inside `.ledger-wrap` (`rgba(8, 6, 5, 0.76)`).
- **States:** `.evidence-plate:hover` lifts `-4px` (`0.22s var(--ease-raw)`) and brightens its border to `--gold-dirty`. `.ledger-row:hover` washes in `rgba(108, 53, 26, 0.22)`. Empty filters render `.projects-empty` (`40px 24px`, `1px dashed var(--rule-rust)`).

### Analog PS2 Back-Cover Colophon Footer
A crushed-black `#040302` closing strip anchored by a bone barcode and oxidized-blood pip.
- **Shape & Padding:** Full-width `26px 0` bar topped by `1px solid rgba(200, 164, 92, 0.28)`, pairing an 11-bar `--bone` `.barcode` (`15px` tall, `0.72` opacity) and `LUIZ GABRIEL // PRK-071` on the left with a `.blood-pip`, copyright, underlined `.link-btn`, and `PAL-BR` code on the right.
- **States:** `.link-btn:hover` shifts from `--bone-hi` to `--gold-dirty`.

## Do's and Don'ts

### Do:
- **Do** preserve the fixed `52px` (`50px` mobile) crushed-black (`#040302`) PS2 top banner with its `1px` bone divider (`rgba(212, 202, 183, 0.62)`), zero-radius `[PAL|BR]` box, and single `22px` circular `18` oxidized-blood `.rating-dot` (`#8c2318`).
- **Do** maintain strict dual-world palette separation: use `--black` (`#040302`), `--void` (`#070605`), `--rust` (`#6c351a`), `--gold-dirty` (`#c8a45c`), and `--bone-hi` (`#f0e9da`) on Otherworld spreads, and switch exclusively to `--sh2-cream` (`#d7dec3`), `--sh2-bloom` (`#e6ebd7`), `--sh2-olive-acid` (`#9ca578`), `--sh2-moss-dark` (`#343d29`), `--sh2-ink` (`#11150e`), and `--sh2-body` (`#252c1f`) inside `#sobre`.
- **Do** enforce `0px` orthogonal corners across all buttons, plates, tags, visors, dossiers, and blood pips, keeping `border-radius: 50%` restricted solely to `.rating-dot`.
- **Do** keep each font locked to its narrative voice: `Antonio` for condensed uppercase display/actions, `Special Elite` for distressed typewriter memos/visors, `Spectral` for Portuguese reading prose, and tabular `Courier Prime` (`font-variant-numeric: tabular-nums`) for navigation, clocks, tags, and archive counts.
- **Do** confine `#8c2318` (`--blood-oxidized`) to `8px × 8px` `.blood-pip` registration marks and the `22px` `.rating-dot`, and confine horizontal dirty-gold/rust camera-shake `text-shadow` smears to display headings and plate titles.
- **Do** keep all photographic plates (`assets/sh3-otherworld.jpg`, `assets/sh2-fog.jpg`), vignettes, `.sh2-bloom-veil`, `.sh2-wire-svg`, `.analog-grain` (`0.11`), and `.analog-scratches` (`0.16`) strictly `pointer-events: none`, and honor `prefers-reduced-motion: reduce` for hero drift, title tremor, typing loops, cursor blink, and smooth scroll.

### Don't:
- **Don't** reintroduce rejected spectral-cobalt/glacial-mint palettes, frosted `backdrop-filter` glass cards, rounded SaaS pills, Win98 beveled windows, or spinning WebGL chrome widgets.
- **Don't** leak dirty-gold (`#c8a45c`), rust (`#6c351a`), or bone-white (`#f0e9da`) text onto the `#d7dec3` Fog World spread, or drop `:focus-visible` contrast by omitting the `.sh2-fog :focus-visible` `--sh2-ink` override.
- **Don't** use `Antonio` or `Special Elite` for multi-sentence body paragraphs, or set readable archive metadata below `0.75rem` (`12px`).
- **Don't** apply `border-radius` to buttons, evidence plates, filter tabs, or stack chips, and don't add saturated outer neon glows around interactive controls.
- **Don't** animate layout-reflowing properties (`padding-left`, `width`, `height`) or `transition: all`; prefer compositor-safe `transform`, `opacity`, `background`, `color`, and `border-color` transitions with `var(--ease-raw)` (`cubic-bezier(0.22, 1, 0.36, 1)`).
- **Don't** fabricate project metrics, star counts, or demos; every Evidence Dossier option, Evidence Plate, and Ledger Row must bind to live GitHub REST sync, `repos.json`, or verified `FALLBACK_REPOS`.
