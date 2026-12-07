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

Open **https://mnemo-apbio.github.io/**. No account, nothing to sign up for. **Install it as an app before you start studying** — the page shows numbered steps for your device:

- **iPhone/iPad:** if it opened inside Google Chat or Gmail, tap the compass icon to open it in Safari (Chrome works too). Then ••• → Share (or the Share square ↑) → View More / scroll → **Add to Home Screen** → keep "Open as Web App" on → Add.
- **Android:** tap **Install** when Mnemo asks, or Chrome ⋮ → Install app. Samsung Internet: ≡ → Add page to → Home screen.
- **Computer:** click the install icon in the address bar (Chrome/Edge), or Mac Safari: File → Add to Dock. School computer blocks installing? Just bookmark it — it works the same.

It works offline once installed.

## Your progress

- Saved **only on your own device**. Nothing is uploaded.
- **iPhone/iPad and Mac Safari:** the installed app keeps its own progress, separate from the browser tab — install first, then always study from the app icon.
- **Chrome/Edge (computers, Chromebook) and Android:** the installed app and the browser share the same progress.
- No sync between devices — pick **one** device to study on. **Settings → Export** / **Import** copies everything to another device and *replaces* what is there.
- Clearing website data, deleting the app, or a school computer that wipes data on sign‑out erases progress — use Export as a backup.

## Privacy

- No accounts, no tracking, no analytics, no ads, no cookies.
- Your cards and progress are stored **only on your device** (browser storage). The app never uploads them — there is no server to upload to; this is a static website.
- This version is locked down with a Content‑Security‑Policy that only lets it talk to its own site, and all code (including the install helper) is served from this site — nothing is loaded from Google, CDNs or other third parties.
- The publisher gets no visitor logs: they can't see who opened the link or what anyone studied. GitHub (which hosts the site) receives normal web‑server data such as your IP address when the page loads, like any website; it never receives your study data.
- Exporting is the only way data leaves your device, and only when you choose to.
- Honest limit: whoever controls this GitHub account could publish a different version later, and installed apps update automatically when online. Every change is public in this repo's history, so anyone can check what is served. Only use it if you trust the person who shared it.

## How it schedules

- New cards are spread so every card is introduced by **12 Dec** (about 90 a day if you start on 7 Dec, more if you start later; the app shows your exact number); 13–14 Dec are review‑only.
- Cards you'd likely forget before the exam come back for one more review the day before.
- Different exam date? Deck ⚙ → **Options → Exam date**.

## About the cards

Written from the College Board *AP Biology Course and Exam Description* (effective Fall 2025) and cross‑checked against Khan Academy's AP/College Biology course. Topics the CED marks "beyond the scope of the AP Exam" are left out. 58 cards tagged `beyond-ced` go slightly further (from Khan Academy); suspend them in **Browse** (`tag:beyond-ced`) if you want only the required ones.

Not affiliated with or endorsed by the College Board. AP is a trademark of the College Board.

## Licence

MIT — see [LICENSE](LICENSE). The app is the single file `index.html`.
The install dialog is [pwa-install](https://github.com/khmyznikov/pwa-install) v0.7.0 by Gleb Khmyznikov (MIT, see `vendor/pwa-install-LICENSE.txt`), stored in `vendor/` so no third‑party server is contacted.
