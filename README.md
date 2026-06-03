# 🏠 Built for Agents – Conversion Website for UK Estate Agencies

> **Live Demo:** [builtforagents.co.uk](https://www.builtforagents.co.uk)

A **high-converting SaaS landing page** for "Built for Agents" — a service that builds conversion-engineered websites specifically for UK estate agencies. Positioned around a powerful AI-era problem: *when AI gives a buyer one answer, your site has to be the one that closes.*

---

## 📸 Screenshots

### Hero Section
![Hero Section](./screenshots/hero.png)

### The Problem Section
![The Problem](./screenshots/problem.png)

---

## ✨ Features

| Feature | Description |
|---|---|
| 🎯 **Bold Problem-First Headline** | Opens with the AI disruption framing — instantly relevant to estate agents |
| 🖥️ **Live Product Preview** | Right-side mockup shows an actual estate agency site (Onslow & Co) |
| ⚡ **7-Day Delivery Promise** | "Live in 7 days" — strong, specific conversion hook |
| 📞 **Discovery Call CTA** | "Book a 20-minute discovery call" — low-friction entry point |
| 🔢 **Numbered Problem Framework** | 3-point "The Problem" section with large numerals for visual impact |
| 💰 **Pricing Page** | Transparent pricing for UK estate agency market |
| ❓ **FAQ Section** | Objection handling built into the page |
| 🎨 **Minimal Editorial Design** | Muted blue-grey palette, large serif typography, premium feel |
| 📱 **Fully Responsive** | Mobile-optimised layout |

---

## 🛠️ Tech Stack

- **Next.js / React** – Server-side rendered SaaS landing page
- **Tailwind CSS** – Utility-first styling system
- **Vercel** – Hosting & deployment
- **TypeScript** – Type-safe components

---

## 🎨 Design System

```css
/* Color Palette */
--teal-dark:    #1E3A3A;   /* CTA buttons, logo badge */
--blue-grey:    #D4DCE0;   /* Hero gradient background */
--off-white:    #F5F4F0;   /* Page & problem section bg */
--text-dark:    #1A1A1A;   /* Headings */
--text-muted:   #6B7280;   /* Subheadings, body */
--number-grey:  #CBD5E0;   /* Large decorative numerals */
```

**Typography:**
- Large editorial serif — Headlines (`font-size: clamp(3rem, 7vw, 5rem)`)
- `Inter` / `DM Sans` — Navigation and body

---

## 📁 Project Structure

```
built-for-agents-website/
├── app/
│   ├── page.tsx              # Main landing page
│   ├── layout.tsx            # Root layout & metadata
│   └── globals.css           # Global styles
├── components/
│   ├── navbar.tsx            # Sticky nav with CTA
│   ├── hero.tsx              # Split hero with product mockup
│   ├── problem.tsx           # Numbered 3-point problem section
│   ├── pricing.tsx           # Pricing cards
│   └── faq.tsx               # FAQ accordion
└── screenshots/
    ├── hero.png
    └── problem.png
```

---

## 💡 The Problem Framework (from the website)

| # | Problem Statement | Impact |
|---|---|---|
| **01** | AI compresses property search to a single answer | **There's no second tab.** |
| **02** | If your site doesn't earn trust in 5 seconds, buyer is gone | **You're losing them on the homepage, not on price.** |
| **03** | Most agency sites were built as brochures | **Now the website is the decision.** |

---

## 🚀 Getting Started

```bash
git clone https://github.com/YOUR_USERNAME/built-for-agents-website
cd built-for-agents-website
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 🎯 Key Conversion Design Decisions

- **AI-era framing in headline** — immediately resonates with estate agents worried about AI disruption
- **Product mockup on the right** — shows the actual deliverable before the buyer scrolls
- **"Bring nothing"** micro-copy — removes all friction from the CTA
- **7-day delivery** — specific promise that eliminates "how long will this take?" objection
- **Large serif numerals** — editorial feel signals premium, not template
- **Muted blue-grey hero gradient** — feels calm, trustworthy — perfect for UK property market

---

## 🌐 Navigation

| Page | Description |
|---|---|
| **The problem** | 3-point AI disruption framework |
| **Pricing** | Transparent packages for UK agencies |
| **FAQ** | Objection handling |
| **Book a call** | 20-minute discovery call booking |

---

*Built by **Alae Eddine** – KI Architekt & Web Developer*
