# NeuroMap OSS

A small, dependency-free, open-source neurology education prototype for learning lesion localization and vascular territories. Intended for medical learners, not patient care.

## Run
Open `index.html` in any modern browser. No account, installation, external API, or patient data required. To host, enable GitHub Pages from the repository root.

## Features
- Interactive schematic of ACA, MCA and PCA territories
- Six original synthetic clinical vignettes with feedback and scoring
- Mobile-friendly interface and keyboard-operable controls

## Verify
Run `node --test tests/cases.test.js` with Node.js 18 or newer.

## Contributing
Submit an issue or pull request with an original teaching case, a correction, accessibility improvement or a referenced anatomical explanation. Do not include real patient information. Clinical review is welcome.

## Status and limitations
Initial prototype; no external clinical validation or adoption claimed. The schematic is simplified and is not anatomically precise. Cases are fictional; localization is not a definitive diagnosis. Not for clinical decisions. No external tracking.

## References for further reading
- Bradley and Daroff's Neurology in Clinical Practice, cerebrovascular disease and neurological localization chapters.
- Blumenfeld, Neuroanatomy through Clinical Cases.

MIT license.
