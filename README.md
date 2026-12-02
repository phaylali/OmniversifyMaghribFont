# Omniversify Maghrib

[![][Fontspector]](https://phaylali.github.io/OmniversifyMaghribFont/fontspector/fontspector-report.html)
[![][OpenType]](https://phaylali.github.io/OmniversifyMaghribFont/fontspector/fontspector-report.html)
[![][Universal]](https://phaylali.github.io/OmniversifyMaghribFont/fontspector/fontspector-report.html)
[![][Google Fonts]](https://phaylali.github.io/OmniversifyMaghribFont/fontspector/fontspector-report.html)
[![][Glyphset]](https://phaylali.github.io/OmniversifyMaghribFont/fontspector/fontspector-report.html)

[Fontspector]: https://img.shields.io/endpoint?url=https%3A%2F%2Fphaylali.github.io%2FOmniversifyMaghribFont%2Fbadges%2FFontspectorQA.json
[OpenType]: https://img.shields.io/endpoint?url=https%3A%2F%2Fphaylali.github.io%2FOmniversifyMaghribFont%2Fbadges%2FOpentypeSpecificationChecks.json
[Universal]: https://img.shields.io/endpoint?url=https%3A%2F%2Fphaylali.github.io%2FOmniversifyMaghribFont%2Fbadges%2FUniversalProfileChecks.json
[Google Fonts]: https://img.shields.io/endpoint?url=https%3A%2F%2Fphaylali.github.io%2FOmniversifyMaghribFont%2Fbadges%2FFontFileChecks.json
[Glyphset]: https://img.shields.io/endpoint?url=https%3A%2F%2Fphaylali.github.io%2FOmniversifyMaghribFont%2Fbadges%2FGlyphsetChecks.json

**Omniversify Maghrib** is a modern multilingual typeface that bridges cultures
and scripts: it combines Latin, Arabic (Maghrebi) and Tamazight (Tifinagh) in a
single, cohesive family. Inspired by the architectural and calligraphic heritage
of Morocco, it aims for a "Moroccan Luxury" aesthetic — legible and elegant
across diverse linguistic landscapes.

![Omniversify Maghrib specimen](documentation/showcase.png)

## Supported scripts

- **Latin** — modern, clean and highly legible, designed to complement the
  organic flow of Arabic and the geometric precision of Tifinagh.
- **Arabic (Maghrebi)** — dedicated to the traditional Moroccan Maghrebi
  script, with its distinctive roundness and diacritic placement, optimised for
  modern digital displays without losing its calligraphic soul.
- **Tifinagh** — honouring the ancestral script of North Africa, with a balance
  of geometric tradition and modern clarity.

## Key features

- Harmonious multi-script design: consistent weight and optical balance across
  all three scripts.
- OpenType mark positioning (`mark`, `mkmk`) for Arabic diacritics and Latin
  combining accents, plus kerning for all three scripts.
- Moroccan aesthetic: subtle nods to Moroccan artistry and geometry.

### Character sets

| Latin | Arabic | Tifinagh |
| --- | --- | --- |
| ![Latin](documentation/ascii_charset.png) | ![Arabic](documentation/arabic_charset.png) | ![Tifinagh](documentation/tifinagh_charset.png) |

## About

Omniversify is an open-source project by [Omniversify](https://omniversify.com),
made by Moroccans, for the Omniverse. The project has been created and is
maintained with the assistance of AI tools, which is hereby disclosed as
required by the Google Fonts submission requirements.

## Building

Fonts are built automatically by GitHub Actions — take a look in the "Actions"
tab for the latest build.

If you want to build fonts manually on your own computer:

- `make build` will produce font files in the `fonts/` directory.
- `make test` will run [Fontspector](https://fonttools.github.io/fontspector/)'s
  quality assurance tests.
- `make proof` will generate HTML proof files.

The proof files and QA tests are also available automatically via GitHub Actions
— look at `https://phaylali.github.io/OmniversifyMaghribFont`.

## Repository layout

```text
OmniversifyMaghribFont/
├── sources/                 # Font source (UFO) and build configuration
│   ├── OmniversifyMaghrib-Regular.ufo
│   └── config.yaml
├── documentation/           # Article, specimens and character-set images
├── scripts/                 # Repository helper scripts
├── .github/workflows/       # CI: build, QA proofs, GitHub Pages
├── AUTHORS.txt              # Copyright authors
├── CONTRIBUTORS.txt         # Contributors who are not copyright authors
└── OFL.txt                  # SIL Open Font License 1.1
```

This repository structure follows the
[Google Fonts preferred upstream repository structure](https://googlefonts.github.io/gf-guide/upstream.html),
based on the [Google Fonts Project Template](https://github.com/googlefonts/googlefonts-project-template).

## Changelog

When you update your font (new version or new release), please report all
notable changes here, with a date.
[Font Versioning](https://github.com/googlefonts/gf-docs/tree/main/Spec#font-versioning)
is based on semver.

**2 December 2026. Version 2.000**

- Repository restructured for Google Fonts submission (project template
  layout, buildable UFO source, CI).
- Family renamed to **Omniversify Maghrib** for clear menu naming.
- Arabic positional shaping completed: presentation-form glyphs for
  Heh Goal (U+FBA6–FBA9), Farsi Yeh (U+FBFC–FBFF), Alef Maksura
  (U+FBE8/FBE9) and Yeh Barree (U+06D2, U+FBAE/FBAF) with matching
  mark anchors and GDEF classes.
- Quality assurance runs clean in Fontbakery and Fontspector, with the
  single known exception of the Google Fonts Latin glyph-coverage gap
  (tracked as future design work).

## License

This Font Software is licensed under the SIL Open Font License, Version 1.1.
This license is in this repo OFL.txt and is also available with a FAQ at:
https://openfontlicense.org

## Credits

Special thanks to **IRCAM** (Institut Royal de la Culture Amazighe) for their
pioneering work standardising and digitising the Tifinagh script, to the
open-source fonts that served as technical references (Noto Sans Arabic,
Noto Sans Tifinagh, Cairo, Roboto, Tajawal), to **Achamel Soft** (Maghribi
Assile), **Bouazzi**, **Samir Khouaja** and **The ArabSwells** community for
Maghribi references, and to [fontamin](https://github.com/fontamin/AutoMark)
for the AutoMark script used to generate Arabic mark-positioning lookups.

Portions of the Arabic presentation forms (Heh Goal and Yeh Barree) are
derived from **Noto Naskh Arabic**, Copyright The Noto Project Authors
(https://github.com/notofonts/arabic), licensed under the SIL Open Font
License, Version 1.1.
