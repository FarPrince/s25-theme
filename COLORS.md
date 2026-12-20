# Colours

Theme: **Fog Horizon II**, a black-and-white palette for One UI on the Galaxy S25+, set in Theme Park.

## Palette

| Role | Hex | Used for |
|---|---|---|
| Background | `#000000` | Window and app background |
| Surface | `#121212` | Quick panel, volume panel, keyboard base |
| Surface raised | `#1F1F1F` | Tiles, keys, bubbles, off toggles, slider tracks |
| Accent (main colour) | `#E8E8E8` | On toggles, buttons, sliders, keyboard function keys |
| Highlight | `#A3A3A3` | Media progress, expanded volume sliders, optional second icon accent |
| On accent | `#0A0A0A` | Text and icons on accent fills |
| Text | `#F2F2F2` | Primary text |
| Text secondary | `#8C8C8C` | Subtitles, hints |
| Icon glyph | `#E5E7E4` | All PNGs in `icons/` (transparent background) |

## Theme Park settings

### Theme

| Setting | Value |
|---|---|
| App background | `#000000` |
| Main / accent colour | `#E8E8E8` |
| Text | `#F2F2F2` |
| Secondary text | `#8C8C8C` |
| Keyboard background | `#121212` |
| Keyboard keys | `#1F1F1F` |
| Keyboard key text | `#F2F2F2` |
| Keyboard function keys | `#E8E8E8` |
| Home screen labels / status bar | Light (the grain wallpaper is dark) |

### Quick panel

| Setting | Value |
|---|---|
| Background | `#121212` |
| Opacity | 88%, background blur on |
| Buttons, off | `#1F1F1F` |
| Buttons, on | `#E8E8E8` |
| Icon on active button | `#0A0A0A` |
| Icon on inactive button | `#F2F2F2` |
| Text (clock, date, labels) | `#F2F2F2` |
| Secondary text | `#8C8C8C` |
| Brightness slider fill | `#E8E8E8` |
| Slider track | `#1F1F1F` |
| Media player progress | `#A3A3A3` |

### Icons

| Setting | Value |
|---|---|
| Shape | Squircle, about 30% corner radius |
| Icon background | `#1F1F1F` |
| Glyph colour | `#E8E8E8` (custom PNGs here use `#E5E7E4`) |
| Apply to third-party apps | On |
| Size / labels | Default size, labels on |
| Second accent (optional) | `#A3A3A3` for Music, Maps, Browser, set by hand |

### Volume panel

| Setting | Value |
|---|---|
| Style | Slim vertical bar, rounded ends |
| Panel background | `#121212` |
| Opacity | 90% |
| Level bar | `#E8E8E8` |
| Track (unfilled) | `#1F1F1F` |
| Icons | `#F2F2F2` |
| Expanded panel sliders | `#A3A3A3` |

### Lock screen

| Setting | Value |
|---|---|
| Clock style | Stacked, thin weight |
| Clock colour | `#F2F2F2` on the grain wallpaper (`#1A1C1A` was for the pale Fog photos) |
| Notifications | Icons only, or cards at ~70% transparency |

## Wallpapers

| File | Screen | Processing |
|---|---|---|
| `wallpapers/grain-lock-1440x3120.jpg` | Lock | Warm amber-to-plum grain gradient, converted from the 1440×3120 PNG |
| `wallpapers/grain-home-1440x3120.jpg` | Home | Monochrome grain gradient, converted from the 1440×3120 PNG, no blur needed |

## Icon notes

- Every icon is 512×512 with a transparent background, glyph in `#E5E7E4`.
- Glyphs are sized to match One UI's native themed icons: the farthest pixel sits about 215 px from the centre. YouTube is the exception, set 375 px wide to match the native one.
- `rar.png` is the exception to the colour rule: it is shaded greys (`#787878` to `#FFFFFF`), not a single-colour glyph.
