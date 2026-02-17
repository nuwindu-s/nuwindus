# Nuwindu Satyana - Portfolio Website

This is a portfolio website inspired by [Adham Dannaway](https://www.adhamdannaway.com/), featuring a "Designer vs. Coder" split-screen interactive hero section.

## Features
- **Interactive Hero:** Move your mouse across the screen to reveal the "Designer" (Creative) vs. "Coder" (Technical) personas.
- **Responsive Design:** Works on mobile (stacks vertically).
- **Modern UI:** Clean typography, glassmorphism effects on cards.
- **Project Showcase:** Highlights your academic and side projects.

## How to Customize
1. **Hero Image:**
   - Currently, the hero uses a text-based effect because we didn't have your photo.
   - To add the classic "face split" effect:
     - Place a photo of your "Designer" self in the `layer-top` background.
     - Place a photo of your "Coder" self in the `layer-bottom` background.
     - Edit `style.css` to add `background-image: url('your-photo.jpg')` to `.layer-top` and `.layer-bottom`.

2. **Colors:**
   - Change the primary colors in `style.css` (look for `#ff4757` and `#61dafb`).

## Deployment
You can host this for free on **GitHub Pages** or **Vercel**.
1. Upload these files to a GitHub repository.
2. Go to Settings > Pages and enable GitHub Pages.
