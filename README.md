# World Clock

<p>
  <a href="https://shashankpoojari.github.io/World-Clock-Test-Project/"><img src="https://img.shields.io/badge/Live_Demo-GitHub_Pages-0F8A5F?style=flat-square&logo=github&logoColor=white" alt="Live Demo"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-CC0_1.0-9E630D?style=flat-square" alt="License: CC0-1.0"></a>
  <a href="index.html"><img src="https://img.shields.io/badge/Dependencies-0-10B981?style=flat-square" alt="Dependencies: 0"></a>
  <a href="index.html"><img src="https://img.shields.io/badge/Offline-Ready-6E8EF5?style=flat-square" alt="Offline Ready"></a>
  <a href="https://github.com/shashankpoojari/World-Clock-Test-Project/stargazers"><img src="https://img.shields.io/github/stars/shashankpoojari/world-clock-test-project?style=flat-square&color=B47415" alt="GitHub Stars"></a>
  <a href="https://github.com/shashankpoojari/World-Clock-Test-Project/commits"><img src="https://img.shields.io/github/last-commit/shashankpoojari/world-clock-test-project?style=flat-square&color=4D5B76" alt="Last Commit"></a>
  <a href="https://github.com/shashankpoojari/World-Clock-Test-Project"><img src="https://img.shields.io/github/repo-size/shashankpoojari/world-clock-test-project?style=flat-square&color=5E6C87" alt="Repo Size"></a>
</p>

<p>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
</p>

A self-contained, single-file web app that displays live clocks for every IANA time zone supported by the browser, built with native HTML, CSS, and JavaScript (`Intl.DateTimeFormat`). No frameworks, no build step, no external requests — works completely offline.

**[Live Demo →](https://shashankpoojari.github.io/World-Clock-Test-Project/)**

## What's Inside

Everything lives in one file (`index.html`), pairing a pinned local-time hero banner with a searchable, filterable grid of 400+ world clocks and an interactive meeting-time converter.

| Capability | Details |
| :--- | :--- |
| **Live Analog Brand Icon** | Header SVG clock with independent hour, minute, and second hands synced to your local time zone and Time Converter previews |
| **Local Timezone Hero** | Auto-detects your IANA time zone, displaying live tabular-nums time, full date, UTC offset, short abbreviation, time-of-day badge, and one-click copy |
| **Time Converter** | ±12-hour scrubber in 15-minute steps to preview any moment across all zones with `Tomorrow` / `Yesterday` day-shift badges and one-click **Back to Live** |
| **Multi-Token Search** | Filter by city, region, IANA identifier, short abbreviation (`PST`, `IST`, `CET`, `JST`), or padded/unpadded UTC offset (`+05:30`, `+5:30`, `-8`) |
| **Pinning, Regions & Sorting** | Star cities to keep them at the top, filter by region (`All`, `Pinned`, `Americas`, `Europe`, `Asia`, `Africa`, `Pacific`, `Australia`, `Other`), and sort by proximity, UTC offset, or city name |
| **12h / 24h Format** | Segmented toggle using `hourCycle: 'h23'` (midnight renders as `00:00:00`, not `24:00:00`) and `h12`, saved in `localStorage` |
| **Light & Dark Theme** | Circular radial reveal powered by the View Transitions API (`document.startViewTransition`) with a smooth CSS cross-fade fallback, OS `prefers-color-scheme` sync, and zero flash of wrong theme on load |
| **24-Hour Day Progress** | Each card includes a subtle 24-hour progress bar and an accessible time-of-day badge (`Midnight`, `Late Night`, `Dawn`, `Morning`, `Midday`, `Afternoon`, `Evening`, `Night`) |
| **Accessibility** | WCAG 2.1 AA contrast across both themes, keyboard shortcuts, `role="switch"` and `aria-pressed` states, and full `prefers-reduced-motion` support |

## Quick Start

Open `index.html` directly in any modern browser — no server or installation required.

```bash
git clone https://github.com/shashankpoojari/World-Clock-Test-Project.git
cd World-Clock-Test-Project
# Open index.html in your browser
```

## Controls & Keyboard Shortcuts

| Input | Action |
| :--- | :--- |
| `/` | Focus the search bar from anywhere on the page |
| `Esc` | Clear the active search query while focused |
| **Time Converter** | Toggle the ±12h preview scrubber; click **Back to Live** to resume real-time ticking |
| **Star button** | Pin or unpin a city (persisted in `localStorage`) |
| **Copy button** | Copy formatted city, IANA ID, UTC offset, time, and date to clipboard |
| **Sun / Moon switch** | Toggle Light or Dark mode with a radial reveal from the switch |

## Architecture & Engineering Notes

- **Zero-FOUT Theme Boot:** A small inline script in `<head>` resolves the saved or system theme and sets `data-theme` before first paint, then re-enables transitions after the initial frame.
- **DST-Safe Offset Math:** Offsets are computed from `Intl.DateTimeFormat.prototype.formatToParts()` and `Date.UTC()` rather than re-parsing locale strings, avoiding local DST gap errors and handling fractional offsets such as `+05:30`, `+05:45`, and `+13:45`.
- **Viewport-Scoped Updates:** `Intl.DateTimeFormat` instances are cached per time zone, and an `IntersectionObserver` limits per-second DOM updates to visible cards. A drift-corrected second-aligned timer pauses automatically when `document.hidden` is true.
- **Graceful Fallbacks:** Storage calls are wrapped in `try/catch` for restricted or sandboxed contexts, clipboard copy falls back to `document.execCommand('copy')`, and browsers without `Intl.supportedValuesOf('timeZone')` fall back to a curated list of 26 major zones.

## Customization

### Runtime Defaults

Edit `window.WORLD_CLOCK_CONFIG` near the top of the main `<script>` block in `index.html`:

```js
window.WORLD_CLOCK_CONFIG = {
    defaultFormat: '12h',          // '12h' or '24h'
    defaultSort: 'proximity',      // 'proximity' | 'offset-asc' | 'offset-desc' | 'alpha'
    scrollTopThresholdPx: 420,     // Scroll distance before showing the back-to-top button
    observerRootMargin: '260px 0px',
    fallbackTimeZones: [ /* ... */ ]
};
```

### Theme Tokens

All colors, contrast-checked badge palettes, shadows, and transition timings are defined as CSS custom properties under `:root` (Light) and `[data-theme="dark"]` (Dark) in the `<style>` block of `index.html`.

## Project Structure

```text
World-Clock-Test-Project/
├── index.html   # Complete app (HTML structure, CSS theme/layout, JS engine)
├── README.md    # Documentation
└── LICENSE      # CC0-1.0 public domain dedication
```

## Author & License

Built by **[Shashank Poojari](https://github.com/shashankpoojari)** and released under the **CC0-1.0** license (Public Domain). See `LICENSE` for full terms.
