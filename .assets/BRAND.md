# The estate: brand guide

This is the master guide for **the estate**, the visual theme across [vixygrey](https://github.com/vixygrey)'s GitHub. The profile is the front gate, and each repo is a room on the grounds with its own glyph and motif. Each repo's own `BRAND.md` covers that room; this file covers the estate as a whole.

## Identity

| | |
|---|---|
| **Name** | vixygrey |
| **Room** | *the estate* (the front gate) |
| **Glyph** | 🌸 (the profile's mark; repos use their own) |
| **Bio** | 🌸 Compliance-minded by day, unholy by night. Bites only bad architecture. |
| **Avatar** | A vixen sitting before a full moon |

**Masthead motif.** A gothic manor in silhouette under a full moon: a tall spired tower, a gabled roof with iron cresting, crimson lit windows, and thorny vines and ferns at its foot. A dark branch of cherry blossoms reaches in from the top-right corner across the moon, and a few loose petals drift toward the text.

**Avatar motif.** A vixen in silhouette, sitting in profile and looking up and to the left, framed by a full moon. A small crimson crescent-and-star sigil hovers above her brow, where a faint crimson glow marks her eye. Loose petals drift on either side of the moon.

**Why.** The masthead is the whole estate seen from the gate, and the blossom branch carries the 🌸 mark into the artwork. The avatar is the one who keeps it: the vixen of *vixygrey* and VixenTec.

## The rooms

| Glyph | Room | Repo | Motif |
|:-:|---|---|---|
| 🍄 | the manor | [Wychhollow](https://github.com/vixygrey/wychhollow) | Manor under a full moon |
| 🗝️ | the strongroom | [Briarcrypt](https://github.com/vixygrey/briarcrypt) | Briar-wrapped iron door with a glowing keyhole |
| 🔮 | the scrying room | [Hexward](https://github.com/vixygrey/hexward-mcp) | Unicursal hexagram sigil in a hexagon, crescent at its heart |
| ⚖️ | the inquest | [Malefica](https://github.com/vixygrey/malefica-mcp) | Scales weighing a petal against a gem |
| 🕯️ | the threshold | [Hallow](https://github.com/vixygrey/hallow) | Candles on a doorstep under a crescent moon |
| 🦊 | the parlour | [vixentec-site](https://github.com/vixygrey/vixentec-site) | Full moon behind a blossoming branch |
| 🌿 | the grounds | [Hedgewitch](https://github.com/vixygrey/hedgewitch) | Briar hedge under a crescent moon, shears resting on it, one pressed blossom |
| 🖼️ | the gallery | [Gildframe](https://github.com/vixygrey/gildframe) | Ornate empty portrait frame in Bone line-work, a petal caught on its lower edge |
| 📖 | the library | [Wyrdleaf](https://github.com/vixygrey/wyrdleaf) | Open book whose pages root into the ground, a Crimson thread linking two pages |
| 🌱 | the nursery | [Quickening](https://github.com/vixygrey/quickening) | Seedling in a clay pot on a nursery windowsill under a crescent moon, one petal on the sill |

Each room's guide lives in `.assets/BRAND.md`, except Hexward's and Malefica's, which live in `docs/assets/BRAND.md` because their decision records link there.
The parlour's glyph is 🦊, the fox, for the vixen in VixenTec's name; the sakura 🌸 stays VixenTec's mark in its artwork and favicon, and keeps marking the profile as a whole. The parlour is where the estate receives its guests and does its business, so its site keeps the theme to colour, type and art.
Hedgewitch, Gildframe and Wyrdleaf are seedlings: their rooms, glyphs and motifs are set, and their art is still to be painted.

A new repo joining the estate gets a room name, a glyph not used above, a motif of its own, and the same masthead and social preview layouts.

## Assets

All artwork lives in `.assets/`. The pieces are finished raster images with the text baked in; there are no editable sources in the repo, so changes mean replacing the image.

| File | Size | Use |
|---|---|---|
| `vixygrey-masthead.jpeg` | 3061×1312 (about 7:3) | Top of the profile README |
| `vixygrey-social-preview.png` | 1280×640 (2:1) | Settings → General → Social preview |
| `vixygrey-avatar-large-2.jpeg` | 2048×2048 (1:1) | Master copy of the avatar; use wherever a large square is needed |
| `vixygrey-avatar-small-2.png` | 500×500 (1:1) | GitHub profile picture and other small avatar slots |

The masthead and social preview share one composition: text block on the left, manor and moon on the right. The social preview is its own 2:1 render, not a crop of the masthead.

README embed:

```html
<p align="center">
  <img src="./.assets/vixygrey-masthead.jpeg" alt="vixygrey, the estate: a manor under a full moon, with crimson lit windows and a blossoming branch" width="100%">
</p>
```

Always give the masthead descriptive alt text, since the name and tagline only exist as pixels.

## Palette

| Role | Name | Hex |
|---|---|---|
| Sky, top | Nightshade | `#14060B` |
| Sky, bottom | Wine | `#3D0716` |
| Silhouettes and ground | Ink | `#0B0306` |
| Accent: lit windows, rules, sigils, glows | Crimson | `#C2185B` |
| Petals, blossoms and room titles | Blossom | `#F4B6C2` |
| Names, moon | Bone | `#F6ECE4` |
| Tagline text | Mist | `#D9C3C8` |

The estate's colours live in one file: [`palettes/estate.kdl`](https://github.com/vixygrey/gildframe/blob/main/palettes/estate.kdl) in [Gildframe](https://github.com/vixygrey/gildframe), the gallery. It is the single source of the estate's colours, holding these seven art colours and the interface colours (themes for terminals, editors, desktops and pages) alike, per [ADR-0002](https://github.com/vixygrey/gildframe/blob/main/docs/decisions/0002-one-estate-palette.md). Change a colour there first; the table above is for reading and matches `estate.kdl`.

The background is always a vertical gradient from Nightshade to Wine. Crimson is the only saturated color, so keep it to small accents: the manor's windows, the rule under the room title, the vixen's sigil and eye. The moon is Bone with a soft pale halo where it meets the sky. Blossom petals drift across every piece in small numbers: five or six, never a flurry.

## Typography

| Element | Style |
|---|---|
| Name (`vixygrey`) | Old-style serif, regular weight, lowercase, Bone, the largest thing in the text block |
| Room title (`the estate`) | Same serif in italic, lowercase, wide letter-spacing, Blossom |
| Tagline | Clean sans-serif, regular weight, sentence case, Mist |

A thin Crimson rule sits between the room title and the tagline, running the full width of the tagline. The avatar carries no text.

## Layout

**Masthead and social preview**

- Text block on the left, in the lower half; motif on the right, with the moon behind the manor's tallest spire.
- A flat Ink ground band runs along the bottom, and the manor stands on it.
- The blossom branch enters from the top-right edge; loose petals sit in the open sky between the text and the manor.
- Keep the name and motif clear of the outer 40 px. Social previews get cropped at the edges in some places.

**Avatar**

- Square, centred: the moon fills most of the frame and the vixen sits in front of it, her tail curling along the bottom of the moon.
- No ground band and no text, so it still reads at small sizes and inside GitHub's circular crop.

**All pieces**

- One motif per repo. Don't borrow another room's motif. The manor-and-blossom-branch scene belongs to the profile; Wychhollow's art uses the manor without the branch. The vixen belongs to the profile avatar only.

## Voice

- 🌸 marks the profile as a whole. Each repo has its own glyph, and its GitHub description always starts with it.
- Profile README sections use an emoji heading and are separated by horizontal rules.
- After the glyph comes the hook, a short gothic line, then a plain sentence saying what the repo actually is.
- Keep it dry and witty rather than edgy. The aim is "unholy by night," not horror.
- Never let the theme hide technical facts. The [Theme rules](#theme-rules) say what stays plain.

## Theme rules

The theme is a layer of names and decoration over plain, working software.
These rules hold in every room.

1. Anything a person or program must act on, copy, or parse stays plain: errors, approval prompts, safety notices, install and setup instructions, logs, alerts, and machine-readable output.
2. Model-facing text stays plain: tool names, descriptions, schemas, results, prompts, and hook messages.
3. Names may be themed: projects, components, files, modules, options, and labels. GitHub default labels keep their default names, and a command that other programs call has one stable name.
4. Every themed word has a plain meaning, shown near its first use on a page.
5. A themed word has one meaning across the estate, or appears in only one room.
6. The theme never makes light of real people who were persecuted, tortured, or executed.
7. A room may adopt stricter rules, and its own rules win inside it.

Hexward and Malefica adopt stricter rules, set in Hexward ADR-0031 and Malefica ADR-0005.

## Don't

- Add new colors, gradients or drop shadows.
- Put emoji inside artwork text. Draw a petal instead.
- Use real logos, characters or other people's artwork in estate pieces.
- Stretch or crop the masthead to fit a 2:1 slot. Use the social preview instead.
- Put text on the avatar, or let the sigil grow beyond a small accent.
