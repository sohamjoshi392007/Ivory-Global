<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1C1917,45:6E4E1B,100:C59B48&height=230&section=header&text=IVORY%20GLOBAL&fontSize=58&fontColor=FDFBF7&fontAlignY=38&desc=Artisanal%20Patisserie%20%E2%80%A2%20Heritage%20Roastery%20%E2%80%A2%20Landour%20Since%201815&descSize=17&descColor=EFE8DA&descAlignY=60&animation=twinkling" width="100%" alt="Ivory Global header banner" />

<a href="https://ivoryglobal.netlify.app/">
  <img src="https://readme-typing-svg.demolab.com?font=Plus+Jakarta+Sans&weight=600&size=18&duration=4500&pause=500&color=C59B48&center=true&vCenter=true&width=760&lines=Open+in+Landour+Since+1815+%7C+Veg+%26+Non-Veg+Patisserie+%26+Roastery;Five+Countries:+India+%7C+USA+%7C+France+%7C+UK+%7C+Japan;Open+Daily+8:00+AM+to+11:00+PM+%7C+30-Minute+Table+Hold+After+Payment" alt="Ivory Global tagline ticker" />
</a>

<br/>

<a href="https://ivoryglobal.netlify.app/"><img src="https://img.shields.io/badge/LIVE_DEMO-ivoryglobal.netlify.app-A67C2E?style=for-the-badge&logo=googlechrome&logoColor=FDFBF7&labelColor=1C1917" alt="Live demo" /></a>

<br/>

<img src="https://img.shields.io/badge/Hosted_on-Netlify-00C7B7?style=flat-square&logo=netlify&logoColor=white&labelColor=1C1917" alt="Hosted on Netlify" />
<img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
<img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=1C1917" alt="JavaScript" />
<img src="https://img.shields.io/badge/Responsive-Mobile_%26_Desktop-845F1E?style=flat-square" alt="Responsive design" />

</div>

---

# Ivory Global — Patisserie & Roastery

A responsive, single-page website for **Ivory Global**, a patisserie and heritage roastery that opened in **Landour in 1815** and now has branches in five countries: **India, USA, France, UK and Japan**. Visitors can browse a veg and non-veg menu, switch region and currency, add items to a cart, and reserve a table through a slide-out payment drawer.

**Live site:** https://ivoryglobal.netlify.app/

## Contents

- [Features](#features)
- [Screenshots](#screenshots)
- [Regions and currencies](#regions-and-currencies)
- [How it works](#how-it-works)
- [Diagrams](#diagrams)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Run locally](#run-locally)
- [Deploy](#deploy)
- [Notes and limitations](#notes-and-limitations)
- [Roadmap ideas](#roadmap-ideas)
- [Author](#author)

## Features

**Brand and design**
- Heritage storytelling around the Landour 1815 roots, set in *Cormorant Garamond* and *Plus Jakarta Sans*
- Scroll-progress ribbon, sticky navbar, parallax hero and animated counters
- Scroll-reveal animations powered by `IntersectionObserver`
- Glassmorphism UI touches and custom CSS keyframe animations

**Shopping and booking**
- Veg and non-veg patisserie and roastery menu
- Cart with quantity updates, live cart badge (desktop and mobile) and toast notifications
- Slide-out cart and payment drawer with UPI, Card, Net Banking and Wallet options
- Table booking between **8:00 AM and 11:00 PM**, with a **30-minute table hold** after payment

**Global experience**
- Five-country branch showcase
- Region selector that updates prices and cart totals in the local currency
- Fully responsive layout with a full-screen mobile menu

## Screenshots

<!--
Add screenshots to a /docs folder and uncomment:

<p align="center">
  <img src="docs/hero.png" width="48%" alt="Hero section" />
  <img src="docs/menu.png" width="48%" alt="Menu and cart" />
</p>
-->

*Screenshots coming soon. In the meantime, try the [live demo](https://ivoryglobal.netlify.app/).*

## Regions and currencies

| Region | Code | Currency | Branch city |
|---|---|---|---|
| India (default) | `IN` | ₹ | Landour (flagship, since 1815) |
| USA | `US` | $ | New York |
| France | `FR` | € | Paris |
| UK | `UK` | £ | London |
| Japan | `JP` | ¥ | Tokyo |

## How it works

1. **Startup (`DOMContentLoaded`)**: loads the Tailwind config (`ivory`, `ink`, `bronze`, `sage`, `crimson` palettes), initializes Lucide icons, and attaches listeners for `#scroll-progress`, `#navbar`, `#hero-parallax` and the scroll-reveal observer (`.anim-item`, `.counter`).
2. **Region and currency (`setRegion`)**: starts on `IN` (₹). Choosing a region in `#region-select` recalculates displayed prices and cart totals, then shows a `#toast`.
3. **Navigation**: desktop uses the top bar (About, 5 Countries, Menu, Book Table, Help & Support); mobile and tablet use the `#mobile-menu` drawer.
4. **Menu and cart**: adding or changing an item updates the cart state, `#cart-badge`, `#mobile-cart-count` and shows a `#toast`.
5. **Booking and checkout**: the user picks a branch and slot within opening hours, opens `#cart-drawer` via `toggleCart(true)`, pays with a chosen method, and the 30-minute table hold begins.

## Diagrams

### User journey

```mermaid
flowchart TD
    A([User opens Ivory Global]) --> B["Initialize UI, scroll progress and animations"]
    B --> C{"Change region?"}
    C -->|Yes| D["Update currency: ₹ / $ / € / £ / ¥"]
    C -->|No| E["Keep default: India ₹"]
    D --> F[Explore sections]
    E --> F

    F --> G["About: Landour 1815"]
    F --> H["5 Countries gallery"]
    F --> I["Veg and Non-Veg menu"]
    F --> J["Book a table: 8 AM - 11 PM"]

    I --> K[Add items to cart]
    K --> L[Update badge and show toast]
    L --> M[Open cart and payment drawer]
    J --> M

    M --> N{"Proceed to payment?"}
    N -->|No| F
    N -->|Yes| O["Choose UPI / Card / Net Banking / Wallet"]
    O --> P["Confirm order and start 30-min table hold"]
    P --> Q([Order and reservation confirmed])
```

### Components and state

```mermaid
graph LR
    subgraph Controls ["Navigation and controls"]
        NAV[Sticky navbar]
        REG[Region selector]
        CART_BTN[Cart button]
        MOB_BTN[Mobile menu toggle]
    end

    subgraph Sections ["Page sections"]
        HERO[Hero and parallax]
        ABOUT[About and counters]
        GAL[5 Countries cards]
        MENU[Menu grid]
        RES[Table booking]
        SUP[Help and support]
    end

    subgraph Overlays ["Overlays"]
        DRAWER[Cart and payment drawer]
        MOB_DRAWER[Mobile nav drawer]
        TOAST[Toast notification]
    end

    REG -->|setRegion| MENU
    REG -->|setRegion| DRAWER
    REG -->|notify| TOAST
    MENU -->|add item| DRAWER
    MENU -->|update count| CART_BTN
    MENU -->|notify| TOAST
    CART_BTN -->|toggleCart| DRAWER
    MOB_BTN -->|toggleMobileMenu| MOB_DRAWER
    MOB_DRAWER -->|navigate| Sections
```

## Tech stack

| Area | Tools |
|---|---|
| Markup | HTML5 |
| Styling | Tailwind CSS (CDN), custom CSS keyframes, glassmorphism utilities |
| Scripting | Vanilla JavaScript (no framework, no build step) |
| Icons | [Lucide](https://lucide.dev/) |
| Fonts | Google Fonts: Cormorant Garamond, Plus Jakarta Sans |
| Hosting | Netlify |

## Project structure

```text
Ivory-Global/
├── index.html    # Markup, Tailwind config, styles and JavaScript
└── README.md
```

## Run locally

No installation or build step is needed.

```bash
git clone https://github.com/sohamjoshi392007/Ivory-Global.git
cd Ivory-Global
```

Then either open `index.html` directly in your browser, or serve it locally:

```bash
python3 -m http.server 8000
```

Visit `http://localhost:8000`.

> An internet connection is required because Tailwind, Lucide and Google Fonts load from CDNs.

## Deploy

The site is static, so any static host works. For Netlify, either connect this repository (leave the build command empty and set the publish directory to the repo root) or drag the project folder into the Netlify dashboard.

## Notes and limitations

- The checkout flow is a front-end demonstration. No real payments are processed and no reservation data is stored on a server.
- Currency switching changes how prices are displayed; it does not use live exchange rates.

## Roadmap ideas

- [ ] Persist the cart across page reloads
- [ ] Connect a real payment gateway and a reservation backend
- [ ] Split `index.html` into separate CSS and JS files as the project grows
- [ ] Run an accessibility and performance audit (Lighthouse)

## Author

Built by [@sohamjoshi392007](https://github.com/sohamjoshi392007).

<br/>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:C59B48,55:6E4E1B,100:1C1917&height=140&section=footer&text=Crafted%20with%20Warmth%20%E2%80%A2%20Ivory%20Global&fontSize=22&fontColor=FDFBF7&fontAlignY=65&animation=twinkling" width="100%" alt="Ivory Global footer banner" />

</div>
