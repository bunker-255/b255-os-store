<div align="center">

<a href="https://bunker-255.github.io/b255-os-store/">
  <img src="./assets/store-banner.jpg" alt="B255 OS Store — Modular OWL Ecosystem" width="100%">
</a>

<br><br>

[![Live Catalog](https://img.shields.io/badge/Catalog-GitHub_Pages_Live-00FF99?style=for-the-badge&logo=githubpages&logoColor=0c0c0f&labelColor=0c0c0f)](https://bunker-255.github.io/b255-os-store/index.json)
[![B255 OS](https://img.shields.io/github/v/release/bunker-255/b255-os?style=for-the-badge&logo=android&logoColor=33CCFF&label=B255_OS&color=141418&labelColor=0c0c0f)](https://github.com/bunker-255/b255-os/releases/latest)
[![Languages](https://img.shields.io/badge/Locales-8_Languages-33CCFF?style=for-the-badge&logo=googletranslate&logoColor=0c0c0f&labelColor=0c0c0f)](#localized-catalogs)

<br>

[![Widgets](https://img.shields.io/badge/Widgets-516-141418?style=flat-square&logo=codeblocks&logoColor=33CCFF)](#catalog-endpoints)
[![Apps](https://img.shields.io/badge/Mini--Apps-106-141418?style=flat-square&logo=android&logoColor=00FF99)](#catalog-endpoints)
[![Faces](https://img.shields.io/badge/Full--Page_Faces-97-141418?style=flat-square&logo=iconify&logoColor=33CCFF)](#catalog-endpoints)
[![Themes](https://img.shields.io/badge/Themes-493-141418?style=flat-square&logo=palette&logoColor=00FF99)](#catalog-endpoints)
[![Panels](https://img.shields.io/badge/System_Panels-5-141418?style=flat-square&logo=window&logoColor=33CCFF)](#catalog-endpoints)

<p>
  <a href="https://bunker-255.github.io/b255-os-store/"><strong>Live Endpoint</strong></a> ·
  <a href="https://github.com/bunker-255/b255-os"><strong>B255 OS Launcher</strong></a> ·
  <a href="#featured-in-store"><strong>Featured</strong></a> ·
  <a href="#catalog-endpoints"><strong>Catalog Schema</strong></a> ·
  <a href="#adding-or-updating-an-owl-package"><strong>Publishing Guide</strong></a> ·
  <a href="#по-русски"><strong>Русский</strong></a>
</p>

</div>

<br>

> [!NOTE]
> **Unified static distribution hub for [B255 OS](https://github.com/bunker-255/b255-os).** Served directly from GitHub Pages at `https://bunker-255.github.io/b255-os-store/`, powering the in-launcher Store, one-tap updates, SHA-256 verification, localized metadata, and QR / deep-link widget sharing.

---

## Featured in Store

<table>
  <tr>
    <td width="28%" align="center" valign="middle">
      <a href="./apps/bunker-255/b255-totp/app.owl">
        <img src="./apps/bunker-255/b255-totp/preview.png" alt="B255 TOTP v2.2.0 Preview" width="210">
      </a>
    </td>
    <td width="72%" valign="top">
      <h3>B255 TOTP — Offline RFC 6238 2FA Vault (<code>v2.2.0</code>)</h3>
      <p>Zero-network authenticator mini-app built natively in <strong>OWL v29</strong> for B255 OS:</p>
      <ul>
        <li><strong>Instant Single-Process TOTP Engine</strong> — pure core <code>perl</code> + <code>python3</code> fast-path RFC 6238 HMAC-SHA1 (6 &amp; 8 digits), verified against official RFC vectors.</li>
        <li><strong>30s Precision Chronometer</strong> — live color-shifting arc timer, service brand badges, favorites pinning, and instant search.</li>
        <li><strong>One-Tap Clipboard &amp; URI Import</strong> — copies codes with a green banner toast and imports <code>otpauth://</code> URIs or Base32 secrets cleanly.</li>
      </ul>
      <p>
        Source: <a href="./apps/bunker-255/b255-totp/app.owl"><code>apps/bunker-255/b255-totp/app.owl</code></a> ·
        Author: <code>bunker-255</code> · License: <code>MIT</code>
      </p>
    </td>
  </tr>
</table>

---

## Catalog Endpoints

All Store tabs inside **B255 OS** read these root endpoints (plus localized overrides under `/<lang>/`):

| Feed | File | Items | Purpose |
|---|---|---:|---|
| **Widgets** | [`index.json`](./index.json) | `516` | Home screen tiles, system monitors, utilities, tools |
| **Mini-Apps** | [`apps.json`](./apps.json) | `106` | Standalone full-screen OWL apps (`OwlAppActivity`) |
| **Faces** | [`faces.json`](./faces.json) | `97` | Multi-page full-screen launcher layouts |
| **Themes** | [`themes.json`](./themes.json) | `493` | Color palettes applied across `style.toml` and OWL UI |
| **Panels** | [`panels/`](./panels) | `5` | Custom drawers, keybars, and strips |
| **Deep-Links** | [`w/`](./w) | — | Share &amp; QR endpoint (`https://bunker-255.github.io/b255-os-store/w#`) |

---

## Repository Structure

```text
b255-os-store/
├── index.json               # Master widgets catalog (en)
├── apps.json                # Master mini-apps catalog (en)
├── faces.json               # Master faces catalog (en)
├── themes.json              # Master themes catalog (en)
├── assets/                  # Store presentation assets
├── apps/<author>/<slug>/    # Full-screen app.owl + preview.png
├── widgets/<author>/<slug>/ # Home widget.owl + preview.png + screens/
├── faces/<author>/<slug>/   # Full-page face.owl + pages
├── panels/<author>/<slug>/  # Panel .owl packages
├── w/                       # Widget share & QR landing handler
└── {de,es,id,pt,ru,tr,zh}/  # Localized catalog mirrors
```

<a id="localized-catalogs"></a>
**Localized Catalog Mirrors:** `de` · `es` · `id` · `pt` · `ru` · `tr` · `zh` (falls back to root English feeds automatically when needed).

---

## Adding or Updating an `.owl` Package

Every catalog entry in **B255 OS** is SHA-256 verified against its `.owl` source before installation:

1. Place your package under `<kind>/<author>/<slug>/` (`app.owl`, `widget.owl`, `face.owl`, or `panel.owl`) along with `preview.png`.
2. Compile and review via the OWL checker (`Review` / `owl check` / `owl review`) to obtain:
   - Exact **SHA-256** digest of the `.owl` file
   - Exact declared **`commands`** and **`requires`** permission disclosures
   - Zero compiler errors
3. Bump `version` in both the `.owl` `meta {}` block and the catalog JSON (`apps.json` / `index.json` / `faces.json`) **as well as every locale mirror** (`de/`, `es/`, `id/`, `pt/`, `ru/`, `tr/`, `zh/`).
4. Push to `main` — GitHub Pages serves updates automatically at [`https://bunker-255.github.io/b255-os-store/`](https://bunker-255.github.io/b255-os-store/).

---

## По-русски

**B255 OS Store** — единый статический каталог модулей для Android-лаунчера **[B255 OS](https://github.com/bunker-255/b255-os)** на базе GitHub Pages:

- **Состав каталога:** `516` виджетов (`index.json`), `106` мини-приложений (`apps.json`), `97` полноэкранных страниц (`faces.json`), `493` темы (`themes.json`) и `5` панелей (`panels/`).
- **Безопасность и обновления:** каждый `.owl`-файл проверяется по **SHA-256** и списку системных команд перед установкой и обновлением прямо внутри лаунчера.
- **Локализации:** полные зеркала каталогов для `en`, `ru`, `de`, `es`, `id`, `pt`, `tr`, `zh`.

---

<div align="center">

Part of the **[B255 OS](https://github.com/bunker-255/b255-os)** ecosystem · [Official Website](https://os.bunker-255.com) · [Download APK](https://github.com/bunker-255/b255-os/releases/latest/download/B255-OS.apk)

</div>
