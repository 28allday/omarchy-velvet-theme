# Omarchy Velvet — Design Notes

## Cinematographic Direction

*Blue Velvet* (1986, cinematography by Frederick Elmes on 35mm Panavision anamorphic stock) balances two worlds inside the same frame: a hyper-real, sunlit 1950s small-town postcard and the velvety nocturnal mystery underneath.

For a daily-driver dark Omarchy desktop (`mode = "dark"`), the UI palette anchors itself in **deep blue hour and nocturnal velvet**, while the nine wallpapers span both the bright suburban daylight scenes and the shadowy interiors of Omarchyton:

- **Velvet Cobalt Base (`#0d1629`)**: Drawn from the crushed midnight velvet of `9-blue-velvet-drape.jpg`, the blue-hour siding of `2-omarchyton-dusk.jpg`, and the drapes of `3-parlor-glow.jpg`. Deep enough to feel plush and cinematic (relative luminance `0.0082`), without collapsing into flat pure black.
- **Picket-Fence Warm Ivory (`#e8e2d5`)**: Borrowed from shadowed white pickets, lace doilies, and milk-glass globe lamps. Warmer and gentler for extended reading than clinical blue-white, delivering `14.0:1` contrast against `#0d1629`.
- **Velvet Rose Accent (`#e64553`)**: The emotional counterweight to midnight blue — pulled from the crimson roses in `1-velvet-roses.jpg` and the fire engine in `6-fire-engine.jpg`. Calibrated to `4.6:1` against `#0d1629` so both red accent text on midnight velvet and midnight text on active bar pills remain crisp.
- **Billboard Ochre (`#e6b84c`) & Porch Tungsten (`#f5cf6e`)**: Taken from the yellow tulips, *OMARCHYTON* billboard lettering, and warm parlor window lights — used for warnings, warm highlights, and bright syntax accents.
- **CRT Phosphor (`#63b2c4`) & Carolina Pine (`#6ba368`)**: Cool tube-glow cyan from the darkened parlor television and shadowed botanical foliage for info, strings, and success states.
- **Active Border Gradient**: `hyprland_active_border = "rgba(e64553ff) rgba(5c95e6ff) 45deg"` pairs Velvet Rose and Cobalt Sky directly through `colors.toml`, requiring no custom `hyprland.lua` override and staying 100% compatible with `omarchy theme install`.

## Motion Principles (OWE)

Animations are intentionally restrained so the desktop stays calm during real work:

- **One-shot billboard intro (`intros/4-pine-billboard.mp4`)**: The three gooseneck lamps ignite sequentially with a subtle tungsten filament stutter on the center lamp, settling on the exact static 4K frame.
- **Seamless ambient loops (`loops/*.mp4`)**: Every 8-second loop opens pixel-identical to its corresponding 4K still JPEG (`frame 0 == still`) using periodic gust envelopes and smooth cross-period phases, eliminating loop seams and wallpaper-switch snaps.

## Typography Rationale

| Context | Choice | Why it fits |
| --- | --- | --- |
| Primary Mono | **IBM Plex Mono** | Authentic 1950s–80s American institutional character; crisp on 4K HiDPI |
| Primary Mono (Nerd Font) | **BlexMono Nerd Font** | Same IBM Plex Mono geometry plus full shell and terminal icon glyphs |
| Expressive Code / Comments | **VictorMono Nerd Font** | Cursive italics mirror the hand-painted *Omarchyton* billboard script |
| Condensed Signage Echo | **Iosevka Term Nerd Font** | Narrow architectural stance recalls the *OMARCHYTON POLICE* shield |
| Literary / Writing | **iA Writer Mono S** | Screenplay-notebook warmth for prose and long editor sessions |
