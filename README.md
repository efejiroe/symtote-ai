# Symtote AI website

The new marketing site for [Symtote AI](https://symtote.ai), built with [Astro](https://astro.build). It's a single landing page that promotes **CESRbuddy®**, the AI portfolio builder for doctors on the specialist registration route, and introduces the wider Symtote AI ecosystem: Aurora® and Robotics.

The design is the **Night Shift** concept, with a dark navy base, a lime accent, Roboto Serif headings and Inter body text. It replaces the current WordPress + Elementor site.

## Getting started

You need Node.js 22 or newer.

```bash
npm install
npm run dev       # local dev server at http://localhost:4321
npm run build     # static build into dist/
npm run preview   # serve the built site
```

## Project structure

```
public/
  favicon.svg            Symtote logo mark
src/
  assets/                Images (optimised to WebP at build time)
  components/
    Header.astro         Logo and main navigation
    Hero.astro           "Plan. Organise. Achieve." hero with app screens
    Features.astro       CESRbuddy® feature cards
    Ecosystem.astro      CESRbuddy®, Aurora® and Robotics list
    Mission.astro        "Who we are" panel
    Join.astro           Waiting-list sign-up form
    Footer.astro
    LogoMark.astro       Inline SVG logo mark
  layouts/Base.astro     <head>, meta tags, fonts, skip link
  pages/index.astro      The landing page
  styles/global.css      Design tokens (colours, type, spacing) and base styles
```

The colours are CSS variables at the top of `src/styles/global.css`. See [DESIGN.md](DESIGN.md) for the full design system: colour, type, layout, components and the motion plan.

## Waiting-list form

The form is **not connected yet**. Until it is, submitting it shows "Sign-up isn't connected yet". It never pretends to sign anyone up.

To connect it, set `PUBLIC_JOIN_ENDPOINT` (see `.env.example`) to the URL of a sign-up endpoint. The form POSTs `email`, `website` (a honeypot) and `shown_at` (a timestamp) as form data. The visitor always sees the same "check your inbox" message, whatever the server decides, so bots learn nothing.

The endpoint should do the following before adding anyone:

1. Verify a Cloudflare Turnstile token. The widget isn't on the page yet; add it alongside the endpoint.
2. Reject the request if `website` is filled in, or if it arrived less than about 3 seconds after `shown_at`.
3. Check the email is valid and not from a throwaway domain.
4. Rate-limit by IP, for example 5 per hour.
5. Send the email to the mailing provider with **double opt-in** switched on.

## Still to do

- [ ] Choose the hosting and the mailing provider, then build the sign-up endpoint (above).
- [ ] Privacy policy, cookie policy and terms pages, then link them from the form and the footer. The current site has none.
- [ ] Contact details and the LinkedIn link for the footer.
- [ ] The optional 3D scroll element: the logo mark in the hero, and a "portfolio assembling" section after it.
- [ ] An Open Graph share image.

## Deploying

`npm run build` outputs a static site in `dist/`, which runs on any static host (Vercel, Netlify, Cloudflare Pages). Once the sign-up endpoint is added, use the host's Astro adapter.
