# Noir Deco

A dark Art Deco theme for [Omarchy](https://omarchy.org): antique gold on
near-black, the mood of a 1920s film-noir night — stepped towers, sunbursts,
candlelit ballrooms and wet streets. Quiet, warm and graphic, with a single
gold accent instead of the usual bright rainbow.

![Theme preview](docs/preview.png)

## Install

```bash
omarchy theme install https://github.com/tesseraMonger/omarchy-noir-deco-theme.git
```

The repository name is chosen so Omarchy registers the theme as `noir-deco`.
Then pick it with `omarchy theme set "Noir Deco"` or from the theme switcher.

## Palette

| Role | Color | Contrast on background |
|---|---|---|
| `background` | `#0B0A09` | — |
| `foreground` | `#E4DAC8` | 14.3:1 |
| `accent` | `#C6A15B` | 8.2:1 |
| `selection` | `#2A251F` | — |
| `muted` | `#1C1916` | — |

The remaining keys in `colors.toml` are derived shades: warm stone greys for
secondary text, and desaturated jewel tones (oxblood, brass, sage, teal, slate)
so that ANSI output stays in the same film-noir family. All semantic colors keep
at least 3.3:1 against the background.

## Wallpapers

Three wallpapers ship with the theme; the first one is the default.

| # | File | Scene |
|---:|---|---|
| 1 | `1-deco-noir-emerald.jpg` | A woman in a gold gown before a glowing teal jellyfish tank, symmetric Deco salon |
| 2 | `2-deco-noir-smoke.jpg` | A couple dancing in a ruined gilded ballroom: candlelight against moonlight |
| 3 | `3-deco-noir-car.jpg` | A vintage car cutting through night fog under gold headlights |

Each image is at least 1920×1080 and contains no embedded text or watermarks.
The wallpapers were curated from publicly available Art Deco artwork and
generative stills; if you are the author of an image and would like it credited
or removed, please open an issue.

## Screenshots

| | |
|---|---|
| ![Desktop](docs/preview.png) | ![UI](docs/ui.jpg) |

`docs/ui.jpg` shows the app menu, audio, network and power panels, and a
terminal printing the palette.

## Checks

```bash
omarchy agent look theme ~/.config/omarchy/themes/noir-deco
# backgrounds: 3 (1-deco-noir-emerald.jpg, 2-deco-noir-smoke.jpg, 3-deco-noir-car.jpg)
# problems: none
```
