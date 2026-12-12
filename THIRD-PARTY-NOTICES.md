# Third-Party Open-Source Notices — Lexicontexta Studio

Copyright © 2026 Language-Games (언어-유희). All rights reserved.

Lexicontexta Studio incorporates the following third-party open-source software components. Each component remains subject to its respective license terms.

---

## 1. JavaScript / TypeScript Runtime Dependencies

| Package | Version | License | Upstream |
| :--- | :--- | :--- | :--- |
| `@lexicontexta/format-filters` | 0.1.0 | Apache-2.0 | Language-Games / Lexicontexta |
| `exceljs` | 4.4.0 | MIT | https://github.com/exceljs/exceljs |
| `fast-xml-parser` | 5.10.1 | MIT | https://github.com/NaturalIntelligence/fast-xml-parser |
| `i18next` | 26.3.6 | MIT | https://github.com/i18next/i18next |
| `i18next-browser-languagedetector` | 8.2.1 | MIT | https://github.com/i18next/i18next-browser-languageDetector |
| `idb-keyval` | 6.3.0 | Apache-2.0 | https://github.com/jakearchibald/idb-keyval |
| `isomorphic-git` | 1.41.9 | MIT | https://github.com/isomorphic-git/isomorphic-git |
| `jszip` | 3.10.1 | MIT (dual-licensed MIT OR GPL-3.0-or-later; used under MIT) | https://github.com/Stuk/jszip |
| `lucide-react` | 0.546.0 | ISC | https://github.com/lucide-icons/lucide |
| `papaparse` | 5.6.0 | MIT | https://github.com/mholt/PapaParse |
| `react` | 19.2.8 | MIT | https://github.com/facebook/react |
| `react-dom` | 19.2.8 | MIT | https://github.com/facebook/react |
| `react-i18next` | 17.0.11 | MIT | https://github.com/i18next/react-i18next |
| `react-window` | 1.8.11 | MIT | https://github.com/bvaughn/react-window |
| `xlsx` (SheetJS Community Edition) | 0.18.5 | Apache-2.0 | https://sheetjs.com / https://git.sheetjs.com/sheetjs/sheetjs |
| `yaml` (via `@lexicontexta/format-filters`) | 2.8.1 | ISC | https://github.com/eemeli/yaml |

---

## 2. Rust / Tauri Desktop Runtime Dependencies

| Crate | Version | License | Upstream |
| :--- | :--- | :--- | :--- |
| `tauri` | 2.x | Apache-2.0 OR MIT | https://github.com/tauri-apps/tauri |
| `serde` | 1.x | MIT OR Apache-2.0 | https://github.com/serde-rs/serde |
| `serde_json` | 1.x | MIT OR Apache-2.0 | https://github.com/serde-rs/json |
| `rfd` | 0.15.x | MIT | https://github.com/PolyMeilex/rfd |
| `open` | 5.x | MIT | https://github.com/Byron/open-rs |
| `reqwest` | 0.12.x | MIT OR Apache-2.0 | https://github.com/seanmonstar/reqwest |
| `base64` | 0.22.x | MIT OR Apache-2.0 | https://github.com/marshallpierce/rust-base64 |
| `sha2` | 0.10.x | MIT OR Apache-2.0 | https://github.com/RustCrypto/hashes |
| `spellbook` | 0.4.x | **MPL-2.0** | https://github.com/bltavares/spellbook |

### MPL-2.0 Notice (`spellbook`)
`spellbook` is licensed under the Mozilla Public License, v. 2.0 (https://mozilla.org/MPL/2.0/). Lexicontexta Studio uses `spellbook` unmodified as a Cargo crate dependency. The corresponding source code for `spellbook` is publicly available at https://github.com/bltavares/spellbook and https://crates.io/crates/spellbook.

### Apache-2.0 Notice (`xlsx`, `idb-keyval`, `@lexicontexta/format-filters`, `tauri`, etc.)
Licensed under the Apache License, Version 2.0 (http://www.apache.org/licenses/LICENSE-2.0). Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.

---

## 3. Optional User-Downloaded Dictionaries (Not Bundled)

When a user explicitly chooses to download the English (`en_US`) spell-check dictionary from within the app, dictionary files (`en_US.aff`, `en_US.dic`) are fetched from the pinned LibreOffice dictionaries repository (https://github.com/LibreOffice/dictionaries) with SHA-256 verification and are governed by the SCOWL / BSD-like dictionary license.
