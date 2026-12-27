---
name: "Luiz Gabriel — PRK-071"
description: "Dual-polarity 2000–2003 PlayStation 2 cover-art editorial system pairing a jet-black PAL banner and spectral-cobalt noir spreads with a clinical glacial-mint Phase Paradox light spread."
colors:
  cobalt-deep: "#0e2356"
  cobalt: "#2258d6"
  cobalt-mist: "#7eb2ff"
  mint-mist: "#7be9d8"
  mint-deep: "#0c7267"
  phase-mint-tint: "rgba(91, 220, 200, 0.18)"
  crimson: "#e03b2a"
  black: "#000000"
  void: "#05070c"
  pearl: "#f3f6fa"
  pure-white: "#ffffff"
  silver: "#c9d2df"
  ash: "#8f9cad"
  glass-panel: "rgba(8, 13, 24, 0.72)"
  hairline-dark: "rgba(243, 246, 250, 0.2)"
  hairline-strong: "rgba(243, 246, 250, 0.42)"
  phase-ground: "#f3f6f7"
  phase-ink: "#10161e"
  phase-body: "#2c3746"
  phase-muted: "#536274"
  phase-rule: "rgba(16, 22, 30, 0.16)"
typography:
  display:
    fontFamily: "'Michroma', sans-serif"
    fontSize: "clamp(2.1rem, 4.35vw, 3.65rem)"
    fontWeight: 400
    lineHeight: 1.12
    letterSpacing: "0.14em"
  display-sub:
    fontFamily: "'Jura', sans-serif"
    fontSize: "clamp(1rem, 1.85vw, 1.48rem)"
    fontWeight: 400
    letterSpacing: "0.34em"
  headline-phase:
    fontFamily: "'Jura', sans-serif"
    fontSize: "clamp(2.1rem, 4.2vw, 3.25rem)"
    fontWeight: 300
    letterSpacing: "0.28em"
  headline-noir:
    fontFamily: "'Michroma', sans-serif"
    fontSize: "clamp(1.85rem, 3.6vw, 2.75rem)"
    fontWeight: 400
    letterSpacing: "0.18em"
  title:
    fontFamily: "'Michroma', sans-serif"
    fontSize: "1.25rem"
    fontWeight: 400
    letterSpacing: "0.08em"
  subhead:
    fontFamily: "'Jura', sans-serif"
    fontSize: "0.92rem"
    fontWeight: 600
    letterSpacing: "0.22em"
  body:
    fontFamily: "'Barlow', sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.62
  nav-action:
    fontFamily: "'Jura', sans-serif"
    fontSize: "0.84rem"
    fontWeight: 600
    letterSpacing: "0.2em"
  mono-visor:
    fontFamily: "'JetBrains Mono', monospace"
    fontSize: "0.94rem"
    fontWeight: 400
  mono-meta:
    fontFamily: "'JetBrains Mono', monospace"
    fontSize: "0.75rem"
    fontWeight: 500
    letterSpacing: "0.14em"
    fontFeature: "tnum"
rounded:
  none: "0px"
spacing:
  xs: "8px"
  sm: "14px"
  md: "18px"
  lg: "24px"
  xl: "36px"
  2xl: "52px"
  section-mobile: "72px"
  section: "108px"
components:
  ps2-banner:
    backgroundColor: "{colors.black}"
    textColor: "{colors.silver}"
    height: "52px"
    padding: "0 36px"
  pal-box:
    backgroundColor: "{colors.black}"
    textColor: "{colors.pure-white}"
    typography: "{typography.mono-meta}"
    rounded: "{rounded.none}"
    padding: "4px 8px"
  button-primary:
    backgroundColor: "{colors.pearl}"
    textColor: "{colors.black}"
    typography: "{typography.nav-action}"
    rounded: "{rounded.none}"
    padding: "13px 26px"
  button-primary-hover:
    backgroundColor: "{colors.pure-white}"
  button-hairline:
    backgroundColor: "rgba(5, 9, 18, 0.56)"
    textColor: "{colors.pearl}"
    typography: "{typography.nav-action}"
    rounded: "{rounded.none}"
    padding: "13px 26px"
  button-hairline-hover:
    backgroundColor: "rgba(243, 246, 250, 0.14)"
    textColor: "{colors.pure-white}"
  contact-button:
    backgroundColor: "rgba(5, 8, 16, 0.72)"
    textColor: "{colors.pearl}"
    typography: "{typography.nav-action}"
    rounded: "{rounded.none}"
    padding: "13px 24px"
    width: "164px"
  contact-button-hover:
    backgroundColor: "{colors.pearl}"
    textColor: "{colors.black}"
  role-visor:
    textColor: "#eef4fa"
    typography: "{typography.mono-visor}"
    rounded: "{rounded.none}"
    padding: "6px 0 6px 14px"
    height: "34px"
  hero-index-rail:
    backgroundColor: "{colors.glass-panel}"
    textColor: "{colors.silver}"
    rounded: "{rounded.none}"
  disc-plate:
    backgroundColor: "rgba(9, 14, 26, 0.84)"
    textColor: "{colors.silver}"
    rounded: "{rounded.none}"
    padding: "22px 22px 24px"
  filter-pill:
    backgroundColor: "transparent"
    textColor: "{colors.ash}"
    rounded: "{rounded.none}"
    padding: "8px 16px"
  filter-pill-active:
    backgroundColor: "{colors.pearl}"
    textColor: "{colors.black}"
  phase-tag:
    backgroundColor: "rgba(255, 255, 255, 0.76)"
    textColor: "{colors.phase-ink}"
    rounded: "{rounded.none}"
    padding: "5px 11px"
  phase-tag-core:
    backgroundColor: "{colors.phase-mint-tint}"
    textColor: "#083d37"
---

# Design System: Luiz Gabriel — PRK-071

## Overview

**Creative North Star: "PS2 Cover Art Editorial (2000–2003)"**

Every section behaves like a high-craft physical PlayStation 2 PAL box sleeve and manual booklet from 2000–2003, anchored at the viewport top by a jet-black (`#000000`) console banner, a razor-sharp `1px` white separator, and a split `[PAL|BR]` region stamp. The page alternates intentionally between two photographic polarities drawn directly from four reference sleeves: nocturnal atmospheric spreads (`Project ZERO`, `Dead or Alive 2`, `Silent Hill 3`) bathed in spectral cobalt bloom, vertical fluted-glass ribs, and fine 35mm film grain, contrasted against a clinical, luminous `Phase Paradox` light spread (`#f3f6f7`) etched with glacial seafoam-mint wireframe mist and Swiss-strict hairline rules.

This system explicitly rejects the previously attempted Win98 beveled-window purple-gradient build, liquid-chrome 3D widgets, decorative `_ □ ×` chrome buttons, neon SaaS pill cards, and rounded container clichés. Print-editorial restraint replaces chrome ornament: sharp `0px` corners, wide-tracked `Michroma` and `Jura` titling, crisp `1px` hairline dividers, and a single `7px`–`8px` crimson micro-stamp (`#e03b2a`) guide recruiters cleanly from the hero Disc Index rail through live-synced GitHub projects and contact channels.

**Key Characteristics:**
- Iconic jet-black (`#000000`) fixed `52px` PlayStation 2 header banner sealed by a `1px` white bottom rule (`rgba(255, 255, 255, 0.86)`) and an inverted `[PAL|BR]` monochrome box.
- Dual-polarity editorial rhythm: nocturnal cobalt-void spreads (`#05070c` with `#0e2356` / `#2258d6` spectral blooms) sandwiching a clinical `Phase Paradox` white-glacial spread (`#f3f6f7` with `#10161e` ink and `#0c7267` deep mint accents).
- Atmospheric print finishes layered behind zero-radius hairline grids: DOA2 vertical fluted-glass ribs (`18px` hero, `28px` projects), frosted cobalt title bands (`backdrop-filter: blur(6px)`), translucent seafoam wireframe backdrop (`#sobre`), and fixed `5.5%` 35mm SVG fractal-noise film grain.
- Four-font typographic discipline uniting `Michroma` extended display, wide-tracked `Jura` subheads and actions, `Barlow` reading prose, and `JetBrains Mono` tabular colophon metadata.
- Singular `7px`–`8px` square crimson registration marks (`#e03b2a`) punctuating major editorial anchors without competing against the cobalt-and-mint spectrum.

## Colors

A disciplined dual-polarity palette pairing nocturnal spectral cobalt (`#0e2356` / `#2258d6`) and glacial mint (`#7be9d8`) against abyssal dark spreads, inverted into crisp charcoal ink (`#10161e`) and clinical deep mint (`#0c7267`) on a luminous white-mist paper plane, punctuated by a tiny crimson registration stamp (`#e03b2a`).

### Primary
- **Cobalt Deep** (`#0e2356` / `--cobalt-deep`): Deep nocturnal blue wash driving the frosted `.doa-title-band` (`rgba(14, 35, 86, 0.42)`), featured `.disc-plate-banner` header gradient (`0.86`), and closing `.contact-scrim` radial aura (`0.34`).
- **Spectral Cobalt** (`#2258d6` / `--cobalt`): Luminous `Project ZERO` spectral halo powering `.hero-title` vertical text bloom (`0.72`–`0.78`), `.noir-projects` ambient radial glow (`0.22`), `.noir-head h2` and `.contact-box h2` light bleed, and hover washes on `.rail-item` (`0.28`) and `.manual-row` (`0.14`).
- **Cobalt Mist** (`#7eb2ff` / `--cobalt-mist`): Icy cobalt highlight reserved for the `>_` terminal prompt inside `.role-visor`.

### Secondary
- **Glacial Mint Mist** (`#7be9d8` / `--mint-mist`): High-luminance seafoam accent across dark spreads: `PRK071` wordmark numerals, nav underline reveals, global `:focus-visible` outlines (`2px solid`), text caret, `.role-visor` left border and cursor, `.btn.primary:hover` border, disc indices, `.sync-btn` ink/border, featured subtitles, accent tags, and footer link hover.
- **Clinical Mint Deep** (`#0c7267` / `--mint-deep`): High-contrast dark seafoam accent calibrated for the light `Phase Paradox` spread: `2px` `.phase-status-note` left accent bar, `01`–`04` `.phase-idx` row numbers, and `.phase-tag.core` border (`rgba(12, 114, 103, 0.45)`).
- **Phase Mint Tint** (`rgba(91, 220, 200, 0.18)` / `--phase-mint-tint`): Translucent glacial wash marking core stack tags (`.phase-tag.core`: `Python`, `FastAPI`, `React / Vite`, paired with `#083d37` ink) on the clinical light spread.

### Tertiary
- **Silent Hill Crimson** (`#e03b2a` / `--crimson`): Surgical editorial micro-stamp rendered exclusively as `7px × 7px` (`.rail-dot`) or `8px × 8px` (`.crimson-mark`) unrounded squares anchoring the Disc Index header, hero colophon, Status subhead, Projects sync status, and footer colophon.

### Neutral
- **Pure Banner Black** (`#000000` / `--black`): Solid PlayStation 2 top banner bar, `#contato` base ground, footer bar, scrollbar track, `.pal-box` code fill, and inverted high-contrast ink on pearl buttons and active filter pills.
- **Noir Void** (`#05070c` / `--void`): Primary dark document ground (`html`, `body`, `.hero`, `.noir-projects`).
- **Pearl Ink** (`#f3f6fa` / `--pearl`): Primary cool-white ink on dark spreads, solid fill for `.btn.primary`, `.filter-pill.active`, `.mini-btn.live`, hovered `.contact-btn`, and footer barcode bars.
- **Pure White** (`#ffffff`): Peak contrast ink for the `PRK071` banner wordmark, `[PAL|BR]` box framing and inverted region fill, noir section headings, hovered primary CTA fill, and active hover text peaks.
- **Silver Copy** (`#c9d2df` / `--silver`): Primary long-form reading ink across dark spreads (navigation links, hero description, Disc Index preview copy, project summaries, colophon metadata, and contact text).
- **Ash Metadata** (`#8f9cad` / `--ash`): De-emphasized slate-grey for secondary labels (`PORTFOLIO EDITION`, live clock, rail subtitles, repository update dates, inactive filter pills, and footer colophon text).
- **Frosted Panel Glass** (`rgba(8, 13, 24, 0.72)` / `--glass-panel`): Translucent dark housing for `.hero-index-rail` paired with `backdrop-filter: blur(12px)`.
- **Hairline Dark** (`rgba(243, 246, 250, 0.2)` / `--hairline-dark`): Subtle `1px` perimeter rules on the Disc Index rail, empty-state panels, and subtle card boundaries.
- **Hairline Strong** (`rgba(243, 246, 250, 0.42)` / `--hairline-strong`): High-clarity `1px` editorial rules framing `.noir-head`, `.manual-index`, `.contact-box`, and hairline/contact buttons.
- **Clinical Phase Ground** (`#f3f6f7` / `--phase-ground`): Luminous cool-white background of the `Phase Paradox` `#sobre` spread, layered beneath the translucent seafoam wireframe artwork plate (`ps2-phase-mist.jpg` at `0.92` opacity).
- **Clinical Phase Ink** (`#10161e` / `--phase-ink`): Primary deep charcoal ink for the `#sobre` display heading, `1px` header divider, subheadings, and default `.phase-tag` labels.
- **Clinical Phase Body** (`#2c3746` / `--phase-body`): Comfortable dark slate reading ink for biographical paragraphs and numbered focus items on `#f3f6f7`.
- **Clinical Phase Muted** (`#536274` / `--phase-muted`): Technical grey-slate for `PROFILE // FULLSTACK & AI`, revision stamps, and stack group labels (`Core & Web`, `IA Local & Voz`, `Automação & Infra`).
- **Clinical Phase Rule** (`rgba(16, 22, 30, 0.16)` / `--phase-rule`): Crisp `1px` hairline separating bio sections, focus list rows, and the right-hand stack matrix on the light spread.

### Named Rules
**The Dual-Polarity Spread Rule.** Dark noir spreads (`#05070c` / `#000000`) use cool pearl-and-silver inks (`#f3f6fa`, `#c9d2df`) with luminous mint (`#7be9d8`) and spectral cobalt (`#2258d6`) accents, while the clinical `Phase Paradox` light spread (`#f3f6f7`) strictly switches to charcoal-slate inks (`#10161e`, `#2c3746`, `#536274`) and deep seafoam mint (`#0c7267`). Never place luminous `#7be9d8` text or dark-spread silver inks directly on `#f3f6f7`; audit by verifying every light-spread element uses `--phase-*` or `--mint-deep` tokens.

**The Crimson Micro-Stamp Rule.** Reserve `#e03b2a` (`--crimson`) exclusively for `7px`–`8px` square editorial registration markers (`.rail-dot`, `.crimson-mark`) placed at most once per major header or colophon bar. Never apply crimson to button fills, large borders, or body typography so it retains its physical PS2 sleeve-stamp authority.

**The Spectral Bloom Boundary Rule.** Confine soft `#2258d6` (`--cobalt`) luminous glows strictly to display headings (`.hero-title`, `.noir-head h2`, `.contact-box h2`) and background atmosphere (`.noir-projects`, `.contact-scrim`). Keep body prose, metadata tables, and interactive buttons completely free of colored outer box-glows.

## Typography

**Display / Subhead / Body / Label-Mono Fonts:** `Michroma` (400) delivers wide-stance, futuristic 2001 console display typography for the hero name, brand wordmark, noir headings, and project titles; `Jura` (300, 400, 500, 600, 700) provides geometric, ultra-wide-tracked editorial elegance for the clinical section header, subheads, navigation, and uppercase buttons; `Barlow` (300, 400, 500, 600) anchors effortless Portuguese reading prose; `JetBrains Mono` (400, 500) enforces tabular precision across disc indices, timestamps, `[PAL|BR]` stamps, and stack chips.

### Hierarchy
- **Display** (`Michroma`, 400, `clamp(2.1rem, 4.35vw, 3.65rem)`, line-height `1.12`, tracking `0.14em` desktop / `0.08em` mobile, uppercase, `text-wrap: balance`): Hero primary title (`LUIZ GABRIEL`) in `#f6f9ff` with vertical `Project ZERO` spectral cobalt bloom.
- **Display Subtitle** (`Jura`, 400, `clamp(1rem, 1.85vw, 1.48rem)`, tracking `0.34em` desktop / `0.2em` mobile, uppercase): Secondary surname lockup (`DE ANDRADE SOUZA`) in pale glacial mint (`#a9f5ea`) set directly beneath the display title.
- **Headline — Clinical Phase** (`Jura`, 300, `clamp(2.1rem, 4.2vw, 3.25rem)`, tracking `0.28em` desktop / `0.16em` mobile, uppercase, `text-wrap: balance`): Light-spread section heading (`SOBRE MIM`) in `--phase-ink`, echoing `Phase Paradox` cover titling.
- **Headline — Noir** (`Michroma`, 400, `clamp(1.85rem, 3.6vw, 2.75rem)`, tracking `0.18em`, uppercase, `text-wrap: balance`): Dark-spread section title (`PROJETOS`); the closing contact callout (`.contact-box h2`) scales slightly softer (`clamp(1.75rem, 3.6vw, 2.75rem)`, `0.14em` tracking) with split pearl-and-cobalt lateral halo.
- **Title** (`Michroma`, 400, `1.25rem`, tracking `0.08em`, `overflow-wrap: anywhere`): Featured project disc-plate headings (`JARVIS`, `Kari`, `Ichthus`), paired with a `0.8rem` `Jura` (500, `0.18em` tracking) uppercase mint subtitle; secondary `.manual-name` rows step down to `0.96rem` (`0.06em`) and `.rail-name` items to `0.86rem` (`0.08em`).
- **Subhead** (`Jura`, 600, `0.92rem`, tracking `0.22em`, uppercase): Clinical spread block titles (`QUEM SOU EU`, `STATUS`, `FOCO TÉCNICO`, `STACK & HABILIDADES`).
- **Body** (`Barlow`, 400, `1rem` / `16px`, line-height `1.62`): Document default reading text (`1.05rem` in hero lead capped at `58ch`, `1.02rem` in clinical bio capped at `62ch`, `0.94rem` inside featured plates, `0.9rem` 2-line clamped in manual rows).
- **Nav & Action Label** (`Jura`, 600, `0.84rem`, tracking `0.2em`, uppercase): Primary, hairline, and contact buttons; topbar `.ps2-nav button` uses `Jura` 500 at `0.82rem` (`0.22em` tracking; `0.75rem` / `0.12em` mobile), `.filter-pill` uses `0.78rem` (`0.18em`), and `.mini-btn` uses `0.75rem` (`0.14em`).
- **Mono Visor** (`JetBrains Mono`, 400, `0.94rem`): Rotating engineering role phrase inside `.role-visor`.
- **Mono Meta** (`JetBrains Mono`, 400–500, `0.75rem`, tracking `0.08em`–`0.14em`, `tabular-nums`): Live clock, `[PAL|BR]` region stamp, Disc Index numbers (`01`–`03`), hero colophon, sync counters, `.sync-btn`, disc tags, manual track numbers (`0.78rem`), skill chips (`0.78rem`), and footer colophon.

### Named Rules
**The Wide-Tracked Editorial Voice Rule.** Pair extended `Michroma` display titles (`0.08em`–`0.18em` tracking) exclusively with wide-tracked uppercase `Jura` subheads and controls (`0.14em`–`0.34em`), while keeping multi-sentence `Barlow` prose at natural `0em` tracking and `50ch`–`62ch` line measures.

**The Tabular Colophon Rule.** Every ticking clock, disc number, repository total, star count, and push date (`00:00:00`, `DISC 01 // AI`, `01`–`04`, `UPD OUT 2026`) must use `JetBrains Mono` with `font-variant-numeric: tabular-nums` (`.tabular`) so live updates and sync refreshes never shift surrounding columns.

## Layout

An editorial `1220px` single-page spread layout alternating full-bleed photographic noir bands with a luminous white-mist paper section, separated cleanly by `1px` edge-to-edge rules.

- **Page Container:** Centered `max-width: 1220px` with `36px` horizontal padding on desktop (`18px` at `<=700px`), sitting at `z-index: 3` above full-bleed cover photography and scrims.
- **Fixed PS2 Top Banner:** Spans `100%` viewport width at `height: 52px` (`50px` below `700px`), constraining `.ps2-banner-inner` to `1220px` with `20px` flex gaps and `28px` nav spacing (`14px` mobile).
- **Hero Cover-Art Spread:** Full-bleed `min-height: 100vh` (`padding-top: 52px`), structured as a vertical flex spread with `.hero-stage` (`padding: 56px 0 36px`) above a pinned `.hero-colophon` bar (`13px 36px`). Inside `.hero-layout`, an asymmetric two-column grid (`minmax(0, 1.32fr) minmax(0, 0.68fr)`, `52px` gap) pairs the left frosted title band, role visor, prose, and CTAs with the right-margin monochrome Disc Index rail.
- **Clinical Light Spread (`#sobre`):** Generous `108px` vertical padding (`72px` mobile) divided into a full-width header (`.phase-head`, `margin-bottom: 48px`) and an asymmetric two-column grid (`minmax(0, 1.25fr) minmax(0, 0.75fr)`, `64px` gap). The left bio column splits its lead into `1.15fr / 0.85fr` (`36px` gap) above a `44px / 1fr` numbered focus matrix; the right stack column separates via a `1px` vertical `--phase-rule` (`padding-left: 36px`).
- **Noir Projects Archive (`#projetos`):** `108px` vertical padding (`72px` mobile) housing a ruled header, a filter-and-sync toolbar (`.noir-toolbar`), and a dual-tier catalog separated by `44px` gaps: a 3-column featured grid (`repeat(3, minmax(0, 1fr))`, `24px` gap) above a 5-column PS2 manual tracklist (`64px minmax(0, 1.45fr) 136px 104px auto`, `18px` gap).
- **Noir Contact Close (`#contato`) & Back-Cover Footer:** `112px` vertical padding (`72px` mobile) centering a `max-width: 760px` top-and-bottom ruled frosted panel (`padding: 52px 40px`; `36px 20px` mobile), followed by a compact `26px` jet-black colophon footer.
- **Responsive Breakpoints:**
  - `<= 1024px`: Single-column `.hero-layout` (`36px` gap) and `.phase-grid` (`44px` gap, moving the stack border from left to top), 2-column `.featured-grid`, compact 3-column `.manual-row` (`56px 1fr auto`, hiding language and date columns), and hidden `.ps2-edition` and `.ps2-clock`.
  - `<= 700px`: `18px` gutters, `50px` banner, hidden `[PAL|BR]` box, `72px` section padding, single-column `.phase-lead-split`, `.featured-grid`, and `.manual-row`, full-width `.contact-btn` rows, and hidden `.rail-tag` column.

## Elevation & Depth

Depth is achieved through photographic cover layering, vertical fluted-glass optical ribs, frosted hairline planes, and subtle dark drop shadows — with zero 3D bevels or elevated SaaS cards.

- **Layer 0 (`z-index: 0`):** Full-bleed photographic art plates (`.hero-art-img` with subtle pointer parallax, `.phase-bg-img` at `0.92` opacity, and mirrored `.contact-bg-img` at `0.26` opacity).
- **Layer 1 (`z-index: 1`):** Non-interactive directional dark scrims and vertical fluted-glass ribs (`.hero-fluted-glass`, `.noir-projects::before`, `.contact-scrim`) ensuring effortless foreground readability over photography.
- **Layer 3 (`z-index: 3`):** Foreground `.container`, frosted title bands (`blur(6px)`), contact box (`blur(8px)`), and Disc Index rail (`blur(12px)`).
- **Layer 40 (`z-index: 40`):** Fixed `.film-grain` overlay (`pointer-events: none`, `opacity: 0.055`, `mix-blend-mode: overlay`) rendering an inline SVG `feTurbulence` 35mm print texture across the viewport.
- **Layer 60 (`z-index: 60`):** Fixed solid-black `.ps2-banner` cleanly slicing the top of every scrolled spread with a `1px` crisp white edge.

### Shadow Vocabulary
- **Disc Index Rail Grounding:** `0 24px 60px rgba(0, 0, 0, 0.65)` — floats the frosted right-margin spotlight index over the hero photography.
- **Featured Disc-Plate Hover:** `0 22px 48px rgba(0, 0, 0, 0.68)` — pairs with a `-4px` vertical lift and `rgba(243, 246, 250, 0.65)` hairline brightening.
- **Primary Pearl Button:** `0 10px 28px rgba(0, 0, 0, 0.55)` — separates the solid pearl CTA cleanly against dark cover photography.
- **Hero Spectral Cobalt Bloom (`text-shadow`):** `0 -8px 24px rgba(34, 88, 214, 0.72), 0 10px 28px rgba(34, 88, 214, 0.78), 0 2px 6px rgba(0, 0, 0, 0.85)` — recreates `Project ZERO`'s vertical luminous cobalt bleed behind crisp white display letters.
- **Noir Section Headline Glow (`text-shadow`):** `0 6px 24px rgba(34, 88, 214, 0.45)` — echoes the hero cobalt aura softly on `PROJETOS`.
- **Contact Split Spectral Halo (`text-shadow`):** `-14px 0 28px rgba(243, 246, 250, 0.32), 14px 0 28px rgba(34, 88, 214, 0.48)` — casts an asymmetric pearl-left, cobalt-right photographic edge glow behind `BORA TROCAR UMA IDEIA?`.

### Named Rules
**The Atmosphere-Behind-Hairlines Rule.** Every photographic backdrop, fluted-glass streak, radial ambient glow, and 35mm film grain layer must stay strictly `pointer-events: none` beneath foreground hairlines and glass scrims so texture enriches mood without ever obscuring text contrast or intercepting clicks.

## Shapes

Razor-sharp `0px` print-editorial geometry derived directly from physical PS2 sleeve layouts and instruction manuals.

- **Zero Radius Everywhere:** Every banner, button, filter pill, `[PAL|BR]` box, Disc Index rail, project plate, tag chip, and crimson square carries strict `0px` corners (no `border-radius` declarations exist anywhere in the stylesheet).
- **1px Hairline Architecture:** Structural boundaries rely on crisp `1px` rules — `rgba(255, 255, 255, 0.86)` under the PlayStation 2 banner, `#10161e` under the clinical section header, `--hairline-strong` framing the frosted title band, noir headers, and contact box, and `--phase-rule` subdividing the clinical bio matrix.
- **2px Vertical Accent Rules:** Editorial callouts use a single left-edge `2px` bar rather than enclosed boxes (`.role-visor` in `--mint-mist`, `.phase-status-note` in `--mint-deep`).
- **Optical Fluted Glass & Print Glyphs:** Repeating `1px` vertical translucent ribs every `18px` (hero) and `28px` (projects) evoke `Dead or Alive 2`'s motion-blurred architectural glass; the topbar mounts a split monochrome `[PAL|BR]` region stamp; `7px`–`8px` crimson squares act as print registration marks; the footer concludes with an 11-bar monochrome barcode glyph (`15px` tall).

## Components

### PlayStation 2 Top Banner & `[PAL|BR]` Region Stamp
An iconic jet-black console header slicing the top of the viewport with zero translucency and crisp monochrome precision.
- **Shape & Padding:** Full-width `52px` (`50px` mobile) solid `#000000` bar with `0 36px` (`0 18px` mobile) inner padding and a `1px solid rgba(255, 255, 255, 0.86)` bottom edge.
- **Color Roles:** Left `.ps2-brand` pairs `PRK` (`#ffffff`) and `071` (`--mint-mist`) in `Michroma` (`0.92rem`, `0.22em`) beside a `1px` vertical rule and `PORTFOLIO EDITION` (`--ash`). Center `.ps2-nav` uses uppercase `Jura` (`0.82rem`, `--silver`) with a `1px` `--mint-mist` bottom bar. Right `.ps2-region-group` pairs the tabular `--ash` clock with `.pal-box` (`1px solid #ffffff`, inverted `#ffffff` / `#000000` `PAL` half and `#000000` / `#ffffff` `BR` half, `4px 8px` / `4px 7px` padding).
- **States:** Nav button `:hover` transitions text to `#ffffff` (`0.18s ease`) and expands its bottom mint underline from `scaleX(0)` to `scaleX(1)` (`0.24s var(--ease-expo)`); `:focus-visible` shows a `2px solid #7be9d8` outline (`3px` offset).

### Primary Pearl, Hairline Glass, Mini & Contact Buttons
Sharp zero-radius uppercase editorial triggers relying on high-contrast monochrome inversion rather than chrome gradients.
- **Shape & Padding:** `0px` corners across all variants; `.btn` uses `13px 26px` padding, `.contact-btn` uses `13px 24px` (`min-width: 164px`, full-width on `<=700px`), and `.mini-btn` uses compact `6px 12px` padding.
- **Color Roles:** `.btn.primary` and `.mini-btn.live` invert to solid `--pearl` (`#f3f6fa`) with `#000000` ink. `.btn.hairline` (`rgba(5, 9, 18, 0.56)` + `blur(8px)`), `.contact-btn` (`rgba(5, 8, 16, 0.72)`), and default `.mini-btn` (`transparent`) render `--pearl` labels framed by `1px solid var(--hairline-strong)`.
- **States:** `.btn.primary:hover` shifts fill to `#ffffff`, border to `--mint-mist`, and lifts `-2px`; `.btn.hairline:hover` washes in `rgba(243, 246, 250, 0.14)` with `#ffffff` border/ink and `-2px` lift; `.contact-btn:hover` and `.mini-btn:hover` invert fully to `--pearl` fill with `#000000` ink (`.mini-btn.live:hover` shifts to solid `--mint-mist`). Global `:focus-visible` renders a `2px solid #7be9d8` outline (`3px` offset).

### DOA2 Frosted Title Band & CLI Role Visor
A translucent cobalt-tinted editorial title band paired with an unboxed left-ruled terminal role readout.
- **Shape & Padding:** `.doa-title-band` spans `100%` of the left hero column (`padding: 24px 0 22px`), bounded strictly top and bottom by `1px solid rgba(255, 255, 255, 0.34)` over a horizontal fading cobalt wash (`backdrop-filter: blur(6px)`). `.role-visor` sits beneath with `padding: 6px 0 6px 14px`, `min-height: 34px`, and a `2px solid var(--mint-mist)` left border.
- **Color Roles & States:** `.role-visor` pairs `--cobalt-mist` `>_` prompt, `#eef4fa` mono text (`0.94rem`), and a `7px` `--mint-mist` cursor blinking at `0.9s step-end`. Under `prefers-reduced-motion: reduce`, blinking and typing loops pause on `desenvolvedor python`.

### Monochrome Disc Index Rail
A right-margin `Phase Paradox`-inspired interactive spotlight selector surfacing featured GitHub projects above the fold.
- **Shape & Padding:** `0px` corners, `1px solid var(--hairline-dark)`, `--glass-panel` fill (`blur(12px)`). Contains `.rail-head` (`12px 18px` with `7px` crimson square dot), `.rail-item` track buttons (`14px 18px`, 3-column grid `36px / 1fr / auto`), and `.rail-preview` (`16px 18px 18px` over `rgba(3, 5, 10, 0.76)`).
- **Color Roles & States:** Track numbers render in `--mint-mist`, names in `#ffffff` (`Michroma`), subtitles in `--ash`, and tags in `--silver`. `.rail-item:hover` and `.rail-item.active` apply a translucent cobalt-to-mint horizontal wash and nudge `padding-left` from `18px` to `22px` (`0.2s var(--ease-expo)`).

### Clinical Phase Paradox Bio Matrix & Stack Tags
Light-mode editorial typography and crisp mono skill chips grounded on the `#f3f6f7` spread.
- **Shape & Padding:** `.phase-list li` arranges `44px / 1fr` numbered rows (`13px 0` padding, `1px` `--phase-rule` dividers). `.phase-tag` renders sharp `0px` chips (`5px 11px` padding, `8px` wrap gap).
- **Color Roles & States:** Default `.phase-tag` uses translucent white (`rgba(255, 255, 255, 0.76)`), `1px solid rgba(16, 22, 30, 0.24)`, and `--phase-ink` text, sharpening to `#ffffff` and `--phase-ink` border on `:hover`. Core technologies (`.phase-tag.core`) carry `--phase-mint-tint` fill, `rgba(12, 114, 103, 0.45)` border, and `#083d37` medium-weight ink.

### Noir Filter Tabs & GitHub Live Sync Toolbar
A minimal hairline control bar switching repository filters (`Todos`, `Destaques`, `Com Demo ao Vivo`) and triggering manual GitHub API refreshes.
- **Shape & Padding:** `.noir-toolbar` aligns tabs and sync control across a single bottom-ruled row (`padding-bottom: 16px`, `margin-bottom: 34px`). `.filter-pill` uses `8px 16px` padding (`0px` corners); `.sync-btn` uses `8px 14px` with an inline `13px` refresh icon.
- **Color Roles & States:** Inactive `.filter-pill` is transparent with `--ash` text and `rgba(243, 246, 250, 0.18)` border, shifting to `#ffffff` / `--hairline-strong` on `:hover`, and inverting to `--pearl` fill with `#000000` ink on `.active`. `.sync-btn` displays `--mint-mist` text and `rgba(123, 233, 216, 0.38)` border, washing in `rgba(123, 233, 216, 0.12)` with `#ffffff` ink on `:hover`, and spinning its SVG (`0.85s linear infinite`) during `.loading`.

### Featured Disc-Sleeve Plate & Manual Tracklist Row
Dual-tier repository presentation pairing atmospheric 3-column disc plates for featured builds with a hairline 5-column PS2 manual index for remaining public repositories.
- **Shape & Padding:** `.disc-plate` (`0px` corners, `rgba(9, 14, 26, 0.84)`, `1px solid rgba(243, 246, 250, 0.22)`) stacks a cobalt-to-teal `.disc-plate-banner` (`16px 20px`) over a `22px 22px 24px` body, top/bottom ruled `.disc-meta-line`, `3px 9px` `.disc-tag` chips (first two in `.accent` `--mint-mist`), and `.mini-btn` actions. `.manual-row` (`18px 8px`) separates secondary repositories with `1px` hairlines (`rgba(243, 246, 250, 0.13)`).
- **States:** `.disc-plate:hover` lifts `-4px`, brightens its perimeter to `rgba(243, 246, 250, 0.65)`, and casts `0 22px 48px rgba(0, 0, 0, 0.68)`. `.manual-row:hover` washes in `rgba(34, 88, 214, 0.14)` and indents `padding-left` from `8px` to `14px`. Empty filter sets display `.projects-empty` (`42px 24px` centered mono box).

### Back-Cover Colophon Footer
A jet-black `#000000` print colophon closing the page like the bottom edge of a PS2 retail case.
- **Shape & Padding:** Full-width `26px 0` bar topped by `1px solid rgba(255, 255, 255, 0.24)`, pairing an 11-bar `--pearl` `.barcode` (`15px` tall, `0.72` opacity) and handle lockup on the left with a crimson square mark, copyright, underlined `.link-btn`, and `PAL-BR` code on the right.
- **States:** `.link-btn:hover` shifts from `--pearl` to `--mint-mist`.

## Do's and Don'ts

### Do:
- **Do** keep the fixed `52px` (`50px` mobile) PlayStation 2 top banner pure jet black (`#000000`) with a crisp `1px` white bottom border (`rgba(255, 255, 255, 0.86)`) and the inverted `[PAL|BR]` monochrome region box.
- **Do** preserve strict `0px` orthogonal corners across every button, tag, plate, filter pill, rail, and registration mark, relying on `1px` hairlines and `2px` left accent rules for structure.
- **Do** enforce strict dual-polarity color separation: use `--void` (`#05070c`), `--pearl` (`#f3f6fa`), `--silver` (`#c9d2df`), `--cobalt` (`#2258d6`), and `--mint-mist` (`#7be9d8`) on dark spreads, and switch exclusively to `--phase-ground` (`#f3f6f7`), `--phase-ink` (`#10161e`), `--phase-body` (`#2c3746`), and `--mint-deep` (`#0c7267`) on the clinical light spread.
- **Do** pair `Michroma` display titles with wide-tracked uppercase `Jura` subheads/buttons, natural-tracking `Barlow` prose, and tabular `JetBrains Mono` (`font-variant-numeric: tabular-nums`) metadata.
- **Do** limit `#e03b2a` (`--crimson`) exclusively to `7px`–`8px` square registration stamps (`.rail-dot`, `.crimson-mark`) placed sparingly at major editorial anchors.
- **Do** keep all photographic backgrounds, fluted-glass streaks, scrims, and the `5.5%` 35mm SVG film grain strictly `pointer-events: none`, and honor `prefers-reduced-motion: reduce` for hero parallax, typing loops, cursor blinking, and smooth scrolling.

### Don't:
- **Don't** reintroduce rejected Win98 1px directional bevel windows, decorative `_ □ ×` chrome titlebars, purple/violet neon gradients, or spinning 3D WebGL chrome widgets.
- **Don't** add `border-radius` pills, rounded cards, or heavy colored drop-shadow glows around buttons and project plates.
- **Don't** place bright `--mint-mist` (`#7be9d8`) text, outlines, or low-contrast silver inks on top of the `#f3f6f7` clinical `Phase Paradox` light spread; use `--mint-deep` (`#0c7267`) and `--phase-ink` (`#10161e`) instead.
- **Don't** use `Michroma` or `JetBrains Mono` for multi-sentence body paragraphs, or drop readable metadata labels below `0.75rem` (`12px`).
- **Don't** animate layout-thrashing properties or `transition: all`; animate explicit properties (`transform`, `background`, `color`, `border-color`, `box-shadow`, `padding-left`) with `var(--ease-expo)` or fast `0.16s`–`0.24s` ease transitions.
- **Don't** fabricate unverified project metrics, star counts, or demos; every repository plate, spotlight rail item, and manual tracklist row must bind to live GitHub sync, `repos.json`, or verified `FALLBACK_REPOS` data.
