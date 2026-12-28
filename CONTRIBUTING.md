# Contributing to Aegis Vault

Thank you for helping improve Aegis Vault! Bug fixes, UX refinements, accessibility upgrades, and security reviews are all welcome.

## Non-Negotiable Compatibility Rule

Existing user vaults and encrypted backups must **always** remain readable. When proposing changes:
1. **Never alter existing cryptographic constants, KDF inputs, or HKDF `info` strings** (`aegis-kek-v1`, `aegis-hmac-v1`, `aegis-recovery-kek-v1`, `aegis-entry-v1`, `aegis-vault-verifier-v1`).
2. **Never break existing Firestore paths** (`artifacts/{appId}/users/{uid}/aegis_vault/*` and `aegis_entries/{entryId}`).
3. **Keep new decrypted entry fields strictly optional** and omit them when empty/default so older app versions keep working seamlessly.
4. **Never store plaintext in `localStorage`, IndexedDB, service worker caches, or Firestore.**
5. **Preserve the zero-dependency standalone offline HTML exporter** (escape closing `</script>` tags inside template strings and verify zero external URLs).
6. **Keep `firestore.rules` synchronized** whenever a new document path or optional metadata field is introduced.

## Local Development

No build step or package installation is needed:
1. Fork and clone the repository.
2. Serve the folder locally over HTTP (required for ES modules & Service Worker testing), e.g.:
   ```bash
   npx serve .
   # or: python -m http.server 8080
   ```
3. Point `firebaseConfig` at your own **test** Firebase project (never commit your private test credentials or `.aegis.json` exports!).

## Pull Request Checklist

- [ ] Existing v1 vault metadata, entries, PINs, recovery keys, and `.aegis.json` backups still unlock and decrypt cleanly.
- [ ] No console errors on desktop (`1280×800`) and mobile (`390×844`).
- [ ] Any user-supplied Markdown, titles, tags, or share payloads are strictly HTML-escaped (XSS-safe).
- [ ] `sw.js` `CACHE_NAME` is bumped if static shell caching behavior changed.
- [ ] If external origins were added, `_headers` Content-Security-Policy was updated to match.
- [ ] No secrets, `.env` files, personal notes, recovery kits, or backup files are included in the commit.
