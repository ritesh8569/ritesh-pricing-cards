# Project 03 — Responsive Product Pricing Cards

A responsive SaaS pricing section built with HTML, CSS and vanilla JavaScript for the InternCircle Full Stack Web Development Project 03.

## Features
- Three plans: Starter, Pro and Team
- Monthly / Yearly billing toggle
- Sample INR prices; yearly billing is approximately 20% cheaper
- Popular plan highlighted with a ribbon and accent border
- CSS Grid layout, rounded cards and soft shadows
- Smooth hover lift and shadow transitions
- Reduced-motion support with `prefers-reduced-motion`
- Mobile layout stacks cards and places Popular first below 800px
- Accessible toggle buttons using `aria-pressed`
- Visible keyboard focus styles

## Run locally
1. Download or clone this repository.
2. Open `index.html` in a browser, or use VS Code with Live Server.
3. Click Monthly and Yearly to confirm all prices and labels update.

## Price data
Each price is stored in HTML using `data-monthly` and `data-yearly` attributes. JavaScript reads those attributes to update the displayed values without repeating prices in the script. Prices are fictional sample values for this project.

## Publish with GitHub Pages
1. Create a **public** repository named `ritesh-pricing-cards`.
2. Upload `index.html`, `style.css`, `script.js` and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Choose **Deploy from a branch**, branch **main**, folder **/(root)**, then click Save.
5. Your live URL will look like:
   `https://YOUR-GITHUB-USERNAME.github.io/ritesh-pricing-cards/`

## Submission checklist
- Check monthly and yearly prices.
- Check all three cards and the Popular ribbon.
- Test hover effects on desktop.
- Test layout at 360px, 768px and 1280px widths.
- Navigate buttons with the keyboard and confirm visible focus.
