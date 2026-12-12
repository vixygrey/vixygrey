# The estate: brand guide

This is the master guide for **the estate**, the visual theme across [vixygrey](https://github.com/vixygrey)'s GitHub. The profile is the front gate, and each repo is a room on the grounds with its own glyph and motif. Each repo's own `BRAND.md` covers that room; this file covers the estate as a whole.

## Identity

| | |
|---|---|
| **Name** | vixygrey |
| **Room** | *the estate* (the front gate) |
| **Glyph** | 🌸 (the profile's mark; repos use their own) |
| **Bio** | 🌸 Compliance-minded by day, unholy by night. Bites only bad architecture. |

**Motif.** A gabled manor with two spired towers under a full moon, crimson lit windows, and a bare branch with blossoms reaching in from the top-right corner.

**Why.** The whole estate seen from the gate. The blossom branch carries the 🌸 mark into the artwork.

## The grounds

| Glyph | Room | Repo | Motif |
|:-:|---|---|---|
| 🍄 | the manor | [Wychhollow](https://github.com/vixygrey/wychhollow) | Manor under a full moon |
| 🗝️ | the crypt | [Briarcrypt](https://github.com/vixygrey/briarcrypt) | Briar-wrapped crypt with a glowing keyhole |
| 🥀 | the wards | [Hexward](https://github.com/vixygrey/hexward-mcp) | Unicursal hexagram sigil in a hexagon, crescent at its heart |
| ⚖️ | the tribunal | [Malefica](https://github.com/vixygrey/malefica-mcp) | Scales weighing a petal against a gem |
| 🕯️ | consecrated ground | [Hallow](https://github.com/vixygrey/hallow) | Candles on an altar under a crescent moon |
| 🌸 | the study | [vixentec-site](https://github.com/vixygrey/vixentec-site) | Full moon behind a blossoming branch |

Each room's guide lives in `.assets/BRAND.md`, except Hexward's and Malefica's, which live in `docs/assets/BRAND.md` because their decision records link there.
VixenTec shares 🌸 with the profile, because the sakura is the VixenTec mark; it is the study, where the estate does its business, so its site keeps the theme to colour, type and art.

A new repo joining the estate gets a room name, a glyph not used above, a motif of its own, and the same masthead and social preview layouts.

## Assets

All artwork lives in `.assets/`.

| File | Size | Use |
|---|---|---|
| `vixygrey-masthead.png` | 2400×600 (4:1, 2× density) | Top of the profile README |
| `vixygrey-social-preview.png` | 1280×640 (2:1) | Settings → General → Social preview |
| `vixygrey-masthead.svg`, `vixygrey-social-preview.svg` | Sources | Editable artwork |

Render the sources with `rsvg-convert -w 2400 -h 600 .assets/vixygrey-masthead.svg -o .assets/vixygrey-masthead.png` and `rsvg-convert -w 1280 -h 640 .assets/vixygrey-social-preview.svg -o .assets/vixygrey-social-preview.png`, with Liberation Serif installed.

README embed:

```html
<p align="center">
  <img src="./.assets/vixygrey-masthead.png" alt="vixygrey — the estate" width="100%">
</p>
```

Use the PNGs, not SVGs, in READMEs. SVG text depends on the viewer's installed fonts, so it won't look the same everywhere.

## Palette

| Role | Name | Hex |
|---|---|---|
| Sky, top | Nightshade | `#14060B` |
| Sky, bottom | Wine | `#3D0716` |
| Silhouettes and ground | Ink | `#0B0306` |
| Accent: lit windows, rules, glows | Crimson | `#C2185B` |
| Petals and subtitles | Blossom | `#F4B6C2` |
| Titles, moon, candles | Bone | `#F6ECE4` |
| Body and tagline text | Mist | `#D9C3C8` |

The background is always a vertical gradient from Nightshade to Wine. Crimson is the only saturated color, so keep it to small accents. Blossom petals drift across every piece in small numbers: five or six, never a flurry.

## Typography

| Element | Typeface | Style |
|---|---|---|
| Repo name | Liberation Serif (fallback: Georgia, serif) | Regular, slight letter-spacing, Bone |
| Room title | Liberation Serif | Italic, wide letter-spacing, Blossom, lowercase |
| Tagline | Liberation Sans (fallback: sans-serif) | Regular, Mist |

A thin Crimson rule separates the room title from the tagline.

## Layout

- Text block on the left, motif on the right, ground band along the bottom in Ink.
- Keep the name and motif clear of the outer 40 px. Social previews get cropped at the edges in some places.
- One motif per repo. Don't borrow another room's motif. The manor-and-blossom-branch scene belongs to the profile; Wychhollow's art uses the manor without the branch.

## Voice

- 🌸 marks the profile as a whole. Each repo has its own glyph, and its GitHub description always starts with it.
- Profile README sections use an emoji heading and are separated by horizontal rules.
- After the glyph comes the hook, a short gothic line, then a plain sentence saying what the repo actually is.
- Keep it dry and witty rather than edgy. The aim is "unholy by night," not horror.
- Never let the theme hide technical facts. Commands, APIs and docs stay plain.

## Don't

- Add new colors, gradients or drop shadows.
- Use emoji inside SVG text (it can render as an empty box on GitHub). Draw a petal instead.
- Use real logos, characters or other people's artwork in estate pieces.
- Stretch the masthead to fit a 2:1 slot. Use the social preview instead.
