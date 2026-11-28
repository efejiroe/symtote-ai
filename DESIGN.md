# Design: Night Shift

The design system for the Symtote AI website. The tokens are implemented in `src/styles/global.css`, and each section's styles sit in its component under `src/components/`. If this document and the code disagree, the code is current; update this file.

## Concept

**Night Shift**: calm, clinical confidence after dark. It speaks to doctors who build their portfolio in the margins of a busy rota.

- **A dark navy base** feels focused and premium, and lets the product screens glow.
- **One lime accent** marks every action and every "live" state. It means "do this" or "this is ready" and is used for nothing else.
- **Editorial serif headings with italic emphasis** give the scientific, trustworthy character. The body text is a plain sans-serif for clarity.
- **A light "paper" band** for the CESRbuddy® features breaks up the dark page and signals "this is the product".

The concept came out of three directions shown to the client in November 2026 (Clinical Editorial, Night Shift and The Loop). Night Shift was chosen. It keeps the original site's navy, teal and cyan, and its serif-and-sans pairing.

## Colour

| Token | Hex | Use |
|---|---|---|
| `--navy` | `#011C26` | Page background; text on lime and paper |
| `--navy-raised` | `#062A36` | Raised panels on navy (hero stage, mission cards) |
| `--line` | `#23434E` | Dividers and badge borders on navy |
| `--line-soft` | `#1B3E4A` | Panel borders, progress track |
| `--line-strong` | `#3A5A66` | Ghost button and status pill borders |
| `--teal-deep` | `#025959` | "Compliant" card, eyebrow labels on paper, button hover |
| `--cyan` | `#1EC6D5` | Eyebrow labels and product numbers on navy; logo |
| `--lime` | `#C5E86C` | **Accent.** Primary buttons, live states, highlights, join panel |
| `--lime-ink` | `#24360A` | Small print on lime |
| `--paper` | `#F2F5F4` | Light features band |
| `--paper-line` | `#D8E0E0` | Card borders on paper |
| `--ink-muted` | `#3C4F56` | Secondary text on paper |
| `--text` | `#E8F0F2` | Body text on navy |
| `--text-muted` | `#C9D6DA` | Secondary text on navy |
| `--text-faint` | `#A9BFC6` | Footer text |
| `--white` | `#FFFFFF` | Headings on navy |

The logo also uses `#1A8A9C` and `#0F5A68`. Those appear only inside the logo; don't use them anywhere else.

**Rules**
- Use lime sparingly. On any dark screen it should mark the next action, and at most one or two other highlights.
- Cyan labels and information; lime invites action. Never swap them.
- Don't introduce new colours. If a new shade is needed, add a token here and in `global.css` first.

### Contrast (WCAG 2.2)

| Pair | Ratio | Pass |
|---|---|---|
| White on navy | 17.6:1 | AAA |
| `--text` on navy | 15.2:1 | AAA |
| `--text-muted` on navy | 11.8:1 | AAA |
| `--text-faint` on navy | 9.2:1 | AAA |
| Cyan on navy | 8.4:1 | AAA |
| Lime on navy | 12.7:1 | AAA |
| Navy on lime | 12.7:1 | AAA |
| `--lime-ink` on lime | 9.4:1 | AAA |
| Navy on paper | 16.0:1 | AAA |
| `--ink-muted` on paper | 7.8:1 | AAA |
| Teal on white | 8.2:1 | AAA |
| Lime on teal | 5.9:1 | AA |
| `--line-strong` on navy | 2.4:1 | Decorative only |

`--line-strong` is below 3:1, so it can't be the only thing that shows a control exists. The ghost button is still clear because its label is white. Keep it that way.

## Typography

| Role | Font | Weight | Size |
|---|---|---|---|
| Display (h1) | Roboto Serif | 200, accent word 400 | `clamp(56px, 9vw, 132px)`, line-height 0.98, tracking -0.03em |
| Section heading (h2) | Roboto Serif | 300 | `clamp(34px, 4vw, 52px)` to `clamp(36px, 4.6vw, 64px)`, line-height 1.02–1.08 |
| Card heading (h3) | Roboto Serif | 300 | 26–30px, line-height 1.15–1.2 |
| Product name | Roboto Serif | 300 | `clamp(30px, 3.6vw, 48px)` |
| Body | Inter | 400 | 16px, line-height 1.6 |
| Lede | Inter | 400 | 19px (17px on phones) |
| Eyebrow / label | Inter | 400–600 | 13px, uppercase, tracking 0.1–0.12em |
| Buttons, nav | Inter | 500–600 | 14–16px |

- **Italic carries the emphasis.** In every serif heading the second half is in `<em>` ("powered by AI.", "remove barriers to care.", "portfolio building?"). In product names, the italic sits inside the name: CESR*buddy*®.
- Both fonts load from Google Fonts. Roboto Serif uses the variable optical-size axis (`opsz 8..144`), so large headings render with the display cut automatically.
- Use British English throughout: organise, optimised, programme.

## Layout and spacing

- **Content width:** a 1280px maximum (`--max`), with a 32px side gutter (`--gutter`). The gutter drops to 16px under 640px.
- **Section rhythm:** 104–112px of vertical padding on desktop, 72px on phones. The join panel and footer sit closer together.
- **Breakpoints:** 960px (the feature grid goes from 3 columns to 2) and 640px (one column, smaller padding, text links in the nav hidden).
- **Feature grid ("bento"):** 3 columns with a 16px gap. The Roadmap card spans 2 columns.
- **Radii:**
  - cards and panels: 20px (`--radius`)
  - join panel: 28px
  - hero stage: 24px, on the top corners only
  - buttons, pills and inputs: fully rounded (`--pill`)

## Components

### Buttons
- **Primary (`.btn--lime`):** lime fill and navy text. Turns white on hover. Used for every sign-up action.
- **Ghost (`.btn--ghost`):** a `--line-strong` border and white text. On hover, the border and text turn lime. Used for secondary actions such as "See how it works".
- **Form submit:** a navy fill on the lime panel. Turns teal on hover.
- Minimum height is 48px (52–56px in the hero and form), so they're easy to tap.

### Header
The logo mark (38px) with the "SYMTOTE AI" wordmark in spaced capitals, and an anchor nav plus the "Get early access" pill. On phones only the logo and the pill show.

### Hero
- A badge pill with a lime dot that announces the current status.
- The display headline "*Plan. Organise.* Achieve.", with "Achieve." in upright lime.
- The lede, then the primary and ghost buttons.
- The app screens sit on a raised navy "stage" that bleeds into the next section.
- Background: five thin flowing SVG lines, three cyan and two lime, at 10–35% opacity. They're decorative and hidden from screen readers.

### Feature cards
Cards on the paper band share one structure: an uppercase label at the top and a serif statement at the bottom. Four tones:
- **Navy:** Roadmap, the wide card. It includes an illustrative progress bar.
- **Lime:** Collect.
- **White with a border:** Signatures and Daily tracker.
- **Teal:** Compliant.

### Product list
A numbered list with full-width dividers, one row per product: italic number, serif name, short description and a status pill. A **live product** has a lime number, a lime filled pill and links to the sign-up form. A product **in development** has a cyan number and an outlined pill, and doesn't link anywhere.

### Join panel
A full-width lime panel. The serif question sits on the left and the email form on the right, stacking on phones. The form has a visible label, a placeholder that shows the expected format (`you@nhs.net`), a polite live-region status line, and small print on the consent.

## Imagery

- **Product:** real CESRbuddy app screens on the raised navy stage. Use real screens, not stock UI.
- **People:** real clinical settings with clinicians working, such as the mission photo. Avoid staged stock smiles and generic AI imagery (glowing brains, robots shaking hands).
- Images live in `src/assets/` and are served through Astro's `<Image>`, which outputs responsive WebP. Every image needs real alt text describing what it shows.

## Motion

The page is currently static apart from smooth anchor scrolling, which is switched off for visitors who've set reduced motion.

**Planned: a 3D scroll element.** It's not built yet; see the README's "Still to do".
- **Hero:** the Symtote logo mark in 3D, in glassy teal to cyan, rotating gently and opening out as you scroll. It's decoration only; the headline and sign-up button stay the clearest things on screen.
- **After the hero:** a pinned "portfolio assembling" section. Pieces of evidence (letters, logs, case histories, signatures) fly in and stack into a finished portfolio alongside three short steps of copy.
- **Rules:**
  - Keep the model files small.
  - Lazy-load anything below the hero.
  - Phones and reduced-motion visitors get a still image instead.
  - Content never depends on the animation.

## Accessibility

- Target WCAG 2.2 AA; most text pairs reach AAA (see Contrast).
- A "Skip to content" link, and one `<h1>` with headings in order.
- Visible focus: a 2px lime outline, navy inside the lime join panel.
- Tap targets are at least 48px high.
- Decorative SVGs are `aria-hidden`.
- The spam-trap field is visually hidden, `aria-hidden` and taken out of the tab order.
- The form status messages use `role="status"`.

## Voice

Warm, plain and precise, from doctors to doctors. It's supportive about the workload ("without the overwhelm") and confident about the product without hype. Keep sentences short, and use the second person ("you").
