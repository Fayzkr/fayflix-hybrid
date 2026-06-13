# Fayflix Hybrid

A Jellyfin theme that pairs a moody dark atmosphere with Apple typography and polish. Deep charcoal tones, SF Pro typeface, iOS dark-mode blue accent, and dramatic frosted-glass panels.

![Theme: Hybrid](https://img.shields.io/badge/theme-hybrid-0a84ff?style=flat-square)
![Jellyfin](https://img.shields.io/badge/jellyfin-compatible-00A4DC?style=flat-square)

---

## Preview

| What | How it looks |
|------|-------------|
| Background | Deep charcoal `#0a0a0e` |
| Accent | iOS Blue `#0a84ff` |
| Font | SF Pro (system-native on Apple devices, Inter elsewhere) |
| Glass | Dark tinted frost, `blur(18px) saturate(160%)` |
| Radii | 14 px cards · 22 px panels · pill tabs |

---

## Installation

### Method 1 — Paste the CSS (recommended)

1. Open your Jellyfin web interface and log in as an administrator.
2. Go to **Dashboard → General**.
3. Scroll down to the **Custom CSS** field.
4. Copy the contents of [`theme.css`](theme.css) and paste them in.
5. Click **Save** and hard-refresh your browser (`Cmd+Shift+R` / `Ctrl+Shift+R`).

### Method 2 — Import from GitHub (always up to date)

Paste this single line into the **Custom CSS** field instead:

```css
@import url('https://raw.githubusercontent.com/Fayzkr/fayflix-hybrid/master/theme.css');
```

> **Note:** Jellyfin's CSP may block external `@import` on some server configurations. If the theme does not load, use Method 1.

---

## Customisation

All design tokens live at the top of `theme.css` inside `:root { … }`. Override any variable by appending your own rules in the Custom CSS field after the import.

| Variable | Default | Purpose |
|----------|---------|---------|
| `--hy-accent` | `10, 132, 255` | Accent colour (R G B, no `rgb()`) |
| `--hy-bg` | `10, 10, 12` | Page background |
| `--hy-glass-tint` | `22, 22, 28` | Glass panel tint |
| `--hy-radius` | `14px` | Card corner radius |
| `--hy-radius-lg` | `22px` | Panel corner radius |

**Example — warmer background and green accent:**
```css
@import url('https://raw.githubusercontent.com/Fayzkr/fayflix-hybrid/master/theme.css');

:root {
    --hy-bg: 10, 8, 6;
    --hy-glass-tint: 20, 16, 12;
    --hy-accent: 48, 209, 88;
}
```

---

## Compatibility

- Jellyfin **10.9+** (tested on 10.9 and 10.10)
- All modern browsers (Chrome, Firefox, Safari, Edge)
- Desktop and mobile layouts

---

## Related

- [Fayflix Apple](https://github.com/Fayzkr/fayflix-apple) — same Apple polish on a pure black background
