# Omarchy Velvet

A dark theme for **Omarchy**, inspired by David Lynch and Frederick Elmes's *Blue Velvet* (1986): midnight cobalt skies, saturated crimson roses, sunlit white picket fences, warm porch tungsten, and the quiet neo-noir glow of **Omarchyton** after dusk.

![Omarchy Velvet Desktop Preview](preview.png)

## Install

Install and apply directly with Omarchy (installs as **Velvet** in `~/.config/omarchy/themes/velvet`):

```bash
omarchy theme install https://github.com/28allday/omarchy-velvet-theme
```

> Everything is driven cleanly from `colors.toml` — no code-executing theme overrides (`.lua`, terminal configs, or `vscode.json`) are shipped, so Omarchy generates every app and shell surface automatically with zero warnings.

## Wallpapers (9 × 4K UHD · 3840 × 2160) & Motion (OWE)

![Omarchy Velvet 4K Wallpaper Contact Sheet](wallpaper-contact-sheet.jpg)

All nine stills are 3840 × 2160 progressive JPEGs in `backgrounds/`. Animations in `backgrounds/intros/` and `backgrounds/loops/` are `2560 × 1440 @ 24 fps` silent BT.709 H.264 (`yuv420p`, `+faststart`) and are picked up automatically by **OWE** (`owed`). Every loop starts pixel-identical to its still frame for a seamless transition.

| # | 4K Still | Motion |
| --- | --- | --- |
| 1 | [1-velvet-roses.jpg](backgrounds/1-velvet-roses.jpg) — Crimson roses & sunlit white picket fence under bright cerulean sky | **Loop** ([8.0 s](backgrounds/loops/1-velvet-roses.mp4)) — Roses swaying gently in a summer breeze over the rigid fence |
| 2 | [2-omarchyton-dusk.jpg](backgrounds/2-omarchyton-dusk.jpg) — Blue-hour clapboard house, warm parlor light & vintage maroon sedan | Still |
| 3 | [3-parlor-glow.jpg](backgrounds/3-parlor-glow.jpg) — Walnut console CRT showing the noir revolver silhouette, lace doily & blue velvet drapes | **Loop** ([8.0 s](backgrounds/loops/3-parlor-glow.mp4)) — Subtle vintage 1986 CRT luminance flicker |
| 4 | [4-pine-billboard.jpg](backgrounds/4-pine-billboard.jpg) — Twilight highway beside the dark-olive *OMARCHYTON* lattice billboard | **Intro** ([5.0 s](backgrounds/intros/4-pine-billboard.mp4)) — Three gooseneck lamps flickering on left-to-right |
| 5 | [5-yellow-tulips.jpg](backgrounds/5-yellow-tulips.jpg) — Sunlit golden butter-yellow tulips before white pickets, pines & daytime sky | **Loop** ([8.0 s](backgrounds/loops/5-yellow-tulips.mp4)) — Golden tulips swaying gently in a summer breeze |
| 6 | [6-fire-engine.jpg](backgrounds/6-fire-engine.jpg) — Sunlit afternoon candy-apple red 1950s fire engine, waving fireman & dalmatian | Still |
| 7 | [7-omarchyton-police.jpg](backgrounds/7-omarchyton-police.jpg) — Hanging *OMARCHYTON POLICE* metal shield with weathered Omarchy emblem on terracotta brick | Still |
| 8 | [8-robin-window.jpg](backgrounds/8-robin-window.jpg) — American robin with black beetle on a sunlit windowsill rail beside a speckled houseplant | **Loop** ([8.0 s](backgrounds/loops/8-robin-window.mp4)) — Subtle head-cock, breathing & tail balance |
| 9 | [9-blue-velvet-drape.jpg](backgrounds/9-blue-velvet-drape.jpg) — Lush crushed midnight-blue velvet drapery with shimmering sapphire highlights | **Loop** ([8.0 s](backgrounds/loops/9-blue-velvet-drape.mp4)) — Slow hypnotic ripple across velvet folds |

Toggle intro playback anytime with `omarchy theme bg intro toggle`, cycle wallpapers with `omarchy theme bg next`, and check live loop status with `owe status`.

## Color Palette

![Omarchy Velvet Palette Card](palette-card.png)

| Role | Token | Hex | Contrast vs BG | Anchor |
| --- | --- | --- | --- | --- |
| Base | `background` | `#0d1629` | — | Midnight Velvet Sky |
| Deepest | `darker_background` | `#060b16` | — | Draped Velvet Shadow |
| Recessed | `dark_background` | `#09101f` | — | Shadowed Omarchyton Night |
| Elevated | `lighter_background` | `#162440` | — | Cobalt Dusk Surface |
| Selection | `selection` | `#22365c` | 9.3:1 (fg) | Royal Velvet Highlight |
| Muted | `muted` | `#546c91` | — | Police Shield Slate |
| Body Text | `foreground` | `#e8e2d5` | 14.0:1 | Picket-Fence Ivory |
| Bright Text | `bright_foreground` | `#f7f3ea` | 16.3:1 | Milk-Glass Globe White |
| Secondary | `dark_foreground` | `#8d9db8` | 6.6:1 | Dusk Cloud Slate |
| Accent / Red | `accent` / `red` | `#e64553` | 4.6:1 | Velvet Crimson Rose |
| Yellow | `yellow` | `#e6b84c` | 9.7:1 | Billboard Ochre |
| Orange | `orange` | `#dc7d4b` | 6.1:1 | Terracotta Station Brick |
| Green | `green` | `#6ba368` | 6.1:1 | Carolina Pine & Leaf |
| Cyan | `cyan` | `#63b2c4` | 7.5:1 | CRT Phosphor Glow |
| Blue | `blue` | `#5c95e6` | 5.9:1 | Twilight Cobalt Sky |
| Magenta | `magenta` | `#b878c9` | 5.6:1 | Dusk Blush Lavender |
| Brown | `brown` | `#9c6244` | 3.7:1 | Parlor Walnut Cabinet |

Active Hyprland and shell borders use a 45° **Velvet Rose → Cobalt Sky** gradient (`#e64553` → `#5c95e6`) declared directly in [colors.toml](colors.toml). See [DESIGN.md](DESIGN.md) for palette and typography notes.

## Recommended Fonts

Omarchy manages the desktop monospace font independently of the color theme. Pairings that fit the 1986 small-town Americana / neo-noir aesthetic:

- **`IBM Plex Mono`** *(top pick)* — Mid-century American civic and industrial character echoing vintage signage and CRT hardware:
  ```bash
  omarchy font set "IBM Plex Mono"
  ```
- **`BlexMono Nerd Font`** *(top pick with full shell & terminal glyphs)*:
  ```bash
  omarchy install font "BlexMono Nerd Font" ttf-ibmplex-mono-nerd "BlexMono Nerd Font"
  ```
- **`iA Writer Mono S`** — Softer literary monospace derived from IBM Plex for long editor and writing sessions:
  ```bash
  omarchy font set "iA Writer Mono S"
  ```
- **`Source Code Pro`** — Open, calm humanist proportions pairing cleanly with warm ivory foreground text.
- **`Iosevka Term Nerd Font`** (`ttf-iosevka-nerd`) — Tall, narrow proportions echoing the condensed *OMARCHYTON POLICE* shield lettering.
- **`VictorMono Nerd Font`** (`ttf-victor-mono-nerd`) — Clean monospace with cursive italics reminiscent of the hand-painted *Omarchyton* billboard script.

## License

[MIT](LICENSE)
