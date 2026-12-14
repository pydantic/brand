# Pydantic typography

## Brand fonts (from brand guidelines)

| Font | Style | Use |
|------|-------|-----|
| **IBM Plex Sans** | Bold, Regular, Light | Primary sans-serif. Body text, UI, general communications |
| **IBM Plex Mono** | Bold, Regular, Light | Accent monospace. Titles, code snippets, technical content |

## Website fonts (pydantic.dev implementation)

| Font | CSS variable | Weights | Use |
|------|-------------|---------|-----|
| **ABCDiatype** | `--font-diatype` | 400 (Regular), 500 (Medium) | Body text |
| **Dwight** | `--font-dwight` | 500 (Medium) | Headings |
| **Roboto Mono** | `--font-mono` | 500 (Medium) | Monospace / code |

Older pages still use FT System Mono for code. Don't use it in new work. ABC Favorit is no longer used. Buttons use ABC Diatype.

OpenType features enabled:
- Diatype: `"ss01" on, "ss12" on, "liga" off`
- Dwight: `"ss12" on, "ss10" on, "liga" off`

ABC Diatype is a commercial typeface licensed from ABC Dinamo. Its license does not allow the font files to be stored in public repositories, so they are not distributed from here; ask the design team for access to the licensed files.

For logos and colours, see the [README](../README.md).
