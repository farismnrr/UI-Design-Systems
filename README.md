# UI Design Systems

A curated collection of practical UI design system references extracted from real-world products—pairing structured `DESIGN.md` specifications and `tokens.css` variables with desktop and mobile reference screenshots for design study and frontend development.

---

## Included Design Systems

| System | Spec | Tokens | Viewports | Visual Highlights |
|---|---|---|---|---|
| **Linear** | [`linear-ui-reference/DESIGN.md`](./linear-ui-reference/DESIGN.md) | [`linear-ui-reference/tokens.css`](./linear-ui-reference/tokens.css) | Desktop (`1440×900`) & Mobile (`390×844`) | Dark-native, luminance ladder, hairline borders, Inter Variable |

---

## Directory Structure

Each design system reference follows a consistent layout:

```text
<product>-ui-reference/
├── DESIGN.md              # Architecture, typography, spacing, components & mobile specs
├── tokens.css             # CSS custom properties, responsive breakpoints & mobile tokens
└── screenshots/
    ├── *.png              # Desktop (1440×900) full-page & above-the-fold captures
    └── mobile/*.png       # Mobile (390×844) responsive captures
```

---

## Usage

1. **CSS Tokens:** Import the target `tokens.css` into your stylesheet or copy the `:root` variables into your project.
2. **Design & AI Workflows:** Point your design doc or coding assistant to `<product>-ui-reference/DESIGN.md` alongside `tokens.css` to stay consistent with the visual system's surfaces, typography scale, and responsive breakpoints.

---

## License, Attribution & Legal Disclaimer

- **Repository License:** Original documentation (`DESIGN.md`) and extracted CSS token sheets (`tokens.css`) in this repository are licensed under the [MIT License](./LICENSE).
- **Third-Party Assets Excluded:** All brand names, trademarks, logos, website screenshots (`screenshots/`), and referenced proprietary typefaces belong exclusively to their respective owners and are **not** covered by the MIT License.
- **Non-Affiliation:** This is an independent educational/reference collection and is **not** affiliated with, endorsed by, or sponsored by any featured company.
- **Takedown / Removal:** Rights holders may open an issue in this repository for immediate removal of any screenshots or reference materials.
