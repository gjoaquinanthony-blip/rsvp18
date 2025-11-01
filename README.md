# Therese 1st Birthday — Journey-Only Website (Git Ready)

This repository contains a working static site for Therese's 1st birthday.

## What’s included
- Journey-only gallery: **From the Womb to One — Therese’s Journey** (flip cards)
- Entrance: soft zoom + fade (no curtain)
- Background music: gentle piano loop with safe autoplay fallbacks
- Soft blush theme + gold end message
- Responsive, keyboard-friendly, no console errors

## Files
- `index.html` — main page
- `style.css` — styles (responsive + blush theme)
- `script.js` — JS (entrance timing, music, flip-cards, accessibility)
- `month_00.jpg`–`month_13.jpg` — enhanced journey images (ultrasound → newborn → months 1–12)
- `happy_birthday_piano.mp3` — background music
- `entrance_photo.jpeg` — entrance image

## How to use locally
1. Download and unzip this package.
2. Open `index.html` in your browser.

## Deploy to GitHub Pages
1. Create a new GitHub repo (public).
2. Upload **all files in this ZIP** to the **root** of the repo (no subfolders).
3. In your repo, go to **Settings → Pages**:
   - Source: **Deploy from a branch**
   - Branch: **main** (or `master`), folder: **/** (root)
4. Save and open the Pages URL shown by GitHub.
5. If updates are not visible, **hard refresh** (Cmd+Shift+R / Ctrl+F5) or try an incognito tab.

## Notes
- If your browser blocks autoplay, the music starts on the first tap/keypress.
- Flip-cards: tap/click (or press **Enter/Space**) to flip. Opening one closes others.
