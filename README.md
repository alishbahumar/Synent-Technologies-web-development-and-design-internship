# Synent-Technologies-web-development-and-design-internship
# ✈️ TravelEase — Premium Travel Agency Landing Page

A visually rich, fully responsive travel agency landing page built with **only HTML5 and CSS3** — no frameworks, no JavaScript. Built for the **Synent Technologies Web Development Internship**.

**Live sections:** Sticky glass navbar · Full-bleed hero · Popular destinations · Why choose us · Boarding-pass style tour packages · Testimonials · Gallery · Newsletter · Footer

---

## 🎯 Project Goal

Design and build a landing page for a fictional premium travel brand, **TravelEase**, that feels like a real, launch-ready company website rather than a student exercise — inspired by the visual quality of Airbnb, Booking.com, and Expedia.

## 🧱 Tech Stack

| Layer      | Choice                                   |
|------------|-------------------------------------------|
| Markup     | Semantic HTML5                            |
| Styling    | CSS3 (Grid, Flexbox, custom properties)   |
| Fonts      | Google Fonts — Playfair Display + Poppins |
| Icons      | Font Awesome 6 (CDN)                      |
| Images     | Unsplash (royalty-free, direct URLs)      |
| JavaScript | **None** — the mobile menu uses a pure-CSS checkbox toggle |

## 📁 Folder Structure

```
synent-task2-travelease-alishbahumar/
├── index.html      # Semantic markup for all sections
├── style.css       # Design tokens, layout, components, responsiveness
└── README.md       # Project documentation (this file)
```

## 🎨 Design System

- **Primary Blue** `#2563EB` — CTAs, links, primary actions
- **Sky Blue** `#38BDF8` — light-mode accents on dark backgrounds
- **Emerald** `#10B981` — secondary accent, success/trust cues
- **Gold** `#D4AF37` — "Most Popular" package highlight
- **Deep Navy** `#0B1730` — footer & newsletter backgrounds
- **Display type:** Playfair Display (headlines, luxury tone)
- **Body type:** Poppins (UI text, readability)

### Signature element
The **flight-path divider** — a dashed SVG route with an animated plane — stitches sections together instead of a generic wave shape, echoing the itinerary theme. The **Tour Packages** section reimagines pricing cards as **boarding passes**, complete with a perforated stub, barcode, and "Most Popular" badge.

## 📱 Responsiveness

Tested and tuned at:
- Desktop (1440px+)
- Laptop (1100px)
- Tablet (768–900px) — nav collapses into a CSS-only slide-in menu
- Mobile (< 640px) — single-column layout, no horizontal scroll

## ♿ Accessibility & Quality

- Semantic landmarks (`header`, `nav`, `section`, `footer`)
- Descriptive `alt` text on every image
- Visible focus states (`:focus-visible`)
- `prefers-reduced-motion` respected for all animations
- Mobile navigation built without JavaScript (checkbox-hack pattern)

## 🚀 Getting Started

No build step required.

```bash
git clone <repo-url>
cd synent-task2-travelease-alishbahumar
open index.html   # or double-click the file
```

## 📌 Credits

- Photography: [Unsplash](https://unsplash.com)
- Icons: [Font Awesome](https://fontawesome.com)
- Fonts: [Google Fonts](https://fonts.google.com)

---

**Author:** Alishba Humar
**Internship:** Synent Technologies — Web Development Internship, Task 2
**Repository:** `synent-task2-travelease-alishbahumar`
