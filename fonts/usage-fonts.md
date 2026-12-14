# Pydantic Brand Palette & Visual Identity

Source: Brand Guidelines v1.0 (September 2025), and the colours live on pydantic.dev (December 2026).

If this file and the pydantic.dev CSS disagree, the CSS wins. Update this file to match.

---

## 1. Logo
[SVG](https://github.com/pydantic/brand/blob/main/pydantic-logo-square-1000px-transparent.svg) |
[PNG](https://github.com/pydantic/brand/blob/main/pydantic-logo-square-1000px-transparent.png)


### Logomark
A fusion of Penrose tiling shapes (darts and kites). Represents creativity, precision, and efficiency. Clean lines, harmonious angles.

### Logotype
Set in **IBM Plex Sans Medium**.

Always use the SVG files in this repo for the logo. Never type the name in a font to recreate it. Writing "Pydantic" in a sentence is fine. That's text, not the logo.

### Lockup
Logomark + logotype side by side. Preferred format for most uses.

### Clearance
Minimum clear space around the logo equals the width/height of the logomark on all sides.

### Colour variations
- **Full colour on light**: Lithium logomark + Paper 950 (`#191711`) logotype. These are the `*-light.svg` files.
- **Full colour on dark**: Lithium logomark + white (`#FFFFFF`) logotype. These are the `*-dark.svg` files.
- **Monochromatic light**: White logomark + white logotype on Lithium or dark backgrounds
- **Monochromatic dark**: Dark logomark + dark logotype on light backgrounds

---

## 2. Colour palette

Two families do most of the work:

- **Paper** (warm greys) for light sections, text and borders.
- **Iodine** (deep purples) for dark sections.

**Lithium** is the accent on both.

### Paper: light sections

| Name      | Hex       | Use                                  |
|-----------|-----------|--------------------------------------|
| Paper 50  | `#FDFCF6` | Cards and raised surfaces            |
| Paper 100 | `#F4F2E8` | **Default page background**          |
| Paper 200 | `#DFDAD1` | Hover fills, sunken surfaces         |
| Paper 300 | `#C6C0B6` | Borders, dividers                    |
| Paper 600 | `#716D64` | Sub headings, tags, muted text       |
| Paper 800 | `#403D36` | Body text                            |
| Paper 950 | `#191711` | Headings                             |

### Iodine: dark sections

| Name       | Hex       | Use                                  |
|------------|-----------|--------------------------------------|
| Iodine 800 | `#571940` | Borders and strokes on dark          |
| Iodine 900 | `#3E042B` | **Default dark section background**  |
| Iodine 950 | `#1D0214` | Darkest sections: hero, footer       |

### Text on dark

| Role        | Hex       |
|-------------|-----------|
| Headings    | `#FFFFFF` |
| Sub headings| `#E7D4DF` |
| Body text   | `#D5B7C5` |

### Lithium: accent

| Name        | Hex       | PMS   | Use                                             |
|-------------|-----------|-------|-------------------------------------------------|
| Lithium 600 | `#E520E9` | 246 C | The brand colour. Logomark, accents, text on dark |
| Lithium 700 | `#BC0FBC` |       | Buttons, links and small text on light          |
| Lithium 500 | `#F637FE` |       | Lighter tint, e.g. kite patterns                |

Use Lithium 700 for small text on light backgrounds. Lithium 600 is too light to read there.

### Secondary accents

| Name    | Hex       | PMS    |
|---------|-----------|--------|
| Calcium | `#FF6550` | 171 C  |
| Purple  | `#9B77FF` | 2087 C |
| Aqua    | `#77FFD8` | 2239 C |

Their role on the site is still to be decided. Use them for code syntax, not for surfaces or buttons.

### Retired

Don't use these in new work:

- **Sugar** `#FBFFEA`: use Paper 100 instead.
- **Element Green** `#C9CCBB` and **Text Green** `#97998C`: use Paper 300 and Paper 600.
- **Dark Purple** `#36182D`: use Iodine 900.
- **Petroleum** `#092224`: use Iodine 900. Some older pages still use it.

---

## 3. Typography

### Brand fonts (from brand guidelines)

| Font | Style | Use |
|------|-------|-----|
| **IBM Plex Sans** | Bold, Regular, Light | Primary sans-serif. Body text, UI, general communications |
| **IBM Plex Mono** | Bold, Regular, Light | Accent monospace. Titles, code snippets, technical content |

### Website fonts (pydantic.dev implementation)

| Font | CSS variable | Weights | Use |
|------|-------------|---------|-----|
| **ABCDiatype** | `--font-diatype` | 400 (Regular), 500 (Medium) | Body text |
| **Dwight** | `--font-dwight` | 500 (Medium) | Headings |
| **Roboto Mono** | `--font-mono` | 500 (Medium) | Monospace / code |

Older pages still use FT System Mono for code and ABC Favorit for some buttons. Don't use them in new work.

OpenType features enabled:
- Diatype: `"ss01" on, "ss12" on, "liga" off`
- Dwight: `"ss12" on, "ss10" on, "liga" off`

ABC Diatype is a commercial typeface licensed from ABC Dinamo. Its license does not allow the font files to be stored in public repositories, so they are not distributed from here; ask the design team for access to the licensed files.

---

## 4. Key visual principles

- **Lithium (`#E520E9`)** is the single most distinctive brand colour. It anchors the logomark and primary interactive elements.
- Light sections use **Paper 100** (`#F4F2E8`), a warm off-white. There is no pure white page background.
- Dark sections use **Iodine 900** (`#3E042B`), or **Iodine 950** (`#1D0214`) for the hero and footer.
- Pure white (`#FFFFFF`) is for headings and the logotype on dark. Avoid pure black (`#000000`).
- Monochromatic logo versions are preferred when the full-colour lockup would clash with background colours.
