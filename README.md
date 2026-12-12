# Lexicontexta Studio

**Free local-first desktop CAT tool by [Lexicontexta](https://lexicontexta.com) (Language-Games)**  
**무료 데스크톱용 CAT 툴**

[![Releases](https://img.shields.io/github/v/release/ganzhiking/lexicontexta-studio?include_prereleases&label=Download)](https://github.com/ganzhiking/lexicontexta-studio/releases)
[![Issues](https://img.shields.io/github/issues/ganzhiking/lexicontexta-studio?label=Bug%20Reports)](https://github.com/ganzhiking/lexicontexta-studio/issues)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Support-FFDD00?logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/languagegameskr)

> This repository hosts **official releases, documentation, and issue tracking** for Lexicontexta Studio (freeware desktop application).  
> 이 저장소는 **Lexicontexta Studio**의 공식 설치 파일 배포(Releases) 및 버그 신고(Issues) 전용 저장소입니다.

---

## Download / 다운로드

👉 **[Latest Release (Windows 64-bit Installer `.exe`)](https://github.com/ganzhiking/lexicontexta-studio/releases/latest)**

- **System Requirements / 권장 사양**: Windows 10 / 11 (64-bit), 8 GB RAM recommended (4 GB minimum for small projects), WebView2 Runtime (auto-installed if missing).
- **License / 라이선스**: Free for personal & commercial translation work (Freeware, EULA included in installer).

### ⚠️ Windows SmartScreen Notice (Public Beta) / Windows SmartScreen 안내

The v0.1.0 Public Beta installer is currently **unsigned** (no commercial EV code-signing certificate yet). Windows Defender SmartScreen may display *"Windows protected your PC"* on first launch:

v0.1.0 공개 베타 설치 파일에는 아직 유료 코드 서명이 적용되어 있지 않아, 최초 실행 시 Windows Defender SmartScreen에서 *"Windows의 PC 보호"* 경고가 뜰 수 있습니다.

1. Click **"More info"** / **"추가 정보"**
2. Verify the file name is `Lexicontexta-Studio_0.1.0_x64-setup.exe` downloaded from this official GitHub Releases page
3. Click **"Run anyway"** / **"실행"**

---

## Key Features / 핵심 기능

- **Local-First Ownership**: Projects, Translation Memories (TM), and glossaries live in your own local working folder — no paywalls or word caps on manual editing, TM lookup, QA, or exports.
- **Professional CAT Grid**: Virtualized editor, inline tag chips, auto-propagation, 101%/100%/fuzzy TM matching, concordance search, terminology highlight, track changes, and review/reject workflow.
- **Export Quality Gate**: Automatic placeholder/tag/number/glossary QA checks and round-trip verification before export.
- **Optional Lexicontexta AI Bridge**: Connect your [Lexicontexta](https://lexicontexta.com) account only when you want context-aware AI draft translation or AI LQA.

---

## Supported File Formats (v0.1.0 Public Beta) / 지원 형식

| Tier | Formats |
| :--- | :--- |
| **Official / 공식 지원** | `.lxpkg`, `.xlsx`, `.csv`, `.xlf`, `.xliff`, `.sdlxliff`, `.mqxliff`, `.json`, `.tmx` |
| **Beta / 베타 지원** | `.docx`, `.pptx`, `.html`, `.md`, `.po`, `.yaml`, `.properties`, `.srt`, `.vtt`, `.xml`, `.strings`, `.resx`, `.resw` |

---

## Privacy & Network Transparency / 데이터 보관 및 네트워크 통신

- **Default (Offline / Local)**: All projects, TMs, and glossaries are stored only in your selected local working folder on your PC.
- **External connections happen ONLY when you explicitly use optional features**:
  1. **Lexicontexta AI Bridge** (`https://lexicontexta.com`) — device login & optional AI jobs
  2. **GitHub Remote Sync** (`https://github.com`, `https://api.github.com`) — optional team collaboration sync
  3. **Hunspell Spell-Check Dictionary** (`raw.githubusercontent.com/LibreOffice/dictionaries`) — optional `en_US` dictionary download (SHA-256 verified)
  4. **Web Reference Panel** (`https://`) — websites you explicitly open inside the reference pane
  5. **App Update Check** (`github.com/ganzhiking/lexicontexta-studio/releases`) — checks `latest.json` for one-click app updates (zero user or translation data sent)
- **Local LanguageTool**: Strictly communicates with `127.0.0.1` / `localhost` on your own machine.

---

## Bug Reports & Support / 버그 신고 및 문의

- **Bug Reports & Feature Requests**: [Open a GitHub Issue](https://github.com/ganzhiking/lexicontexta-studio/issues)
- **Email Support**: `info@language-games.com`
- **Website**: https://lexicontexta.com
- **Support Development**: [Buy Me a Coffee](https://buymeacoffee.com/languagegameskr)

---

**Copyright © 2026 Language-Games (언어-유희, Sole Proprietorship, Republic of Korea).**  
Third-party open-source attributions are available inside the app under **About → Open-Source Notices** (`THIRD-PARTY-NOTICES.md`).
