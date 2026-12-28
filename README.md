# Aegis Vault

**Zero-knowledge, client-side encrypted journal with a Duress Vault, View-Once burn-after-reading links, offline-first PWA sync, and a standalone 1-file HTML archive exporter.**

![AES-256-GCM](https://img.shields.io/badge/Cipher-AES--256--GCM-10b981?style=flat-square)
![PBKDF2-SHA512](https://img.shields.io/badge/KDF-PBKDF2--SHA512%20(600K)-0ea5e9?style=flat-square)
![Web Crypto API](https://img.shields.io/badge/Crypto-Native%20Web%20Crypto-6366f1?style=flat-square)
![PWA](https://img.shields.io/badge/Offline-PWA%20%2B%20IndexedDB-f59e0b?style=flat-square)
![License: MIT](https://img.shields.io/badge/License-MIT-slate?style=flat-square)

**Live Demo:** [aegis-kk.pages.dev](https://aegis-kk.pages.dev/) &nbsp;•&nbsp; **Mirror:** [kunalthedev-11.github.io/personal-website](https://kunalthedev-11.github.io/personal-website/)

> **Honest security note:** Aegis Vault is a solo, open-source, **unaudited** project built on the browser's native Web Crypto API. Do not treat any unaudited software as unbreakable—review the [Threat Model & Limitations](#honest-threat-model--limitations) below and always keep offline `.aegis.json` backups.

---

<!-- Tip: Replace this block with a 30-second GIF showing:
     Proof Inspector -> Duress Passphrase -> View-Once Share Burn -> Offline HTML Export -->

## Why Aegis Vault?

Every journal entry, title, tag, mood, notebook, photo, voice note, and revision snapshot is **padded to 2048-byte random blocks** and encrypted locally in browser RAM using a unique per-entry **AES-256-GCM** key before anything touches Firebase. Even with full database access, the server sees only opaque IDs, timestamps on vault metadata, and random-looking ciphertext.

## Key Features

### Privacy & Active Defense
- **Duress / Decoy Vault Passphrase** — Optional secondary passphrase on the normal unlock screen opens a separate, harmless decoy journal (`duress_data`) without ever unwrapping or touching your real Vault Master Key.
- **Per-Entry Extra Lock** — Re-prompt for your Master Passphrase (+ Vault PIN) or a custom per-entry PBKDF2-SHA512 PIN before opening specific sensitive entries. Previews and search snippets stay masked until unlocked for the session.
- **Zero-Knowledge View-Once Sharing** — Share a single entry via an end-to-end encrypted self-destructing link. The 256-bit decryption key lives **only in the URL `#fragment`** (never sent to Firebase or HTTP logs), supports an optional out-of-band passcode, uses a bot-safe **`Reveal & Permanently Destroy`** gate so chat preview bots don't burn links, deletes server ciphertext immediately after valid decryption, and supports owner-scoped revocation.
- **Tamper-Evident Encrypted Audit Log** — SHA-256 hash-chained log (`audit_log`) tracking vault creation, unlocks, prior failed attempts, passphrase rotations, recovery regenerations, exports, and integrity checks—with one-click chain verification.
- **Screen Shield & Capture Defense** — Best-effort blur curtain on window focus loss / Alt-Tab / snipping tools, `PrintScreen` clipboard wipe & flash curtain, `@media print` & `Ctrl/Cmd+P` PDF blocking, optional diagonal confidential watermark, and anti-copy / right-click guard.
- **Panic Lock, Stealth Decoy & Blur Mode** — Instant RAM wipe (`Shift + Esc`), realistic developer-docs boss screen (`Alt + B`, swaps tab title & favicon), shoulder-surfing hover-blur mode, inactivity auto-lock, lock-on-tab-switch, and 30-second clipboard auto-clear.
- **Live Crypto Self-Test & Proof Inspector** — Side-by-side raw Firestore ciphertext vs. RAM plaintext inspector with exact byte-level padding math, plus a 6-step Web Crypto diagnostic and one-click **Verify All Entries Decrypt** audit.

### Writing, Knowledge & Media
- **Markdown Editor (Write / Split / Preview)** — XSS-escaped parser supporting fenced code blocks with language badges & copy buttons, GFM tables, ordered/unordered/interactive task lists, `~~strikethrough~~`, `==highlight==`, `Tab` indent, smart list continuation, and starter templates.
- **Notebooks, `[[wiki-links]]` & Backlinks** — Organize notes into notebooks, type `[[` for live entry autocomplete, auto-create missing linked notes on click, and view incoming/outgoing links computed purely in RAM.
- **Multi-Photo Gallery & Encrypted Voice Notes** — Attach multiple compressed images (drag-drop, paste, or upload; lightbox carousel) and record compressed 24 kbps `MediaRecorder` voice notes stored inside the entry's encrypted payload. *(First photo stays mirrored in the legacy `attachment` field for v1 compatibility.)*
- **Calendar, 16-Week Heatmap & Insights** — Sunday-aligned activity heatmap, DST-safe current & best streaks, 14-day word chart, clickable mood/tag/notebook filters, optional **Daily Word Goal** ring, and **On This Day** memory cards—all computed in RAM.
- **Command Palette (`Ctrl/Cmd + K`)** — Full keyboard navigation (`↑`/`↓`/`Enter`) across decrypted entries, actions, views, and 6 obsidian themes (`Emerald`, `Midnight Amber`, `Crimson Cipher`, `Oceanic Cyan`, `Royal Violet`, `Monochrome`).

### Offline-First & Long-Term Portability
- **Local-First PWA + Encrypted Offline Queue** — Service worker (`sw.js`) caches the app shell while IndexedDB stores **only AES-256-GCM ciphertext** so you can unlock, read, write, and delete offline, automatically replaying queued writes when connectivity returns.
- **Zero-Loss `.aegis.json` Backups & Lock-Screen Restore** — Exports readable and unreadable ciphertext docs alike so no data is dropped; restore directly from the lock screen with pre-upload cryptographic verification.
- **Standalone 1-File Offline HTML Reader** — Exports a self-contained `.html` archive with **zero external dependencies or CDNs** that unlocks with your passphrase (+ PIN) or 256-bit Recovery Key in any browser decades from now.
- **Strict v1 Data Compatibility** — Existing vaults, PINs, recovery keys, Firestore paths, legacy single-photo entries, legacy tags, and unknown future fields work seamlessly with zero forced migration.

---

## Cryptographic Design

| Component | Algorithm / Spec |
|---|---|
| Password KDF | `PBKDF2-HMAC-SHA512`, `600,000` iterations, 32-byte salt |
| Key Expansion | `HKDF-SHA512` with domain-separated `info` strings (`aegis-kek-v1`, `aegis-hmac-v1`, `aegis-recovery-kek-v1`, `aegis-entry-v1`, `aegis-duress-kek-v1`, `aegis-duress-hmac-v1`) |
| Key Wrapping & Entries | `AES-256-GCM` with fresh 96-bit random IV and unique 256-bit per-entry HKDF salt |
| Verifier | `HMAC-SHA512` over `"aegis-vault-verifier-v1"` |
| Length Obfuscation | 4-byte BE plaintext length header + CSPRNG noise padded to `2048`-byte blocks (chunked in 64 KB slices) |
| Emergency Recovery | 256-bit random Recovery Key (64 hex chars) wrapping the Vault Master Key independently |
| View-Once Share | Fresh 256-bit URL `#fragment` key + optional `PBKDF2-SHA512 (300K)` passcode, immutable Firestore doc, server TTL max 8 days |
| Audit Log | Rolling `SHA-256` hash chain stored encrypted in `aegis_vault/audit_log` |
| Firestore Envelope | Strictly `{ ciphertext, iv, entrySalt, alg, kdf, padBlock }` (no plaintext metadata) |

---

## Honest Threat Model & Limitations

**Aegis Vault protects against:**
- Casual snooping, shoulder surfing, and browser tab/Alt-Tab previews (Screen Shield, Blur Mode, Decoy Screen).
- Compromised or curious Firebase/database admins reading note contents, titles, tags, media, or exact entry sizes.
- Chat link-preview bots prematurely consuming one-time share links.
- Accidental data loss from browser resets or future cloud shutdowns (`.aegis.json` + standalone offline HTML archive).

**Aegis Vault does NOT protect against:**
- Malware, keyloggers, malicious browser extensions, or a compromised OS/browser runtime while the vault is unlocked.
- Physical phone cameras, hardware capture cards, or privileged OS screenshot APIs (Screen Shield is best-effort).
- Third-party CDN metadata on first load (Tailwind CSS, Google Fonts, and Firebase SDK load from CDNs; the exported offline HTML reader has zero external requests).
- Weak passphrases (an attacker with a leaked database or exported archive can run unlimited offline brute-force guesses).
- Unencrypted exports (`.md` / `.json` exports warn explicitly before downloading).

---

## Self-Hosting (Bring Your Own Firebase)

Aegis Vault is pure static HTML/JS—no build step required.

1. **Fork or clone** this repository.
2. **Create a Firebase project**:
   - Enable **Authentication → Anonymous** (and **Email/Password** if you want cross-device sign-in).
   - Create a **Cloud Firestore** database.
   - Replace the default `firebaseConfig` object in `index.html` with your project's web config.
   - Paste [firestore.rules](firestore.rules) into **Firestore Database → Rules → Publish**.
   - Add your hosting domain(s) under **Authentication → Settings → Authorized domains**.
3. **Deploy** `index.html`, `manifest.webmanifest`, `sw.js`, and `_headers` to **Cloudflare Pages** (recommended—enforces HTTP CSP & security headers via `_headers`) or **GitHub Pages** (ignores `_headers`).
   - *Note:* Do **not** publish real `.aegis.json` backups, offline `.html` archives, or recovery keys to GitHub.

---

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl / Cmd + K` | Command Palette & RAM search |
| `Shift + Escape` | Instant Panic Lock (wipe RAM) |
| `Alt + B` | Stealth Decoy Screen |
| `Alt + Shift + B` | Toggle Shoulder-Surfing Blur Mode |
| `Ctrl / Cmd + Shift + F` | Toggle Zen Focus Mode |
| `Ctrl / Cmd + S` | Save & encrypt immediately |
| `Ctrl + Alt + N` | New encrypted entry |
| `Ctrl / Cmd + B / I` | Bold / Italic in editor |
| `Ctrl / Cmd + Shift + C` | Inline / fenced code |
| `Ctrl / Cmd + P` | Blocked when Screen Shield print-block is ON |
| `?` | Open shortcuts cheatsheet |

---

## Repository Structure

| File | Purpose |
|---|---|
| `index.html` | Single-file Aegis Vault application (HTML, CSS, Web Crypto, Firebase client) |
| `manifest.webmanifest` | Installable PWA manifest with inline SVG icons |
| `sw.js` | Offline-first shell service worker (bypasses Firebase API hosts) |
| `_headers` | Cloudflare Pages HTTP security headers, CSP, and cache rules |
| `firestore.rules` | Strict owner-isolated Cloud Firestore Security Rules (including `aegis_shares`) |
| `SECURITY.md` | Vulnerability reporting & cryptographic scope |
| `CONTRIBUTING.md` | Contribution rules & v1 backward-compatibility contract |
| `CHANGELOG.md` | Release history |
| `LICENSE` | MIT License |

---

## Contributing & Security

- Found a bug or vulnerability? Please read [SECURITY.md](SECURITY.md) before opening a public issue.
- Pull requests are welcome—please follow [CONTRIBUTING.md](CONTRIBUTING.md), especially the **v1 backward-compatibility rules**.

## License

Released under the [MIT License](LICENSE) © 2026 KunalTheDev-11.
