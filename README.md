# DarkPattern Shield

A lightweight **Manifest V3** browser extension that automatically detects and highlights *dark patterns* on web pages—specifically pre-checked opt-in checkboxes and hidden subscription fees during checkout or account signup.

## Problem Solved
Many websites and digital services use deceptive interface tricks (*dark patterns*), such as pre-checking extra insurance or automatic subscription renewals without the user noticing. **DarkPattern Shield** scans page elements locally on the client side to give instant visual warnings before you complete a transaction.

## Key Features

![DarkPattern Shield Demo](demo.png)

- **Auto-Detection for Pre-Checked Opt-Ins:** Scans pre-checked `input[type="checkbox"]` elements and matches them against subscription trap, insurance, and hidden fee keywords.
- **Dynamic DOM Monitoring:** Uses `MutationObserver` to continuously detect deceptive elements on modern *Single Page Application* (SPA) sites that load content dynamically.
- **Zero-Server & Privacy-First:** All scanning runs 100% locally in your browser without sending any page data to external servers.

## Project Structure
- `manifest.json` — Extension configuration and permissions (Manifest V3)
- `content.js` — Core scanning logic and DOM monitoring (`MutationObserver`)
- `styles.css` — Visual highlight styling for flagged elements
- `popup.html` — Extension popup interface

## Tech Stack
- JavaScript (ES6+ / DOM Manipulation / MutationObserver)
- Chrome Extension Manifest V3
- HTML5 & CSS3

## Local Installation (Developer Mode)
1. Clone or download this repository to your local machine:
   ```bash
   git clone [https://github.com/naufal-luthfandaffa/darkpattern-shield.git](https://github.com/naufal-luthfandaffa/darkpattern-shield.git)
   ```
2. Open a Chromium-based browser (Google Chrome or Microsoft Edge) and go to `chrome://extensions/` or `edge://extensions/`.
3. Enable **Developer mode** in the top-right corner.
4. Click **Load unpacked** and select the `darkpattern-shield` folder.

## Roadmap
- [ ] One-click *Auto-Uncheck* button to clear all detected traps at once.
- [ ] Counter displaying the number of blocked/flagged traps inside `popup.html`.
- [ ] Detection for low-contrast or hidden *unsubscribe* buttons.

## Support & Contributing
If this tool helps protect your daily online transactions, consider giving the repository a **Star** or supporting further development via [Saweria](https://saweria.co/naufalique07).
