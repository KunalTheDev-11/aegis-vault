# Changelog

All notable changes to Aegis Vault are documented here.

## [2.0.0] — 2026-12-28

### Security & Privacy
- **Duress / Decoy Vault Passphrase**: Secondary passphrase unlocking a separate harmless decoy journal (`aegis_vault/duress_data`) without exposing or unwrapping the real Vault Master Key.
- **Per-Entry Extra Lock**: Re-prompt for Master Passphrase (+ Vault PIN) or custom PBKDF2-SHA512 PIN before opening specific sensitive entries, masking previews and search snippets.
- **Zero-Knowledge View-Once Sharing**: Ephemeral 256-bit key in URL `#fragment`, optional PBKDF2-SHA512 (300K) passcode, bot-safe `"Reveal & Permanently Destroy"` gate, immediate server burn on valid decrypt, URL hash scrub, server TTL (max 8 days), and owner-scoped revocation (`aegis_shares`).
- **Tamper-Evident Encrypted Audit Log**: Rolling SHA-256 hash-chained audit trail (`aegis_vault/audit_log`) with failed-attempt buffering and chain verification.
- **Screen Shield & Capture Defense**: Blur curtain on focus loss / snipping tools, `PrintScreen` clipboard wipe & curtain flash, `@media print` & `Ctrl/Cmd+P` blocking, optional repeating diagonal watermark, and anti-copy / right-click guard.
- **Cloudflare Pages Edge Headers (`_headers`)**: Strict Content-Security-Policy, HSTS, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, `Permissions-Policy` (preserving `microphone=(self)`), and smart caching.
- **Hardened Firestore Rules (`firestore.rules`)**: Strict `request.auth.uid == uid` owner isolation, schema/bounds validation, default-deny catch-all, and `aegis_shares` rules.

### Writing, Media & Organization
- Multi-photo encrypted gallery strip with Lightbox carousel (keeps first photo in legacy `attachment` field for v1 compatibility).
- Compressed 24 kbps encrypted voice-note recording (`MediaRecorder`) with inline audio players and 900 KB document budget protection.
- Notebooks (`+NB` modal, filter, Insights breakdown), `[[wiki-links]]` with live autocomplete and auto-creation, and collapsible RAM-only Backlinks panel.
- Optional Daily Word Goal ring (top header + Insights) and previous-year **On This Day** memory cards.
- Hardened Markdown parser with inline code isolation, ordered lists, GFM tables, `~~strikethrough~~`, `==highlight==`, fenced code headers + copy buttons, and code-aware task checkbox toggling.
- Added 2 new themes (`Oceanic Cyan`, `Royal Violet`), Meeting & Weekly Review templates, keyboard-navigable Command Palette, typography/measure preferences persisted in `localStorage`, search highlighting, sorting, Archive view, Duplicate, Copy/Download `.md`, and 8-second in-RAM Undo on delete.

### Offline-First, Reliability & Portability
- Installable PWA (`manifest.webmanifest` + `sw.js`) and ciphertext-only IndexedDB cache + automatic online replay queue.
- Standalone zero-dependency **Offline HTML Reader** archive export with passphrase/PIN & recovery key unlock.
- Lock-screen `.aegis.json` backup restore with pre-upload verification, merge strategies, and `rawOnlyEntries` preservation for zero-loss backups.
- One-click **Verify All Entries Decrypt** integrity checker and expanded 6-step Live Crypto Self-Test.

### Critical Fixes
- Fixed `padPlaintext()` crashing with `QuotaExceededError` on payloads > 64 KB (chunked `crypto.getRandomValues` in 64 KB slices).
- Switched `bufToB64()` to 32 KB chunking for large encrypted attachments.
- Fixed Tailwind `accent` opacity classes (`bg-accent/35`, etc.) using `--accent-rgb` so heatmap cells, activity bars, and rings render accurately across all 6 themes.
- Fixed Proof Inspector byte breakdown to measure compact JSON + 4-byte length header.
- Expanded `panicLock()` to scrub all timers, undo buffers, modals, and residual DOM panes.
- Fixed malformed closing tag on `#record-voice-btn` and decoy-mode health/cache counters.
