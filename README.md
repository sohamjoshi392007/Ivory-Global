<div align="center">

<!-- Animated Wave Header Banner -->
<img src="https://capsule-render.vercel.app/api?type=soft&color=0:1C1917,50:6E4E1B,100:C59B48&height=210§ion=header&text=IVORY%20GLOBAL&fontSize=56&fontColor=FDFBF7&fontAlignY=42&desc=Artisanal%20Patisserie%20%E2%80%A2%20Heritage%20Roastery%20%E2%80%A2%20Est.%201815&descSize=18&descColor=EFE8DA&descAlignY=66&animation=fadeIn" width="100%" alt="Ivory Global Header Banner" />

<br/>

<!-- Animated Typing Tagline -->
<a href="https://ivoryglobal.netlify.app/">
  <img src="https://readme-typing-svg.demolab.com?font=Cormorant+Garamond&weight=700&size=26&duration=3200&pause=900&color=C59B48¢er=true&vCenter=true&width=720&lines=Brewed+in+the+Mists+of+Landour+Since+1815;Five+Countries+%E2%80%A2+India+%E2%80%A2+USA+%E2%80%A2+France+%E2%80%A2+UK+%E2%80%A2+Japan;Curated+Veg+%26+Non-Veg+Culinary+Craft;Multi-Currency+Ordering+%26+30-Min+Table+Hold" alt="Typing Animation" />
</a>

<br/><br/>

<!-- Live Website CTA Badge -->
<a href="https://ivoryglobal.netlify.app/">
  <img src="https://img.shields.io/badge/EXPERIENCE_LIVE_SITE-IVORYGLOBAL.NETLIFY.APP-A67C2E?style=for-the-badge&logo=googlechrome&logoColor=FDFBF7&labelColor=1C1917" alt="Visit Live Site" />
</a>

<br/><br/>

<!-- Status & Tech Badges -->
<img src="https://img.shields.io/badge/DEPLOYED_ON-NETLIFY-00C7B7?style=flat-square&logo=netlify&logoColor=white&labelColor=1C1917" alt="Netlify" />
<img src="https://img.shields.io/badge/HERITAGE-LANDOUR_1815-C59B48?style=flat-square&labelColor=1C1917" alt="Landour 1815" />
<img src="https://img.shields.io/badge/TIMINGS-8:00_AM_–_11:00_PM-4D6B53?style=flat-square&labelColor=1C1917" alt="Timings" />
<br/>
<img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
<img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=1C1917" alt="JavaScript" />
<img src="https://img.shields.io/badge/Responsive-Mobile_%26_Desktop-845F1E?style=flat-square" alt="Responsive" />

</div>
# Ivory Global — Patisserie & Roastery

A responsive cafe, patisserie, and roastery web application celebrating the heritage of **Ivory Global** (*Open in Landour Since 1815*) across five countries (**India, USA, France, UK, and Japan**), featuring both **Veg** and **Non-Veg** offerings, multi-currency region switching, table reservation details, and an interactive cart/payment drawer.

## Live Demo
* **Website:** [https://ivoryglobal.netlify.app/](https://ivoryglobal.netlify.app/)

---

## Key Highlights & Features
* **Heritage & Brand Story:** Highlights the Landour roots since `1815` with editorial typography (`Cormorant Garamond` and `Plus Jakarta Sans`), top scroll-progress ribbon, parallax hero motion, and animated counters.
* **Five-Country Showcase:** Displays branch cafe concepts across India, USA, France, UK, and Japan with veg and non-veg variety highlights.
* **Multi-Region & Currency Selector:** Dynamically updates region and currency context across India (`₹`), USA (`$`), France (`€`), UK (`£`), and Japan (`¥`).
* **Interactive Cart & Table Booking Flow:** Slide-out cart/payment drawer, table reservation guidance (`8:00 AM – 11:00 PM` operating window and `30-minute` reserved table hold after payment), and responsive mobile drawer.

---

## Website Flow Algorithm

1. **Initialize Application (`DOMContentLoaded`):**
   * Load Tailwind CSS configuration (`ivory`, `ink`, `bronze`, `sage`, `crimson` palettes) and initialize Lucide icons.
   * Attach scroll listeners for the top `#scroll-progress` bar, sticky `#navbar` styling, `#hero-parallax` effect, and `IntersectionObserver` scroll-reveal animations (`.anim-item` and `.counter`).
2. **Region & Currency Configuration (`setRegion`):**
   * Default region is set to `IN` (`₹`).
   * When the user selects a region (`IN`, `US`, `FR`, `UK`, `JP`) from `#region-select`, recalculate displayed prices and cart totals in the selected currency and trigger `#toast` feedback.
3. **Navigation & Section Exploration:**
   * Desktop users navigate via the top bar (`About`, `5 Countries`, `Menu`, `Book Table`, `Help & Support`); mobile/tablet users toggle the full-screen `#mobile-menu` drawer.
4. **Menu Browsing & Cart State Management:**
   * Users browse Veg and Non-Veg patisserie/roastery items, add or update quantities in the cart state, update `#cart-badge` and `#mobile-cart-count`, and display a confirmation `#toast`.
5. **Table Reservation & Checkout Flow:**
   * Users choose a branch/table slot within the `8:00 AM – 11:00 PM` window and open `#cart-drawer` via `toggleCart(true)`.
   * Complete payment via UPI, Card, Net Banking, or Wallet to confirm the order and activate the `30-minute` reserved table hold.

---

## Flowcharts & System Graphs

### 1. End-to-End User Journey Flowchart
```mermaid
flowchart TD
    A([User Opens Ivory Global]) --> B[Initialize UI, Scroll Progress & Animations]
    B --> C{Select Region / Currency?}
    C -- Yes --> D[Update Currency: IN ₹ / US $ / FR € / UK £ / JP ¥]
    C -- No --> E[Keep Default: India ₹]
    D --> F[Explore Page Sections]
    E --> F

    F --> G[About Landour 1815]
    F --> H[5 Countries Branch Gallery]
    F --> I[Veg & Non-Veg Menu]
    F --> J[Book a Table: 8 AM - 11 PM]

    I --> K[Add Items to Cart]
    K --> L[Update Cart Badge & Show Toast]
    L --> M[Open Cart & Payment Drawer]
    J --> M

    M --> N{Proceed to Payment?}
    N -- No --> F
    N -- Yes --> O[Select Method: UPI / Card / Net Banking / Wallet]
    O --> P[Confirm Order & Activate 30-Min Table Hold]
    P --> Q([Reservation & Order Confirmed])

```

### 2. UI Component & State Interaction Graph

```mermaid
graph LR
    subgraph Top_Navigation [Top Navigation & Controls]
        NAV[Sticky Navbar]
        REG[Region Selector]
        CART_BTN[Cart Trigger Button]
        MOB_BTN[Mobile Menu Toggle]
    end

    subgraph Content_Sections [Page Sections]
        HERO[Hero & Parallax]
        ABOUT[About & Counters]
        GAL[5 Countries Cards]
        MENU[Menu Grid]
        RES[Table Booking]
        SUP[Help & Support]
    end

    subgraph Overlays_Drawers [Interactive Overlays]
        DRAWER[Cart & Payment Drawer]
        MOB_DRAWER[Mobile Nav Drawer]
        TOAST[Floating Notification Toast]
    end

    REG -->|setRegion| MENU
    REG -->|setRegion| DRAWER
    REG -->|Notify| TOAST
    MENU -->|Add Item| DRAWER
    MENU -->|Update Count| CART_BTN
    MENU -->|Notify| TOAST
    CART_BTN -->|toggleCart| DRAWER
    MOB_BTN -->|toggleMobileMenu| MOB_DRAWER
    MOB_DRAWER -->|Navigate| Content_Sections

```

### 3. Global Branch & Menu Distribution Overview

```mermaid
pie title Ivory Global Footprint Across 5 Countries
    "India (Landour - Flagship 1815)" : 20
    "USA (New York)" : 20
    "France (Paris)" : 20
    "UK (London)" : 20
    "Japan (Tokyo)" : 20

```

---

## Tech Stack

* **Markup & Styling:** HTML5, Tailwind CSS (CDN), custom CSS keyframe animations & glassmorphism utilities
* **Icons & Typography:** Lucide Icons, Google Fonts (`Cormorant Garamond`, `Plus Jakarta Sans`)
* **Diagrams:** Mermaid.js (natively rendered on GitHub)
* **Deployment:** Netlify

## Project Structure

```text
├── index.html
└── README.md

```
<br/>

<div align="center">

<!-- Animated Footer Banner -->
<img src="https://capsule-render.vercel.app/api?type=soft&color=0:C59B48,50:6E4E1B,100:1C1917&height=130§ion=footer&text=Crafted%20with%20Warmth%20%E2%80%A2%20Ivory%20Global&fontSize=22&fontColor=FDFBF7&fontAlignY=62&animation=fadeIn" width="100%" alt="Ivory Global Footer Banner" />

</div>

