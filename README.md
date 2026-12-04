# 💖 Happy Birthday My Love

A romantic, interactive single-page birthday website built with HTML, Tailwind CSS (CDN), and vanilla JavaScript. Designed to celebrate someone special with animations, memories, wishes, and surprises.

---

## ✨ Features

- Loading Screen — Animated heart pulse + progress bar shown for ~2.8s on load
- Hero Banner — Gradient background, glassmorphism card, title + CTA buttons
- Love Letter — Personal birthday message in a glowing pink glass card
- Reasons I Love You — 12 emoji cards with hover lift effect
- Memory Timeline — Alternating vertical journey (first chat → today)
- Photo Gallery — 6 images with hover zoom + click-to-open lightbox
- Future Dreams — List of shared dreams in glass pills
- Birthday Wishes — Warm wishes card
- Surprise Gift — Clickable shaking gift reveals message + confetti
- Countdown Timer — Live hours/minutes/seconds counter
- Promises — 6 "I promise you" cards
- Ending Note — Thank-you message with signature
- Floating Hearts — Animated emoji hearts drifting upward in the background

---

## 🛠 Tech Stack

- HTML5 — semantic single-page structure
- Tailwind CSS 3.4.17 (CDN) — utility styling
- Google Fonts — Great Vibes (script) + Poppins (body)
- Vanilla JavaScript — loader, reveal-on-scroll, lightbox, gift, confetti, countdown
- CSS Animations — gradient shift, heart pulse, float, shake, progress bar

No build step. No dependencies to install. Just open the file.

---

## 📁 Project Structure

/
├── index.html          # The full page (HTML + CSS + JS)
├── m1.avif             # Gallery image 1
├── m2.avif             # Gallery image 2
├── m3.avif             # Gallery image 3
├── m4.png              # Gallery image 4
├── m5.png              # Gallery image 5
└── m7.png              # Gallery image 6

NOTE: The gallery references m1.avif, m4.png, m2.avif, m3.avif, m5.png, and m7.png. Make sure these files exist in the same folder as index.html, or replace the src paths with your own image URLs.

---

## 🚀 Getting Started

1. Download / copy the HTML file and rename it index.html.
2. Add your images with the filenames listed above (or edit the <img src="..."> tags).
3. Open index.html in any modern browser — that's it.

For local hosting with a live server:

# Python
python -m http.server 8000

# Node
npx serve .

Then visit http://localhost:8000.

---

## 🎨 Customization Guide

### Text content
Every editable element carries a data-template-id attribute (e.g. hero-title, letter-line-1, reason-1-text). Search for these IDs to quickly find and replace copy.

### Colors
Edit the CSS variables in :root:

:root {
  --primary:   #FF4F81;  /* main pink */
  --secondary: #FFB6C1;  /* soft pink */
  --gold:      #FFD700;  /* accent gold */
  --dark:      #0F172A;  /* deep navy */
  --bg:        #FFF9FB;  /* page background */
}

### Countdown target
The countdown is a placeholder and currently counts down to tomorrow at midnight. To target the real birthday, edit updateCountdown():

// Replace this:
let target = new Date(now.getFullYear(), now.getMonth(), now.getDate() + 1);

// With your date (month is 0-indexed):
let target = new Date(2025, 11, 25, 0, 0, 0); // Dec 25, 2025, 12:00 AM

Note: as written, once the target passes, the timer stops updating (the if (diff <= 0) return; guard). Consider handling the "it's here!" state.

### Photos
Swap the six gallery <img> files. Keep the onclick="openLightbox(n)" indices in sync (0–5).

### Gift message
Edit the text inside #gift-message (data-template-id="gift-message-text").

---

## 📱 Responsive Design

- Mobile-first Tailwind grid (grid-cols-2 → md:grid-cols-3 → lg:grid-cols-4)
- Fluid typography via clamp() on headings
- Viewport meta tag included for proper mobile scaling
- Touch-friendly click targets (gallery, gift box)

---

## ⚠️ Known Limitations

- Tailwind via CDN — fine for a personal page, but not recommended for production performance. Use a compiled build if needed.
- backdrop-filter — glassmorphism may not render in very old browsers.
- Countdown placeholder — see customization above.
- Images must exist locally — missing files show broken images.

---

## 💝 A Note

This page is meant to be personal. Take the extra minute to rewrite the letter, wishes, and promises in your own words — that's what will make it truly special.

Made with love, late nights, and a lot of pink. 💗

---

Forever & Always Yours 💗
