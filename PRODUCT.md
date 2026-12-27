# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Recruiters, engineering leads, and technical collaborators evaluating Luiz Gabriel de Andrade Souza (PRK-071) for software engineering internships, freelance/collaborative builds, and AI/web engineering roles. Visitors arrive via GitHub, LinkedIn, or direct link on desktop or mobile and want to quickly verify real shipped projects, technical depth, and contact channels.

## Product Purpose

Present Luiz Gabriel's engineering identity, technical stack, and live public GitHub portfolio (`prk071.github.io`) in a memorable, verifiable single-page experience. Success means a visitor immediately understands his focus (local AI, fullstack web, and automation), explores his spotlight projects and live GitHub repositories, and can reach him on GitHub, LinkedIn, or email without friction.

## Positioning

Hands-on builder shipping complete, local-first AI tools, fullstack web apps, and browser/desktop automation in the open — proven by live-synced public repositories (including local GPU LLM + voice assistant JARVIS, fullstack manga reader/aggregator Kari, and WebAssembly music identifier Ichthus) rather than static mockups.

## Operating Context

Hosted as a static GitHub Pages site (`https://prk071.github.io/`), kept fresh by a scheduled GitHub Actions workflow (`.github/workflows/sync-repos.yml`) that writes `repos.json`, combined with live browser fetching from the GitHub REST API (`api.github.com/users/PrK071/repos`) and local fallback metadata.

## Capabilities and Constraints

- Single static `index.html` deployed on GitHub Pages (`.nojekyll`, no build pipeline required).
- Must preserve live GitHub repository sync (GitHub API -> `repos.json` snapshot -> local fallback), category filters (`Todos`, `Destaques`, `Com Demo ao Vivo`), expand/collapse pagination, and manual refresh trigger.
- Must preserve spotlight project metadata for `JARVIS`, `Kari`, and `Ichthus` while dynamically merging live GitHub stars, demo links, and push dates.
- Must preserve typing role phrases, live clock, smooth section scrolling, clean JS link opening (no browser bottom-left URL preview), and smart email action (Gmail compose on desktop, `mailto:` on mobile).
- Must keep changes local without pushing to GitHub until user approves.
- Language: Portuguese (`pt-BR`).

## Brand Commitments

- Name / Handle: **Luiz Gabriel de Andrade Souza** / **PRK-071**.
- Binding visual reference provided by user (4 PS2 cover-art references: *Phase Paradox*, *Project ZERO*, *Dead or Alive 2*, and *Silent Hill 3*): 2000–2003 Japanese PlayStation 2 editorial cover-art aesthetic — iconic jet-black PS2 top banner with 1px white rule and `PAL | BR` stamp, dark grainy obsidian-cobalt spreads with vertical fluted-glass refraction, frosted title band, glacial mint-cyan wireframe mist, tiny crimson publisher accent, and a contrasting stark clinical luminous-white *Phase Paradox* spread (zero purple dashboard bars or rounded SaaS pills).

## Evidence on Hand

- Live portfolio copy, stack, and featured project descriptions in `index.html`.
- Real public GitHub repository snapshot in `repos.json` (`PrK071` account: `JARVIS`, `Kari`, `Ichthus`, `pi2-ro-observatorio`, `Anti-IA`, `BloodStrikeExternal`, `guardian-tales-bot`, `BlueLockExternal`, `simpleenglish`, etc.).
- Real contact endpoints: GitHub (`https://github.com/PrK071`), LinkedIn (`https://www.linkedin.com/in/luiz-gabriel-de-andrade-souza-0a1388302/`), Email (`lg1286547@gmail.com`).
- Absence not to fabricate: no fake testimonials, no invented metrics/client counts, no unverified employers or fake demos.

## Product Principles

- **Proof over slogans:** Real synced repositories, live demo buttons, and concrete stack details lead every section.
- **Unmistakable identity:** The portfolio itself demonstrates visual craft and interactive engineering (including real-time WebGL) rather than a generic developer template.
- **Zero broken functionality:** Redesign replaces the visual architecture completely while keeping every working sync, filter, navigation, and contact behavior intact.
- **Fast readability across devices:** High-craft visual atmosphere never sacrifices legibility, keyboard access, or mobile responsiveness.
