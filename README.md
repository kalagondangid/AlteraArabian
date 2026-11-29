# AlteraArabian Regular

A clean Arabic typeface released under the **MIT License**.

AlteraArabian Regular is a single-weight Arabic font with full OpenType shaping support
for Arabic script — contextual forms, ligatures, and stylistic sets included.
The font metadata has been rebuilt from scratch so that no legacy or proprietary
licensing artifacts remain: everything in this repository is MIT.

---

## Quick facts

| Property | Value |
|---|---|
| Family | AlteraArabian |
| Style | Regular |
| PostScript name | `AlteraArabian-Regular` |
| Version | 1.000 |
| Designer | KalagondangID |
| License | MIT (see [LICENSE](LICENSE)) |
| Embedding permission | Installable (fsType 0 — no restrictions) |
| File | `AlteraArabian-Regular.ttf` |
| Format | TrueType (TTF), 2048 units/em |
| Glyphs | 813 |
| Codepoints | 392 |

## Coverage

- **Arabic** — 252 codepoints (U+0600–U+06FF, U+0750–U+077F, presentation forms)
- **Arabic-Indic digits** — U+0660–U+0669
- **Extended Arabic** — U+08A0–U+08FF subset
- **Basic Latin punctuation** — space, comma, colon, semicolon, question mark, exclamation

### OpenType features

`calt` `ccmp` `fina` `init` `medi` `rlig` `liga` `ss01` `ss02` `ss03` `ss04` `ss05` `ss10` `ss12`

These provide correct Arabic positional shaping (initial / medial / final / isolated),
required ligatures, and alternative stylistic forms.

## Installation

**macOS**
```bash
cp AlteraArabian-Regular.ttf ~/Library/Fonts/
```

**Linux (user-local)**
```bash
mkdir -p ~/.local/share/fonts
cp AlteraArabian-Regular.ttf ~/.local/share/fonts/
fc-cache -fv
```

**Windows**
Right-click the `.ttf` file → *Install* (or *Install for all users*).

## Usage

```css
@font-face {
  font-family: "AlteraArabian";
  src: url("AlteraArabian-Regular.ttf") format("truetype");
  font-weight: 400;
  font-style: normal;
}

.arabic {
  font-family: "AlteraArabian", serif;
  direction: rtl;
}
```

## License

This Font Software is licensed under the **MIT License**.

Copyright (c) 2026 KalagondangID

Permission is hereby granted, free of charge, to any person obtaining a copy of this
software and associated documentation files (the "Software"), to deal in the Software
without restriction, including without limitation the rights to use, copy, modify,
merge, publish, distribute, sublicense, and/or sell copies of the Software, and to
permit persons to whom the Software is furnished to do so, subject to the following
conditions:

The above copyright notice and this permission notice shall be included in all copies
or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED,
INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A
PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT
HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF
CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE
OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

See [LICENSE](LICENSE) for the full text.

## Credits

- **Designer / Maintainer:** KalagondangID
- **Metadata sanitized & rebuilt:** fontTools

---

*AlteraArabian is a trademark of KalagondangID.*
