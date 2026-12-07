# Mnemo — AP Biology flashcards

An Anki-style flashcard app with **530 cards** for AP Biology **Units 1, 2, 3, 7 and 8**, scheduled with FSRS‑6 (the spaced‑repetition algorithm Anki uses) and paced for an exam on **15 December 2026**.

| Unit | Cards |
|---|---|
| 1 – Chemistry of Life | 93 |
| 2 – Cells | 105 |
| 3 – Cellular Energetics | 94 |
| 7 – Natural Selection | 117 |
| 8 – Ecology | 121 |

## Use it

Open the link you were sent. Nothing to sign up for, no account.

**iPhone:** open the link in **Safari** (from Gmail, tap the Safari icon first) → **Share** → **Add to Home Screen**. Study from the new Mnemo icon.
**Android:** open the link in **Chrome** → **⋮** → **Install app** / **Add to Home screen**.
**Computer:** just use the page, or install it from the browser's address bar (Chrome/Edge).

It works offline once installed.

## Your progress

- Saved **only on your own device**, inside the app. Nothing is uploaded.
- Progress in the Home Screen app and in the browser are separate — pick one and stick with it.
- To move to another device: **Settings → Export**, then **Settings → Import** on the other one.
- Deleting the Home Screen app or clearing the browser's website data deletes your progress — export first.

## Privacy

- No accounts, no tracking, no analytics, no ads, no cookies.
- Your cards and progress are stored **only on your device** (browser storage). The app never uploads them — there is no server to upload to; this is a static website.
- This version is locked down with a Content‑Security‑Policy that only lets it talk to its own site, and all code (including the install helper) is served from this site — nothing is loaded from Google, CDNs or other third parties.
- The publisher gets no visitor logs: they can't see who opened the link or what anyone studied. GitHub (which hosts the site) receives normal web‑server data such as your IP address when the page loads, like any website; it never receives your study data.
- Exporting is the only way data leaves your device, and only when you choose to.
- Honest limit: whoever controls this GitHub account could publish a different version later, and installed apps update automatically when online. Every change is public in this repo's history, so anyone can check what is served. Only use it if you trust the person who shared it.

## How it schedules

- About 89 new cards a day so every card is introduced by **12 Dec**; 13–14 Dec are review‑only.
- Cards you'd likely forget before the exam come back for one more review the day before.
- Different exam date? Deck ⚙ → **Options → Exam date**.

## About the cards

Written from the College Board *AP Biology Course and Exam Description* (effective Fall 2025) and cross‑checked against Khan Academy's AP/College Biology course. Topics the CED marks "beyond the scope of the AP Exam" are left out. 58 cards tagged `beyond-ced` go slightly further (from Khan Academy); suspend them in **Browse** (`tag:beyond-ced`) if you want only the required ones.

Not affiliated with or endorsed by the College Board. AP is a trademark of the College Board.

## Licence

MIT — see [LICENSE](LICENSE). The app is the single file `index.html`.
The install dialog is [pwa-install](https://github.com/khmyznikov/pwa-install) v0.7.0 by Gleb Khmyznikov (MIT, see `vendor/pwa-install-LICENSE.txt`), stored in `vendor/` so no third‑party server is contacted.
