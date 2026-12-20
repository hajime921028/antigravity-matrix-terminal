# Matrix Terminal — Antigravity UI Theme

A classic CRT phosphor-green **Matrix Terminal** UI theme plugin for Google Antigravity, featuring WCAG AA-compliant contrast, terminal syntax highlighting, and lightweight animated SVG digital rain wallpapers for both Home and Chat views.

## Features

- **Classic CRT Phosphor Palette**: Deep phosphor-black canvas (`#050a06`), vibrant Matrix green primary accents (`#00e640`), eye-friendly soft green-white body copy (`#c9f7d0`), and a "Red Pill" crimson error accent (`#ff4d6d`).
- **WCAG AA Accessible**: Every text, link, code, status badge, and syntax comment pairing passes WCAG AA contrast thresholds for comfortable long coding sessions.
- **Animated SVG Digital Rain Wallpapers**:
  - **Home (`assets/matrix-rain-home.svg`)**: 3-layer parallax falling Katakana & digit streams with subtle CRT scanlines and glowing lead glyphs.
  - **Chat (`assets/matrix-rain-chat.svg`)**: Low-opacity (`0.22`), slower ambient rain concentrated along the outer edges to keep conversation prose and code blocks crisp and legible.
  - **Reduced Motion Support**: Automatically pauses animations when `prefers-reduced-motion: reduce` is enabled.
- **Zero External Dependencies**: Pure JSON + self-contained UTF-8 SVG assets.

## Installation

Clone this repository directly into your Antigravity plugins directory:

### Quick Install with GitHub CLI (`gh`)

**macOS / Linux:**
```bash
gh repo clone hajime921028/antigravity-matrix-terminal ~/.gemini/config/plugins/matrix-terminal
```

**Windows (PowerShell):**
```powershell
gh repo clone hajime921028/antigravity-matrix-terminal "$env:USERPROFILE\.gemini\config\plugins\matrix-terminal"
```

### Standard Install with `git`

**macOS / Linux:**
```bash
git clone https://github.com/hajime921028/antigravity-matrix-terminal.git ~/.gemini/config/plugins/matrix-terminal
```

**Windows (PowerShell):**
```powershell
git clone https://github.com/hajime921028/antigravity-matrix-terminal.git "$env:USERPROFILE\.gemini\config\plugins\matrix-terminal"
```

## Applying the Theme

1. Open Antigravity and go to **Settings > Appearance > Preset** (or open the **Matrix Terminal** plugin page under **Customizations / Plugins**).
2. Make sure the **Matrix Terminal** plugin is enabled, then select **Matrix Terminal** (or click **Apply** on the theme card).
3. Open **New chat** (Home) or any conversation to see the animated digital rain wallpapers.

> **Tip:** To revert anytime, select `Default` under **Settings > Appearance > Preset**.

## Updating

```bash
cd ~/.gemini/config/plugins/matrix-terminal && git pull
```

## Customization

Edit `themes/matrix-terminal.json` to tweak:
- `wallpapers.chat.opacity` (default `0.22`) — adjust how subtle or visible the chat digital rain is.
- `wallpapers.home.opacity` (default `0.9`) — adjust the Home digital rain intensity.
- `seeds` and `syntax` — customize any UI or Prism syntax highlighting hex color.

## License

[MIT](LICENSE)
