# FVI Course

A single-page, audio-narrated course on the Flow Value Investing framework. Find value gaps, time the entry, execute with options.

## Structure

```
fvi-course/
├── index.html          # The course (HTML, CSS, JS all in one file)
├── audio/              # Voiceover files per chapter
│   ├── 00-intro.mp3
│   ├── 01-value-chain.mp3
│   ├── 02-semiconductors.mp3
│   ├── 03-roic.mp3
│   ├── 04-sotp-dell.mp3
│   ├── 05-reverse-dcf.mp3
│   ├── 06-timing.mp3
│   ├── 07-options-spreads.mp3
│   └── 08-wrap.mp3
├── README.md
└── .gitignore
```

## Local preview

Open `index.html` directly in a browser, or run a local server (recommended, so audio paths and fetches behave the same as in production):

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Dependencies

Loaded from CDN at runtime, nothing to install locally:

- Chart.js (interactive charts for ROIC, SOTP, reverse DCF, options spreads)
- Google Fonts (Cormorant Garamond, IBM Plex Sans, IBM Plex Mono)

## Chapters

| # | Chapter |
|---|---------|
| 00 | Welcome |
| 01 | Market & Industry |
| 02 | Fundamental Analysis |
| 03 | Valuation |
| 04 | Value Gaps & Timing |
| 05 | Options Strategies |
| 06 | Putting It Together |

## Editing

Everything lives in `index.html`. To swap audio, replace the matching mp3 in `/audio/` keeping the same filename. To change voiceover text or visuals, edit the relevant `<section>` in the HTML.

## License

All rights reserved. © Flow Value Investing.
