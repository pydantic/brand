# Pydantic logos & brand guidelines

## The AI engineering stack

### Pydantic is all you need

- **Pydantic AI** - Agent framework for building production-grade AI applications
- **Pydantic Logfire** - Observability and evals platform for the entire AI engineering stack
- **Pydantic Validation** - Data validation using Python type hints


## Assets

Root folder contains Pydantic brand assets. Product-specific assets are organized in subdirectories:
- `pydantic-ai/` - Pydantic AI logos
- `logfire/` - Pydantic Logfire logos
- `pydantic-validation/` - Pydantic Validation logos
- `icons/` - Product iconography
- `favicon_package/` - Favicon files for web integration

## Using the logos

Always use the SVG files in this repo. Never type the name in a font to recreate the logo. Writing "Pydantic" in a sentence is fine. That's text, not the logo.

The logomark is a fusion of Penrose tiling shapes (darts and kites). The logotype is set in IBM Plex Sans Medium.

| File | Use on |
|------|--------|
| `*-light.svg` | Light backgrounds. Lithium mark + Paper 950 (`#191711`) logotype |
| `*-dark.svg` | Dark backgrounds. Lithium mark + white (`#FFFFFF`) logotype |
| `pydantic-name-white.svg` | Lithium or busy backgrounds, where the full colour logo would clash. Pydantic only for now |

**Clear space:** leave space equal to the logomark's width on every side.

## Colours

| Name | Hex | Use |
|------|-----|-----|
| Lithium | `#E520E9` | The brand colour. Logomark and accents. PMS 246 C |
| Lithium 700 | `#BC0FBC` | Buttons, links and small text on light |
| Paper 100 | `#F4F2E8` | Light backgrounds |
| Paper 950 | `#191711` | Text on light |
| Iodine 900 | `#3E042B` | Dark backgrounds |
| Iodine 950 | `#1D0214` | Darkest backgrounds |
| White | `#FFFFFF` | Text and logotype on dark |

**Retired:** Sugar (`#FBFFEA`), Dark Purple (`#36182D`), Petroleum (`#092224`) and Black Bean (`#061314`). Don't use them in new work.

Fonts are in [`fonts/usage-fonts.md`](fonts/usage-fonts.md).

## Favicon

### Minimal favicon code

```html
<link rel="apple-touch-icon" sizes="180x180" href="/apple-touch-icon.png">
<link rel="icon" type="image/png" sizes="32x32" href="/favicon-32x32.png">
<link rel="icon" type="image/png" sizes="16x16" href="/favicon-16x16.png">
<link rel="manifest" href="/site.webmanifest">
```

### Full favicon code

```html
<link rel="apple-touch-icon" sizes="180x180" href="/apple-touch-icon.png">
<link rel="icon" type="image/png" sizes="32x32" href="/favicon-32x32.png">
<link rel="icon" type="image/png" sizes="16x16" href="/favicon-16x16.png">
<link rel="manifest" href="/site.webmanifest">
<meta name="theme-color" content="#ffffff">
```
