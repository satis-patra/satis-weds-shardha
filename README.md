# Satis & Shrada — Wedding Invitation

A mobile-first, static wedding invitation website built with HTML, CSS and vanilla JavaScript. It is ready to deploy with GitHub Pages.

## Preview locally
Open `index.html` in a browser, or run a local server from this folder:

```bash
python3 -m http.server 8000
```
Then visit http://localhost:8000.

## Deploy to GitHub Pages
1. Create a new GitHub repository (for example, `satis-shardha-wedding`).
2. Upload the contents of this folder to the repository root (keep `index.html`, `style.css`, `script.js`, and `assets/` together).
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. GitHub will publish the site and show its public URL in the Pages settings.

## Editing the invitation
- Names, family names, event dates, timings and venue are in `index.html`. The named portrait section uses images in `assets/people/`; update its captions and image paths there when changing people.
- Colours, typography, spacing and responsive layout are in `style.css`.
- Countdown target is in `script.js` (`weddingDate`).
- Replace photographs inside `assets/` while keeping the same filenames, or update the image paths in `index.html` and `style.css`.
- WhatsApp and other link previews use the Open Graph metadata in `index.html` and the artwork in `assets/social-preview.jpg`.
- Wishes submitted through the feedback section appear in the Google Form's Responses tab; link it to a Sheet there to review them in a spreadsheet.

## Details currently used
- Satis — son of Mr. Pramod Ku. Patra & Mamata Patra
- Shrada — daughter of Mr. Subhash Sahu & Sarika Sahu
- Haldi & Carnival — 9 February 2027, 10:30 AM onwards (Yellow dress code)
- Sangeet — 9 February 2027, 6:00 PM onwards
- Marriage Ceremony — 10 February 2027, 1:00 PM onwards
- Reception — 10 February 2027, 7:30 PM onwards
- Venue — Steel Club, Sector 9, Rourkela, Odisha, India

The venue links open a Google Maps search for the supplied venue name. Please verify the exact map pin before sharing widely.
