---
name: "Luiz Gabriel — PRK-071"
description: "PS2-era Y2K disc archive aesthetic uniting obsidian cobalt depth, liquid chrome display type, 1px Win98 beveled windows, and translucent ocean-cyan & atomic-violet acrylic shells."
colors:
  ocean: "#26b8ff"
  ocean-bright: "#8eeaff"
  ink-on-ocean: "#040914"
  violet: "#8b4dff"
  violet-soft: "#c9a8ff"
  void: "#05060b"
  void-deep: "#030408"
  chrome-hi: "#f3f7ff"
  chrome-mid: "#b4c4df"
  ink: "#eef4ff"
  ink-secondary: "#c0cde3"
  ink-muted: "#8ea1c4"
  surface-win: "rgba(9, 14, 32, 0.84)"
  surface-recessed: "rgba(4, 7, 18, 0.88)"
  bevel-light: "rgba(218, 232, 255, 0.44)"
  bevel-dark: "rgba(24, 38, 82, 0.92)"
typography:
  display:
    fontFamily: "'Chakra Petch', sans-serif"
    fontSize: "clamp(2.55rem, 5.1vw, 4.35rem)"
    fontWeight: 700
    lineHeight: 0.98
    letterSpacing: "-0.02em"
  display-sub:
    fontFamily: "'Chakra Petch', sans-serif"
    fontSize: "clamp(1.45rem, 2.75vw, 2.3rem)"
    fontWeight: 600
    lineHeight: 0.98
    letterSpacing: "0.04em"
  headline:
    fontFamily: "'Chakra Petch', sans-serif"
    fontSize: "clamp(1.95rem, 3.8vw, 2.75rem)"
    fontWeight: 700
    letterSpacing: "0.02em"
  title:
    fontFamily: "'Chakra Petch', sans-serif"
    fontSize: "1.32rem"
    fontWeight: 700
    lineHeight: 1.15
  subtitle:
    fontFamily: "'Chakra Petch', sans-serif"
    fontSize: "1rem"
    fontWeight: 700
    letterSpacing: "0.08em"
  body:
    fontFamily: "'Exo 2', sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.62
  label:
    fontFamily: "'Chakra Petch', sans-serif"
    fontSize: "0.82rem"
    fontWeight: 700
    letterSpacing: "0.12em"
  mono-visor:
    fontFamily: "'JetBrains Mono', monospace"
    fontSize: "0.94rem"
    fontWeight: 400
  mono:
    fontFamily: "'JetBrains Mono', monospace"
    fontSize: "0.75rem"
    fontWeight: 500
    letterSpacing: "0.08em"
    fontFeature: "tnum"
rounded:
  none: "0px"
  hairline: "1px"
spacing:
  xs: "6px"
  sm: "8px"
  md: "12px"
  lg: "20px"
  xl: "28px"
  2xl: "36px"
  section-mobile: "64px"
  section: "92px"
components:
  button-primary:
    backgroundColor: "{colors.ocean}"
    textColor: "{colors.ink-on-ocean}"
    typography: "{typography.label}"
    rounded: "{rounded.hairline}"
    padding: "12px 22px"
  button-bevel:
    backgroundColor: "{colors.surface-win}"
    textColor: "{colors.chrome-hi}"
    typography: "{typography.label}"
    rounded: "{rounded.hairline}"
    padding: "12px 22px"
  button-bevel-hover:
    textColor: "#ffffff"
  contact-button:
    backgroundColor: "{colors.surface-win}"
    textColor: "{colors.chrome-hi}"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
    padding: "13px 22px"
    width: "158px"
  contact-button-hover:
    backgroundColor: "{colors.ocean}"
    textColor: "{colors.ink-on-ocean}"
  nav-topbar:
    backgroundColor: "{colors.void}"
    textColor: "{colors.ink-secondary}"
    height: "54px"
    padding: "0 28px"
  type-visor:
    backgroundColor: "{colors.surface-recessed}"
    textColor: "{colors.ink}"
    typography: "{typography.mono-visor}"
    rounded: "{rounded.none}"
    padding: "8px 15px"
    height: "42px"
  win98-panel:
    backgroundColor: "{colors.surface-win}"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
  project-module:
    backgroundColor: "{colors.surface-win}"
    textColor: "{colors.ink-secondary}"
    rounded: "{rounded.none}"
    padding: "20px 20px 22px"
  filter-tab:
    backgroundColor: "{colors.surface-recessed}"
    textColor: "{colors.ink-secondary}"
    rounded: "{rounded.none}"
    padding: "8px 15px"
  filter-tab-active:
    backgroundColor: "{colors.ocean}"
    textColor: "{colors.ink-on-ocean}"
  acrylic-plate:
    backgroundColor: "{colors.surface-win}"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
    padding: "22px 22px 24px"
  skill-chip:
    backgroundColor: "{colors.surface-recessed}"
    textColor: "{colors.ink}"
    typography: "{typography.mono}"
    rounded: "{rounded.none}"
    padding: "5px 10px"
---

# Design System: Luiz Gabriel — PRK-071

## Overview

**Creative North Star: "PS2 Disc Archive"**

Every screen element behaves like a precision piece of 2000–2004 PlayStation 2 system software and Win98/2000 archival hardware floating over an obsidian cobalt void. Translucent DualShock-era ocean-cyan and atomic-violet acrylic shells, razor-sharp 1px directional bevels, and extruded liquid-chrome display typography give the portfolio unmistakable physical materiality without sacrificing recruiter-grade scan speed.

This system explicitly rejects generic neon SaaS pill-cards, bubbly rounded containers, acid-lime cyberpunk clichés, and flat black backgrounds devoid of spatial depth. Atmospheric texture stays strictly subordinate to legibility: the real-time Three.js liquid-chrome 5-point star and gliding perspective wireframe horizon fade back as visitors scroll into dense project metadata, while subtle CRT scanlines and a masked halftone veil remain non-interactive behind crisp high-contrast silver-white prose.

**Key Characteristics:**
- Orthogonal zero-radius hardware geometry (`0px` corners across windows, tabs, and chips; `1px` micro-chamfer only on `.btn` action controls).
- Four-side directional 1px Win98/2000 bevels (`--bevel-light` top/left, `--bevel-dark` right/bottom) that invert for recessed telemetry wells and active button presses.
- Dual translucent spectral accents — ocean cyan (`#26b8ff`) for primary action and telemetry focus, atomic violet (`#8b4dff`) for secondary depth and disc indexing — anchored by brushed chrome silver (`#f3f7ff`) headlines.
- Continuous disc-track cataloging (`DISC_01`, `TRK 01`, `ONLINE // HH:MM:SS`) in tabular monospace paired with clean achromatic reading copy (`#eef4ff` / `#c0cde3`).
- Real-time WebGL atmospheric backdrop paired with static structural clarity and full `prefers-reduced-motion` degradation.

## Colors

A deep obsidian-cobalt void illuminated exclusively by translucent ocean-cyan, atomic-violet, and brushed liquid-chrome silver registers.

### Primary
- **Ocean Cyan** (`#26b8ff` / `--ocean`): Primary active edge, keyboard `:focus-visible` outline (`2px solid`), caret color, pulsing signal LED, primary hover border, and base hue for the 3-stop ocean button gradient (`--btn-ocean-grad`).
- **Ocean Bright** (`#8eeaff` / `--ocean-bright`): Illuminated cyan accent for hero surname display, top-left HUD bracket, active telemetry readouts, brand suffix (`-071`), track numbers, and card subtitle lines.
- **Ink on Ocean** (`#040914`): High-contrast abyssal dark ink placed exclusively atop ocean-cyan gradient surfaces (primary CTA, active filter tabs, live demo actions, and hovered contact buttons).

### Secondary
- **Atomic Violet** (`#8b4dff` / `--violet`): Secondary spectral accent driving the right half of section header divider rules, translucent 3D acrylic monoliths, ambient radial halos, and violet tag borders.
- **Violet Soft** (`#c9a8ff` / `--violet-soft`): High-luminance lavender highlight for the CLI visor prompt (`>_`), bottom-right HUD bracket, GitHub star pills, and spotlight track badges.

### Neutral
- **Obsidian Void** (`#05060b` / `--void`): Primary document ground and WebGL exponential fog color (`0x05060b`), ensuring seamless transition between DOM sections and 3D canvas.
- **Abyssal Track** (`#030408` / `--void-deep`): Recessed scrollbar track background beneath the chrome-beveled thumb.
- **Chrome Highlight** (`#f3f7ff` / `--chrome-hi`): Brushed liquid-chrome silver for display headlines, brand wordmark, section headings, and beveled button labels.
- **Chrome Mid** (`#b4c4df` / `--chrome-mid`): Metallic silver-slate for inactive HUD brackets (`tr`, `bl`), hardware spec strip labels, and footer barcode bars.
- **Silver Ink** (`#eef4ff` / `--ink`): Primary achromatic reading ink for body text and high-legibility content.
- **Secondary Ink** (`#c0cde3` / `--ink-secondary`): Cool silver-white copy for hero descriptions, project summaries, focus list rows, and default navigation buttons.
- **Muted Telemetry Ink** (`#8ea1c4` / `--ink-muted`): De-emphasized slate-blue for timestamps, repository update dates, disc identifiers (`DISC 01 // PAL-BR`), and secondary metadata.
- **Window Surface** (`rgba(9, 14, 32, 0.84)` / `--surface-win`): Translucent midnight-cobalt panel fill used across Win98 windows, project modules, toolbars, and directory tables (paired with `backdrop-filter: blur(10px)`).
- **Recessed Well** (`rgba(4, 7, 18, 0.88)` / `--surface-recessed`): Deeper inset fill for the CLI typing visor, topbar telemetry readout, archive track buttons, inactive filter pills, and sync controls.
- **Bevel Light** (`rgba(218, 232, 255, 0.44)` / `--bevel-light`): Specular chrome top and left 1px edge highlight on raised windows and hardware buttons.
- **Bevel Dark** (`rgba(24, 38, 82, 0.92)` / `--bevel-dark`): Deep cobalt right and bottom 1px edge shadow on raised panels, inverted to top and left on recessed wells.

### Named Rules
**The Spectral Dual-Accent Rule.** Limit chromatic energy strictly to ocean cyan (`#26b8ff` / `#8eeaff`) for primary actions and system focus, and atomic violet (`#8b4dff` / `#c9a8ff`) for secondary hardware depth and metadata tags. Never introduce warm neon, acid green, or uncalibrated third accents; audit by verifying every interactive state resolves to cyan, violet, or chrome neutral.

**The Achromatic Reading Rule.** Long-form descriptions, list entries, and biographical prose stay on cool silver-white registers (`#eef4ff` and `#c0cde3`) against dark obsidian-cobalt wells (`rgba(9, 14, 32, 0.84)` or deeper), reserving saturated cyan and violet exclusively for interactive triggers, structural edges, and short metadata markers.

## Typography

**Display / Body / Label-Mono Fonts:** `Chakra Petch` (500, 600, 700) provides angular, machined Y2K display authority for headlines and hardware labels; `Exo 2` (400, 500, 600, 700) delivers crisp humanist-geometric legibility for Portuguese prose; `JetBrains Mono` (400, 500, 600) enforces tabular precision across disc indices, CLI visors, and live GitHub telemetry.

### Hierarchy
- **Display** (`Chakra Petch`, 700, `clamp(2.55rem, 5.1vw, 4.35rem)`, line-height `0.98`, tracking `-0.02em`, uppercase): Hero primary name (`LUIZ GABRIEL`), finished with a 4-layer metallic chrome extrusion `text-shadow`.
- **Display Surname** (`Chakra Petch`, 600, `clamp(1.45rem, 2.75vw, 2.3rem)`, line-height `0.98`, tracking `0.04em`, uppercase): Secondary hero lockup (`DE ANDRADE SOUZA`) rendered in `--ocean-bright` with a cobalt drop step.
- **Headline** (`Chakra Petch`, 700, `clamp(1.95rem, 3.8vw, 2.75rem)`, tracking `0.02em`, uppercase): Section titles (`SOBRE MIM`, `PROJETOS`) and contact callout (`clamp(2rem, 4.2vw, 3rem)`), balanced with `text-wrap: balance`.
- **Title** (`Chakra Petch`, 700, `1.32rem`, line-height `1.15`): Spotlight project card headings (`JARVIS`, `Kari`, `Ichthus`) with `overflow-wrap: anywhere` for long repository names.
- **Subtitle** (`Chakra Petch`, 700, `1rem`, tracking `0.08em`, uppercase): Manifest block headings, acrylic stack plate title, and archive selector track names (`1rem`, tracking `0.03em`).
- **Body** (`Exo 2`, 400, `1rem` / `16px`, line-height `1.62`): Document default reading copy, constrained to `58ch`–`66ch` measures (`1.02rem` in hero lead, `0.92rem`–`0.96rem` inside cards and spec sheets).
- **Action Label** (`Chakra Petch`, 700, `0.82rem`, tracking `0.12em`, uppercase): Primary CTAs, beveled hardware buttons, and contact transmission buttons.
- **Mono Visor** (`JetBrains Mono`, 400, `0.94rem`, mobile `0.82rem`): Interactive CLI typing visor displaying rotating engineering roles.
- **Mono Label** (`JetBrains Mono`, 500–600, `0.75rem`, tracking `0.08em`–`0.12em`, `tabular-nums`): Win98 titlebar filenames, topbar telemetry clock, section status badges, track numbers (`TRK 01`), repository dates, and technology chips (`0.75rem`–`0.76rem`).

### Named Rules
**The Tabular Disc-Index Rule.** Every numeric counter, timestamp, track identifier, and repository count (`TRK 01`, `DISC_01`, `ONLINE // 14:22:08`, `UPD // OUT 2026`) must render in `JetBrains Mono` with `font-variant-numeric: tabular-nums` (`.tabular`) so live clock ticks and GitHub sync updates never cause horizontal jitter.

## Layout

A structured, desktop-first 1200px archival grid with deliberate asymmetric splits and continuous vertical rhythm over a full-bleed fixed WebGL backdrop.

- **Page Container:** Centered `max-width: 1200px` with `28px` horizontal padding on desktop (`16px` below `700px`), sitting at `z-index: 2` above atmospheric layers.
- **Fixed Topbar:** Spans full viewport width at `height: 54px` (`50px` below `700px`), constraining inner navigation to `1200px` with `20px` flex gaps.
- **First-Viewport Hero Stage:** Minimum `100vh` with `74px` top padding and `40px` bottom padding (`70px / 36px` mobile). The framed `.hero-frame` (`padding: 32px 34px 30px`) divides into an asymmetric two-column grid (`minmax(0, 1.08fr) minmax(0, 0.92fr)`, `38px` gap, `align-items: end`), leaving `162px` top clearance in the right column so the real-time 3D chrome star hovers cleanly above the `ARCHIVE.EXE` selector window.
- **Hardware Spec Strip:** Full-width horizontal divider band (`14px 28px` padding) containing six uppercase skill markers across `max-width: 1144px`; collapses to a 2-column grid on mobile (`<=700px`).
- **Profile Spec Sheet (`#sobre`):** Asymmetric two-column layout (`minmax(0, 1.32fr) minmax(0, 0.68fr)`, `24px` gap) pairing a wide Win98 bio/focus manifest (internally split `1.15fr / 0.85fr` on top, 4-row `[01]`–`[04]` tabular focus log below) with a vertical translucent acrylic stack plate.
- **Projects Catalog (`#projetos`):** Full-width beveled toolbar above a dual-format catalog: featured spotlights occupy a 3-column grid (`repeat(3, minmax(0, 1fr))`, `20px` gap), while secondary synced repositories stack below inside a 5-column Win98 directory table (`78px minmax(0, 1.35fr) 120px 104px auto`, `16px` gap).
- **Section Rhythm & Breakpoints:** Sections breathe with `92px` vertical padding on desktop and `64px` below `700px`; section headers carry `16px` bottom padding and `36px` bottom margin. Responsive breakpoints trigger at `1024px` (single-column hero and profile sheet, 2-column project grid, compact 3-column directory hiding language/date columns, topbar telemetry and disc suffix hidden) and `700px` (single-column project grid and stacked directory rows, full-width contact buttons, 2-column spec strip).

## Elevation & Depth

Depth is constructed through four explicit z-axis atmospheric strata combined with directional 1px bevel lighting rather than heavy drop-shadow soup.

- **Stratum 0 (`z-index: 0`):** Fixed `#bg3d` Three.js WebGL stage rendering the liquid-chrome 5-point star, dual orbital rings, translucent acrylic monoliths, and gliding cyan-violet perspective grid; opacity attenuates smoothly on scroll from `1.0` to `0.28` (`1 - scrollY/1000 * 0.72`).
- **Stratum 1 (`z-index: 1`):** Fixed non-interactive `.crt-atmosphere` (radial ocean/cobalt ambient blooms plus 3px repeating CRT scanlines at `2.2%` white opacity) and `.halftone-veil` (7px dotted print screen at `9%` opacity masked radially toward the hero stage).
- **Stratum 2 (`z-index: 2`):** Frosted foreground Win98 windows (`backdrop-filter: blur(10px)`) and translucent acrylic plates (`backdrop-filter: blur(12px)`), grounded by deep black ambient shadows.
- **Stratum 3 (`z-index: 60`):** Fixed `.ps2-topbar` glass bar (`rgba(4, 6, 13, 0.92)`, `blur(10px)`) separating scroll content cleanly from the viewport top.

### Shadow Vocabulary
- **Topbar Separation:** `0 8px 28px rgba(0, 0, 0, 0.62)` — anchors the fixed hairline header over scrolling content.
- **Hero Stage Frame:** `0 24px 64px rgba(0, 0, 0, 0.6)` — floats the HUD-bracketed hero stage over the WebGL horizon.
- **Win98 System Window:** `0 22px 54px rgba(0, 0, 0, 0.72)` — gives archival windows (`ARCHIVE.EXE`, `BIO_MANIFEST.DAT`) physical weight.
- **Acrylic Stack Plate:** `0 22px 50px rgba(0, 0, 0, 0.66), inset 0 1px 0 rgba(255, 255, 255, 0.25)` — combines deep cast shadow with a top glass rim highlight.
- **Project Module & Directory:** `0 16px 40px rgba(0, 0, 0, 0.56)` at rest, elevating to `0 22px 52px rgba(0, 0, 0, 0.72), 0 0 0 1px rgba(38, 184, 255, 0.35)` on hover alongside a pointer-tracked radial sheen (`--mx`, `--my`).
- **Primary Ocean CTA:** `0 10px 26px rgba(38, 184, 255, 0.34)` resting, lifting to `0 14px 32px rgba(38, 184, 255, 0.5)` on hover.
- **Beveled Chrome & Contact Controls:** `0 8px 22px rgba(0, 0, 0, 0.48)` (`0 10px 28px rgba(0, 0, 0, 0.52)` on contact buttons), expanding with `inset 0 0 14px rgba(38, 184, 255, 0.16)` on bevel hover or `0 14px 34px rgba(38, 184, 255, 0.42)` on contact hover.
- **Recessed CLI Visor:** `inset 2px 2px 8px rgba(0, 0, 0, 0.75)` — carves the typing visor beneath the frame plane.
- **Liquid Chrome Headline Extrusion:** `0 1px 0 #ffffff, 0 2px 0 #7b93bf, 0 4px 0 #172a5c, 0 10px 28px rgba(31, 84, 214, 0.44)` — simulates stepped metallic type without raster images.

### Named Rules
**The Bevel-Before-Shadow Rule.** Every raised container and interactive control must declare its physical elevation first through directional 1px borders (`--bevel-light` on top/left, `--bevel-dark` on right/bottom) before applying ambient black drop shadows. Recessed wells invert the light source (`--bevel-dark` top/left, subtle chrome/spectral bottom/right) plus an inner shadow.

## Shapes

Sharp, machined orthogonal contours inspired by PS2 BIOS frames and Win98 hardware bezels.

- **Corner Radii:** Strict `0px` corners across all windows, titlebars, cards, filter tabs, chips, visors, and directory rows. Only `.btn` hero/pagination controls carry a `1px` hairline chamfer (`border-radius: 1px`). Pill radii (`999px`) are banned.
- **Directional Bevel Borders:** Raised surfaces pair `1px solid var(--bevel-light)` on top and left with `1px solid var(--bevel-dark)` on right and bottom. Primary ocean buttons sharpen top/left to `#ffffff` and right/bottom to `#0b3c7d`, flipping those edges on `:active` for tactile detent feedback.
- **HUD Corner Brackets:** Major architectural frames (`.hero-frame`, `.contact-panel`) mount four `18px × 18px` `2px`-thick corner brackets (`tl` in `--ocean-bright`, `tr`/`bl` in `--chrome-mid`, `br` in `--violet-soft`) overhanging by `-1px`.
- **Section Accent Bar:** Every `.section-header` carries a `1px` full-width hairline divider overlaid at the left edge by a `132px × 2px` cyan-to-violet gradient bar.
- **Surface Micro-Geometry:** Translucent `.acrylic-plate` shells etch a `24px × 24px` cyan/violet PCB grid (`opacity: 0.16`) behind content; the `PRK-071` brand mark and contact watermark repeat a sharp 5-point Y2K star motif; the footer embeds an 11-bar hardware barcode glyph.

## Components

### Primary & Beveled Action Buttons
Tactile hardware keys with 1px directional bevels and an angled specular chrome sheen sweep on hover.
- **Shape & Padding:** `1px` hairline radius on `.btn` (`padding: 12px 22px`), `0px` sharp corners on `.mini-action` (`6px 12px`) and `.contact-btn` (`13px 22px`, `min-width: 158px`).
- **Color Roles:** Primary (`.btn.primary`, `.mini-action.demo`) uses `--btn-ocean-grad` (`#dff7ff` → `#61d4ff` → `#1e8fe8`) with `#040914` dark ink and `#ffffff` / `#0b3c7d` bevels. Secondary beveled (`.btn.bevel`, `.mini-action`, `.contact-btn`) uses `--btn-chrome-grad` with `#f3f7ff` chrome ink and `--bevel-light` / `--bevel-dark` edges.
- **States:** `:hover` lifts `-2px` (`-3px` on `.contact-btn`), sweeps a `skewX(-20deg)` white specular streak across `.btn::after` in `0.45s var(--ease-out-expo)`, and shifts beveled borders to `--ocean` (contact buttons invert into `--btn-ocean-grad` with `#040914` ink). `:focus-visible` renders a `2px solid #26b8ff` outline (`2px` offset). `:active` depresses `+1px` and flips primary bevel edges.

### PS2 Hairline Topbar Navigation
A razor-thin fixed console header anchoring identity, section jumps, and live system telemetry.
- **Shape & Padding:** Full-width `54px` bar (`50px` mobile) with `0 28px` (`0 16px` mobile) inner padding, `rgba(4, 6, 13, 0.92)` glass fill, and `1px solid rgba(206, 224, 255, 0.3)` bottom hairline.
- **Color Roles:** Left brand button combines a 18px chrome-gradient 5-point star SVG, `PRK-071` wordmark (`--chrome-hi` + `--ocean-bright`), and `DISC 01 // PAL-BR` mono divider (`--ink-muted`). Center `.nav-links button` uses uppercase `Chakra Petch` (`0.78rem`, `6px 14px` padding) in `--ink-secondary`. Right `.topbar-telemetry` sits in a recessed `--surface-recessed` well with a `7px` pulsing `--ocean` LED and live `ONLINE // HH:MM:SS` readout.
- **States:** Nav button `:hover` illuminates `#ffffff` ink on `rgba(38, 184, 255, 0.1)` with a 1px `--bevel-light` / `--ocean` border frame; `:focus-visible` uses the global `2px` ocean ring.

### Win98 System Window & Live Archive Selector
Signature archival container pairing a cobalt-violet-ocean gradient titlebar with interactive disc-track rows and a recessed preview tray.
- **Shape & Padding:** `0px` sharp corners, 1px raised bevels, frosted `--surface-win` fill (`blur(10px)`). Titlebar (`padding: 7px 10px 7px 12px`) carries `--titlebar-grad` (active/featured) or `--titlebar-muted` (secondary), uppercase `0.75rem` mono filename, and decorative `15px × 15px` chrome-beveled `_ □ ×` control glyphs (`aria-hidden="true"`).
- **Color Roles & Track Rows:** Inside `ARCHIVE.EXE`, `.track-btn` rows (`padding: 11px 12px`, 3-column grid `52px / 1fr / auto`) sit in `--surface-recessed` with `TRK 01` in `--ocean-bright`, project title in `#f6f9ff`, subtitle in `--ink-muted`, and badge in `--violet-soft`. Below sits `.archive-preview` (`rgba(4, 7, 16, 0.92)` recessed box) displaying live description, tabular update status, and `DEMO ↗` / `REPO ↗` mini actions.
- **States:** `.track-btn:hover` and `.track-btn.active` shift `translateX(2px)`, highlight the border in `--ocean`, and wash the row in a horizontal cobalt-to-violet translucent gradient.

### CLI Typing Visor
A recessed terminal readout framing Luiz Gabriel's rotating engineering roles directly beneath the hero lockup.
- **Shape & Padding:** `0px` corners, `min-height: 42px`, `padding: 8px 15px`, inverted bevels (`--bevel-dark` top/left, `rgba(38, 184, 255, 0.55)` right, `rgba(139, 77, 255, 0.55)` bottom) with `inset 2px 2px 8px rgba(0, 0, 0, 0.75)`.
- **Color Roles:** `--surface-recessed` fill, `--violet-soft` bold `>_` prompt, `#f4f8ff` mono phrase (`0.94rem`), and an `8px` solid `--ocean` block cursor blinking at `0.85s step-end`.
- **States:** Under `prefers-reduced-motion: reduce`, cursor blink stops and the static primary phrase (`desenvolvedor python`) renders immediately.

### Filter Tabs & GitHub Live Sync Toolbar
A beveled control bar switching live repository views (`Todos`, `Destaques`, `Com Demo ao Vivo`) and triggering fresh GitHub REST API syncs.
- **Shape & Padding:** `.projects-toolbar` wraps controls in `--surface-win` (`padding: 10px 12px`, `0px` corners, 1px raised bevel). `.filter-pill` uses `8px 15px` padding; `.sync-btn` uses `8px 14px` with an inline `13px` refresh SVG.
- **Color Roles:** Inactive `.filter-pill` uses `--surface-recessed` and `--ink-secondary`; `.sync-btn` uses `--surface-recessed`, `--ocean-bright` ink, and illuminated top/left cyan borders.
- **States:** Hover highlights border to `--ocean` and ink to `#ffffff`; `.filter-pill.active` switches to `--btn-ocean-grad` with `#040914` ink and crisp white top/left bevels; `.sync-btn.loading` spins its SVG icon (`0.85s linear infinite`) while updating label text to `SYNCING...`.

### Project Module Card & Disc-Track Directory Row
Two complementary data presentations: rich 3-column Win98 spotlight modules for featured projects and a compact 5-column disc directory for remaining public repositories.
- **Shape & Padding:** `.project-module` (`0px` corners, 1px bevel, `--surface-win`, featured cards upgraded to a diagonal cobalt-obsidian-violet gradient) contains a Win98 titlebar (`DISC_01 // JARVIS.AI`), `20px 20px 22px` body, `42px × 42px` beveled icon emblem, `6px 11px` action buttons, `7px 10px` tabular meta strip, body copy, and dashed-top tag tray. `.directory-row` (`15px 18px` padding) displays track number, name + 2-line clamped description, violet language chip, tabular push date, and mini actions.
- **States:** `.project-module:hover` lifts `-5px`, locks border to `--ocean`, and reveals a cursor-following cyan/violet radial acrylic sheen (`--mx`, `--my`). `.directory-row:hover` washes in `rgba(20, 44, 108, 0.28)`. Empty filter results render `.projects-empty` (`36px 24px`, centered mono status).

### Translucent Acrylic Stack Plate & Hardware Chips
A DualShock-inspired translucent housing showcasing grouped technical capabilities alongside color-coded hardware metadata chips.
- **Shape & Padding:** `.acrylic-plate` (`0px` corners, `blur(12px)`, `22px 22px 24px` inner padding) layers a diagonal ocean-blue-to-atomic-violet translucent gradient over a `24px` etched PCB grid. Chips (`.skill`, `.spec-pill`, `.tag`) stay sharp `0px` rectangles with `4px 9px` to `5px 10px` padding in `JetBrains Mono`.
- **Color Roles:** `.skill` uses dark cobalt-obsidian (`rgba(5, 9, 24, 0.78)`) with chrome bevels, while `.skill.hl` highlights core technologies (`Python`, `FastAPI`, `React / Vite`) with translucent ocean-cyan wash. `.tag` cycles cyan (first 2), violet `.tag.v` (next 2), and chrome-silver `.tag.s` (5th).
- **States:** `.skill:hover` shifts `-1px` vertically and highlights its border in `--ocean`.

## Do's and Don'ts

### Do:
- **Do** use strict orthogonal `0px` corners on windows, cards, tabs, and chips (reserving `1px` micro-chamfer solely for `.btn`) with four-side 1px directional bevels (`--bevel-light` top/left, `--bevel-dark` right/bottom).
- **Do** anchor all copy on cool achromatic silver-white inks (`#eef4ff`, `#c0cde3`) over obsidian-cobalt surfaces (`#05060b`, `rgba(9, 14, 32, 0.84)`), reserving `#040914` dark ink for ocean-cyan gradient fills.
- **Do** pair `Chakra Petch` uppercase headlines and labels with `Exo 2` body copy and `JetBrains Mono` (`tabular-nums`) for every track index, timestamp, and GitHub sync count.
- **Do** keep atmospheric WebGL, CRT scanlines (`2.2%`), and halftone textures (`9%`) non-interactive (`pointer-events: none`) and attenuate `#bg3d` opacity down to `0.28` as the user scrolls into content.
- **Do** respect `prefers-reduced-motion: reduce` by freezing WebGL time (`t = 0`), disabling typing animation loops, and pausing pulsing LED/cursor keyframes.
- **Do** preserve synchronous fallback rendering (`FALLBACK_REPOS`) before async GitHub REST API and `repos.json` hydration so first paint is never empty.

### Don't:
- **Don't** introduce bubbly rounded cards (`>= 8px` radius), pill-shaped buttons (`999px`), or generic floating SaaS glassmorphism without directional 1px Win98 bevels.
- **Don't** add acid-lime, hot-pink, orange, or uncalibrated neon accents outside the ocean-cyan (`#26b8ff` / `#8eeaff`), atomic-violet (`#8b4dff` / `#c9a8ff`), and brushed-chrome (`#f3f7ff` / `#b4c4df`) palette.
- **Don't** turn decorative Win98 titlebar glyphs (`_ □ ×`) into fake interactive traps or expose them to assistive technology (keep `aria-hidden="true"`).
- **Don't** use `JetBrains Mono` for multi-sentence body paragraphs or drop readable interface labels below `0.75rem` (`12px`).
- **Don't** rely on `transition: all` on interactive controls; animate explicit GPU-friendly properties (`transform`, `border-color`, `background`, `color`, `box-shadow`, `opacity`) with `var(--ease-out-expo)` or crisp `0.16s`–`0.22s` detents.
- **Don't** fabricate metrics, testimonials, or unverified repository counts; every displayed star, date, and demo button must originate from live GitHub sync or verified local fallback metadata.
