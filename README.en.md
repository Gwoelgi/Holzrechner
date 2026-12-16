<div align="center">

<img src="icon-192.png" width="96" alt="Holzrechner">

# Holzrechner

**Solid and stacked cubic metres and a volume table for round timber — timber tallying on your phone.**

Tally logs, measure stacks, estimate standing trees and hand over the finished timber list as a PDF.
Calculates per the German framework agreement for round-timber trade (RVR). No account, no server. Runs on iPhone, iPad, Android, Mac and Windows — offline in the forest too.

[![Open](https://img.shields.io/badge/%E2%96%B6%20Open-Web%20app-C8102E?style=for-the-badge&labelColor=262A2E)](https://gwoelgi.github.io/Holzrechner/)
[![Donate](https://img.shields.io/badge/%E2%98%95%20Support-Donate-262A2E?style=for-the-badge&labelColor=3E5C76)](https://donate.stripe.com/9B614nbxHfRagz05IQgYU05)

<img src="docs/vorschau.png" alt="Tally, log calculator, standing tree and volume table" width="100%">

<sub><a href="README.md">🇩🇪 Deutsch</a> · 🇬🇧 English</sub>

</div>

> [!NOTE]
> **Test phase:** This version is an early test to try the app in daily use and improve it. Later it may also appear on the App Store and Google Play. Feedback, bugs and requests are welcome — just open an [issue](../../issues).

> The app is in German and English. Switch the language under **Export → Settings → Sprache / Language**.

## Features

| | |
|---|---|
| 🪵 **Tally logs** | Tap a species, enter length and mid-diameter — done. The length stays for the next log. From 20 cm, add a second crosswise reading. |
| 📏 **Solid m³ per RVR** | π/4 × Ø² × length, diameter rounded down to full cm, solid m³ rounded to 2 decimals per log. |
| 🌳 **Bark deduction** | Measured over bark? The deduction comes automatically from the RVR table for spruce, fir, pine, larch, Douglas fir, beech, oak and ash. |
| 🏷️ **Size classes & grade** | D0 to D8 (optionally as L1a, L2b … older style) and grade A–D for every log. |
| 📷 **Pile by photo** | Photograph the end face of a pile, tap a folding rule or the pile width for scale, enter the log length – the app detects the logs on its own. You can move, enlarge, delete or add any circle. Result: solid m³ per log (RVR), stacked m³ with solid content, size classes and value, and the photo with numbered logs in the PDF. |
| 🪓 **Piles / stacked** | Length × average height × billet length = stacked m³, converted to solid m³ with the RVR factors or your own factor. |
| 🌲 **Standing tree** | Breast-height diameter (or girth with a tape) and height → estimated standing solid m³ by the extended Denzin formula. |
| 📖 **Volume table** | The table like in the book: solid m³ by diameter and length, freely adjustable, with look-up. |
| 💶 **Prices & value** | € per solid m³ by species, grade and size class — the value of each log and of the whole harvest is calculated. |
| 📄 **Timber list as PDF** | Summary by species and size class, piles, log list and signature fields. Plus CSV for Excel. |
| 🗂️ **Harvests** | Keep any number of tallies separate, copy and back them up. |

<div align="center">
<img src="docs/foto-polter-en.png" width="100%" alt="Pile by photo: scale, detect logs, result"><br>
<sub>Pile by photo: set the scale → detect and correct the logs → result</sub>
</div>

<div align="center">
<img src="docs/pdf-holzliste.png" width="520" alt="Timber list as PDF"><br>
<sub>Finished timber list as a PDF</sub>
</div>

## Install

The app is not downloaded from an app store — you add it to your home screen straight from the website. Takes under a minute.

### iPhone / iPad

1. Open **Safari** (not Chrome or another app) and go to: **https://gwoelgi.github.io/Holzrechner/**
2. Tap the **share icon** at the bottom — the square with an arrow pointing up. On some iOS versions it sits behind the **three dots "…"** next to the address bar.
3. Scroll **down** a little in the menu and tap **"Add to Home Screen"**.
4. Keep or change the name. If there is an **"Open as web app"** toggle, leave it on.
5. Tap **"Add"** at the top right.
6. Done — the **Holzrechner** icon is now on your home screen. Always start the app from that icon.

### Android

1. Open **Chrome** and go to: **https://gwoelgi.github.io/Holzrechner/**
2. Tap the **three dots ⋮** at the top right.
3. Choose **"Install app"** or **"Add to Home screen"**.
4. Confirm with **"Install"** / **"Add"**.
5. Done — the icon is on your home screen.

### Windows PC or Mac with Chrome or Edge

1. Open the link in **Chrome** or **Edge**: **https://gwoelgi.github.io/Holzrechner/**
2. Click the **install icon** on the right of the address bar (a screen with an arrow).
   If you can't see it: **Chrome:** menu ⋮ → "Cast, save and share" → "Install page as app". **Edge:** menu … → "Apps" → "Install this site as an app".
3. Click **"Install"**.
4. Done — the app opens in its own window and appears in the Start menu / Launchpad.

### Mac with Safari

1. Open the link in **Safari**: **https://gwoelgi.github.io/Holzrechner/**
2. In the menu bar choose **"File"** → **"Add to Dock …"**.
3. Click **"Add"**.
4. Done — the app sits in your Dock.

After installing, the app also works **offline**. Updates arrive automatically: fully close the app and open it again.

## Calculation rules

- **Solid m³ (Fm u.b.)** = π/4 × mid-diameter² × length. Diameter in cm rounded down to full cm; with two readings, the average. Rounded to 2 decimals per log (adjustable).
- **Bark deduction** per RVR annex VII (double bark thickness by over-bark diameter). Birch, alder and other broadleaf have no values there — beech is used instead.
- **Size classes** by mid-diameter under bark: D0 up to 9 cm, D1a 10–14, D1b 15–19, D2a 20–24, D2b 25–29, D3a 30–34, D3b 35–39, D4 40–49, D5 50–59, D6 60–69, D7 70–79, D8 from 80 cm.
- **Stacked → solid m³** (RVR): over bark 0.70 / 0.65 / 0.60, under bark 0.80 / 0.75 / 0.70 for 1 / 2 / 3 m billet length. These are averages — you can enter your own factor.
- **Pile by photo**: every detected circle counts as a log with the end-face Ø (rounded down to full cm) and the length you enter; solid m³ per RVR as above. Stacked m³ = area around all logs × length, giving the solid content. Note: the end face shows the diameter at the log end, not mid-length — the result is a good estimate, not a mill measurement. For best results, shoot straight on and hold the folding rule close to the end face.
- **Standing tree** by Denzin: DBH² ÷ 1000 standing solid m³, ± 3–5 % per metre of deviation from the species' normal height. This is an estimate, not a sale measure.

## Your data

- All harvests stay **on your device only** — no server, no account, nothing shared.
- **Photos** of photo piles are also stored only on the device and are included in the backup.
- **On a PC or Mac** the data is stored permanently too — in that browser on that computer. Chrome, Edge and Safari each keep their own data. Clearing the browser data ("cookies and site data") deletes it, and a private window stores nothing. Move everything between phone and PC with "Save backup" and "Load backup".
- Deleting the app icon also deletes the data. So save a backup now and then under **Export → Save backup**. "Load backup" brings everything back, on a new device too.

## License

© 2026 Gwoelgi — **All rights reserved.** Using the app via the web address is free. Copying, modifying, redistributing or publishing the code under another name is not permitted without permission. See the [LICENSE](LICENSE) file.

## Support

The Holzrechner is free. If it helps you, I'd be glad of a ⭐ here on GitHub or a small donation:

<a href="https://donate.stripe.com/9B614nbxHfRagz05IQgYU05"><img src="https://img.shields.io/badge/%E2%98%95%20Donate-any%20amount-C8102E?style=for-the-badge&labelColor=262A2E" alt="Donate"></a>

Also by me: **[Dachrechner](https://github.com/Gwoelgi/Dachrechner-)** — framing/cutting layout for carpenters · **[Zeiterfassung](https://github.com/Gwoelgi/Zeiterfassung)** — time clock with a PDF timesheet. · **[Zimmerer-Rechner](https://github.com/Gwoelgi/Zimmerer-Rechner)** — angles, 3-4-5, roof, stairs and spacing for carpenters
