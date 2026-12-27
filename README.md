# Landing Page Gressoy

Landing page for **Gressoy Indonesia** (PT Halado Sakti Gressoy), a soy milk and plant-based dessert shop in Purwokerto, Central Java. Built with React, Vite, and Tailwind CSS during a 2026 Kerja Praktik (internship), and deployed on Vercel.

Live site: [landing-page-gressoy.vercel.app](https://landing-page-gressoy.vercel.app)

## What's on the page

- Scroll-locked welcome screen (`src/components/WelcomeGate.jsx`). Click the logo to unlock and scroll straight to the navbar. Manual `history.scrollRestoration` stops refreshes from dropping you halfway down.
- Video showcase (`src/components/VideoShowcase.jsx`) serving separate desktop and mobile encodes (`*-web.mp4`, `*-mobile.mp4`) with poster frames.
- Automatic background music (`src/components/BackgroundMusic.jsx`). No mute button: it unlocks on first interaction, pauses whenever a video plays with sound or the tab is hidden, and resumes once you scroll away.
- Full menu (`src/data/menu.js`) with 16 soy drinks across 5 categories (`Soya Signature`, `Soya Chocolate`, `Soya Coffee`, `Soya Tropical`, `Soya Tea`) and 3 plant-based desserts (`Kembang Tahu Tahwa`, `Soy Milk Pudding`, `Vegan Cookies Peanut`). Yes, one of the drinks is actually called `Taro Thanos`.
- Contact and ordering (`src/data/contact.js`): address on Jl. Kolonel Sugiono No.34, Purwokerto, opening hours, embedded Google Map, WhatsApp, `@gressoy.id` socials, and direct links to GoFood, GrabFood, and ShopeeFood.
- Live Google rating (`api/rating.js` and `src/hooks/useLiveRating.js`). A zero-API-key Vercel serverless function reads the rating and review count from Gressoy's public Google Maps embed HTML and caches hits for an hour (`s-maxage=3600, stale-while-revalidate=86400`).

> Honest caveat on `/api/rating`: it relies on an undocumented string inside Google's Maps embed HTML. If Google ever changes that format (or blocks the request), the endpoint returns `502` and the site silently falls back to the hardcoded values in `src/data/contact.js` (`5.0`, `358` reviews). Nothing breaks; the numbers just stop updating.

## Design choices

Vintage serif fonts paired with an earthy green-and-gold palette to match Gressoy's mascot:

- Fonts: `IM Fell Double Pica` (headings) and `IM Fell DW Pica` (body)
- Colors (`tailwind.config.js`): soya green `#2F6B3F`, sage `#7FB77E`, gold `#F7C85C`, cream `#FFF6C0`

## Tech stack

- React 18 + Vite 5
- Tailwind CSS 3
- Vercel Serverless Function (`api/rating.js`)

## Run locally

```bash
npm install
npm run dev
```

Build and preview the production bundle:

```bash
npm run build
npm run preview
```

Note: `npm run dev` runs Vite only, so `/api/rating` isn't executed locally. The rating card uses the fallback values from `src/data/contact.js` during local dev.

## Project layout

```text
api/
  rating.js               Vercel function fetching live Google rating
public/
  favicon.png             Site icon
  og-banner.jpg           1200x630 JPEG (~54 KB) for WhatsApp/X link previews
src/
  assets/                 Logos, product images, backsound MP3, and video variants
  components/             UI sections (WelcomeGate, Navbar, Hero, AboutUs, Products, Contact, Footer, etc.)
  data/
    contact.js            Address, hours, socials, order links, rating fallback
    menu.js               Categories, sizes, and prices
  hooks/
    useLiveRating.js      Fetches /api/rating with fallback handling
  pages/
    Home.jsx              Page assembly and scroll-gate orchestration
  styles/
    index.css
index.html                Indonesian metadata, OG/Twitter tags, Google Fonts
tailwind.config.js        Custom soya/sage/gold/cream palette and fonts
```

## Notes for updating assets

- Keep `public/og-banner.jpg` at `1200x630` and under ~300 KB. An earlier 324 KB PNG caused WhatsApp link previews to silently fail; the current JPEG is ~54 KB.
- To update menu items or prices, edit `src/data/menu.js`.
- To update store info, order links, or fallback rating numbers, edit `src/data/contact.js`.

## Credits

Built by [Monica](https://github.com/moonformoonica) with contributions from [Ghefira Meyta](https://github.com/Ghefirameytaa) for Gressoy Indonesia.
