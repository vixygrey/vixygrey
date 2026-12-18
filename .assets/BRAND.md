# The front gate: brand guide

This guide covers the profile, the front gate of **the estate**, the visual theme across [vixygrey](https://github.com/vixygrey)'s GitHub.
The estate's master guide, with the rooms, palette, typography, layouts, voice, and theme rules every room shares, lives in [Muniment](https://github.com/vixygrey/muniment/blob/main/.assets/BRAND.md), the muniment room.
Follow it for everything this file doesn't cover.

## Identity

| | |
| --- | --- |
| **Name** | vixygrey |
| **Room** | _the estate_ (the front gate) |
| **Glyph** | 🌸 (the profile's mark; repos use their own) |
| **Bio** | 🌸 Compliance-minded by day, unholy by night. Bites only bad architecture. |
| **Avatar** | A vixen sitting before a full moon |

**Masthead motif.** A gothic manor in silhouette under a full moon: a tall spired tower, a gabled roof with iron cresting, crimson lit windows, and thorny vines and ferns at its foot. A dark branch of cherry blossoms reaches in from the top-right corner across the moon, and a few loose petals drift toward the text.

**Avatar motif.** A vixen in silhouette, sitting in profile and looking up and to the left, framed by a full moon. A small crimson crescent-and-star sigil hovers above her brow, where a faint crimson glow marks her eye. Loose petals drift on either side of the moon.

**Why.** The masthead is the whole estate seen from the gate, and the blossom branch carries the 🌸 mark into the artwork. The avatar is the one who keeps it: the vixen of _vixygrey_ and VixenTec.

## Assets

All artwork lives in `.assets/`. The pieces are finished raster images with the text baked in; there are no editable sources in the repo, so changes mean replacing the image.

| File | Size | Use |
| --- | --- | --- |
| `vixygrey-masthead.jpeg` | 3061×1312 (about 7:3) | Top of the profile README |
| `vixygrey-social-preview.png` | 1280×640 (2:1) | Settings → General → Social preview |
| `vixygrey-avatar-large-2.jpeg` | 2048×2048 (1:1) | Master copy of the avatar; use wherever a large square is needed |
| `vixygrey-avatar-small-2.png` | 500×500 (1:1) | GitHub profile picture and other small avatar slots |

The masthead and social preview share one composition: text block on the left, manor and moon on the right.

README embed:

```html
<p align="center">
  <img src="./.assets/vixygrey-masthead.jpeg" alt="vixygrey, the estate: a manor under a full moon, with crimson lit windows and a blossoming branch" width="100%">
</p>
```

## Layout

### Masthead and social preview

- The moon sits behind the manor's tallest spire, and the manor stands on the Ink ground band.
- The blossom branch enters from the top-right edge; loose petals sit in the open sky between the text and the manor.

### Avatar

- Square, centred: the moon fills most of the frame and the vixen sits in front of it, her tail curling along the bottom of the moon.
- No ground band and no text, so it still reads at small sizes and inside GitHub's circular crop.
- The avatar carries no text, and the sigil stays a small accent.

## Voice

- Profile README sections use an emoji heading and are separated by horizontal rules.

## Theme rules

The theme rules moved to the [Theme rules](https://github.com/vixygrey/muniment/blob/main/.assets/BRAND.md#theme-rules) in the estate's master guide, in Muniment.
