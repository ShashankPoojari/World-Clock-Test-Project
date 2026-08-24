# 🌍 World Clock

A lightweight, single-file web app that displays live clocks for every time zone your browser supports — built entirely with native JavaScript, CSS, and the `Intl` API. No frameworks, no build step, no dependencies.

**[Live Demo →](https://shashankpoojari.github.io/World-Clock-Test-Project/)**

> This started as a test project to explore browser-native time zone handling. It's intentionally a single HTML file — open it, read it, and it's all there.

<!-- 📸 Add a screenshot or GIF of the app here -->
<!-- ![World Clock screenshot](screenshot.png) -->

---

## Table of Contents

- [Features](#features)
- [Usage](#usage)
- [How It Works](#how-it-works)
- [Project Structure](#project-structure)
- [Customization](#customization)
- [License](#license)

---

## Features

| Feature | Description |
|---|---|
| 🕐 **Live Updates** | Every clock ticks in real time, refreshing once per second |
| 📍 **Local Time Zone Detection** | Automatically detects and highlights your own time zone |
| 🔍 **Search** | Filter time zones instantly by city or region name |
| ⏱️ **12h / 24h Format** | Switch time formats, with your choice remembered across visits |
| 🌗 **Light / Dark Theme** | A sliding switch with sun/moon icons (SVG, not emoji) toggles theme instantly, with every color transitioning smoothly — no jarring snaps. Auto-detects your system preference on first visit |
| 🎨 **Time-of-Day Labels** | Each clock is tagged and color-coded by time of day — Midnight, Dawn, Morning, Afternoon, Evening, Night, and more |
| ↕️ **Sorted by Proximity** | Time zones are sorted by how close their offset is to yours, so nearby zones surface first |
| 📱 **Responsive Layout** | Adapts cleanly from desktop grid to single-column mobile view |
| ♿ **Accessible Controls** | The theme switch is a proper `role="switch"` with `aria-checked`, keyboard-focusable, and respects `prefers-reduced-motion` |

---

## Usage

- **Search** — start typing in the search box to filter by city or region name.
- **Time format** — use the dropdown to switch between 12-hour and 24-hour display.
- **Theme** — click the sun/moon switch in the top-right corner to toggle Light/Dark; the whole page fades between themes smoothly.
- **Scroll to top** — a floating button appears once you've scrolled down; click it to jump back up.

Every card shows the current time, date, a time-of-day label, and the time difference relative to your local time zone.

---

## How It Works

Everything lives in one `index.html` file:

- **Time zones** are pulled from the browser via `Intl.supportedValuesOf('timeZone')` — no external API or hardcoded list.
- **Offsets** are calculated by comparing a date rendered in the target zone against the same instant rendered in UTC, so results stay accurate even across midnight/date-line boundaries.
- **Preferences** (theme, time format) persist across sessions using `localStorage`, and are loaded *before* the first render so there's no flash of the wrong format or theme on load.
- **Theme switching** is driven by a single `data-theme` attribute on `<html>`; a universal CSS transition rule ensures every themed element — text, backgrounds, borders, shadows — animates in sync rather than some elements snapping instantly.
- **Rendering** is handled by a single `WorldClock` class that builds the clock grid once, then updates just the text content of each card every second — no framework, no virtual DOM.

---

## Project Structure

```
index.html   → HTML structure, embedded CSS (in <style>), and JavaScript (in <script>)
```

- **CSS** uses custom properties (`:root` variables) for theming, so colors and spacing can be changed in one place.
- **JavaScript** is a single `WorldClock` class responsible for loading time zones, rendering clock cards, filtering by search, and handling the per-second update loop.

---

## Customization

- **Colors & theme** — edit the CSS variables under `:root` and `[data-theme="dark"]` in the `<style>` block.
- **Time zone list / sort order** — modify `loadTimeZones()` and `sortTimeZones()` in the script to change which zones appear or how they're ordered.
- **Time format persistence** — handled in `changeTimeFormat()` / `loadFormatPreference()`; remove the `localStorage` calls there if you don't want the preference remembered.
- **Theme switch icons** — the sun and moon are inline SVGs in the `.theme-switch` markup; swap the `<svg>` contents to change the icon set without touching any JavaScript.
- **Transition speed** — the theme fade duration (`0.35s`) is set on the universal `*` selector in the `<style>` block; adjust it in one place to speed up or slow down every themed transition at once.

---

## License

Released under the **CC0-1.0** license — public domain. Use, modify, and distribute freely.
See [LICENSE](LICENSE) for full details.
