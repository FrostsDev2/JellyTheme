# Johnon's Streaming

A Netflix-style theme for Jellyfin — black UI, red accents, carousel rows that pop on hover, a cinematic detail page, and proper layouts for **phone, desktop and TV**.

Built on top of [better-jellyfin-ui](https://github.com/tromoSM/better-jellyfin-ui) (Apache-2.0) and [abyss-jellyfin](https://github.com/AumGupta/abyss-jellyfin) (MIT). See `NOTICE`.

## 1 · Put it on GitHub
1. Create a **public** repo called `johnons-streaming`.
2. Upload everything in this folder (keep the `core/` and `options/` folders).
3. Wait a minute — jsDelivr serves any public repo automatically.

## 2 · Turn it on in Jellyfin
Dashboard → **General** → **Custom CSS code**, paste:

```css
@import url("https://cdn.jsdelivr.net/gh/FrostsDev2/johnons-streaming@main/theme.css");
@import url("https://cdn.jsdelivr.net/gh/FrostsDev2/johnons-streaming@main/options/Floating-header.css");
@import url("https://cdn.jsdelivr.net/gh/FrostsDev2/johnons-streaming@main/options/Scale-up-animation-on-hover-card.css");
```

Save, then hard-refresh (Ctrl/Cmd+Shift+R). Replace `YOUR-USER` with your GitHub username.

> Don't want GitHub? Paste the contents of `johnons-streaming.bundle.css` straight into the box.
> jsDelivr caches `@main` for up to ~12 h. Purge: `https://purge.jsdelivr.net/gh/YOUR-USER/johnons-streaming@main/theme.css`

## 3 · Options (add as extra `@import` lines, after `theme.css`)
| File | What it does |
|---|---|
| `Accent-color.css` | Swap the red for any colour |
| `Big-poster-hover.css` | Bigger pop on hover |
| `No-sibling-dim.css` | Don't dim neighbouring posters |
| `Lite-performance.css` | Kills blur/animation for weak TVs and old phones |
| `Sharp-corners.css` | Square posters/buttons |
| `Floating-header.css` | Floating pill header (from better-jellyfin-ui) |
| `Scale-up-animation-on-hover-card.css` | Backdrop-zoom on hover (better-jellyfin-ui) |
| `alternative-navigation-bar.css`, `Trickplay-support.css`, `iOS-toggle-styling.css`, `High-contrast-interface.css`, … | other better-jellyfin-ui options, unmodified |

Skip `Change-color-preference.css` — it resets the accent to pink. Use `Accent-color.css` instead.

## 4 · Notes
- Works with Jellyfin 10.9+ web (also the browser-based TV/Android TV/webOS/Tizen clients, which load the same custom CSS). **Native** apps (Swiftfin, Findroid, Roku, Jellyfin for Android TV native UI) ignore server CSS.
- The home-screen full-width hero banner isn't pure CSS — add the *Jellyfin Spotlight / Featured* style plugin if you want one; the theme will style it.
- CSS can't create a bottom tab bar on mobile; the theme swaps in swipe rows, 44px touch targets, full-width Play and bottom-sheet menus instead.
