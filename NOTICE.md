# Third-party notices

Nexa Paper Studio is developed by Md. Rakib Hossain (Nexa Software Hub).

## MIT-licensed foundation

This software is built on an open-source PDF engine and desktop shell
released under the MIT License. The original copyright and permission
notice are reproduced in full in the `LICENSE` file and must be kept with
every copy.

## Fonts (SIL Open Font License 1.1)

Bundled in `crates/pdf-core/assets/fonts/`:

- Noto Sans, Noto Sans Bengali, Noto Sans Arabic, Noto Sans Devanagari
  (Google Noto project, SIL Open Font License 1.1)

## OCR (Apache License 2.0)

- Tesseract OCR engine and `tessdata_fast` language data
  (Apache License 2.0). Bengali (`ben`) and English (`eng`) language data
  ship with the app; other languages are downloaded on request.

## Bijoy conversion (MIT)

The Bijoy ANSI ↔ Unicode conversion rules in
`crates/pdf-core/src/bijoy.rs` follow the MIT-licensed bijoy-unicode /
bijoy2unicode projects; the notice is kept at the top of that file.

## Rust libraries

Principal dependencies and their licenses: Tauri (MIT/Apache-2.0),
Leptos (MIT), lopdf (MIT), hayro (MIT/Apache-2.0), rustybuzz and
ttf-parser (MIT/Apache-2.0), image (MIT/Apache-2.0), zip (MIT),
serde (MIT/Apache-2.0), ureq (MIT/Apache-2.0). Full license texts are
available from each project's repository.
