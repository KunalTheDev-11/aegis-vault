# Security Policy

Aegis Vault is an open-source, **unaudited** zero-knowledge web application. Responsible security reviews and vulnerability reports are strongly appreciated.

## Reporting a Vulnerability

**Please do not open a public GitHub issue for exploitable security vulnerabilities.**

Instead, report privately via **GitHub Private Vulnerability Reporting** (`Security → Advisories → Report a vulnerability` on this repository).

Please include:
- A clear description of the vulnerability and impact.
- Minimal reproduction steps or proof-of-concept (do **not** attach real vault data or keys).
- Affected component (e.g., Web Crypto key derivation, `firestore.rules`, Markdown parser / XSS, view-once share flow, offline HTML archive, Screen Shield).

I will aim to acknowledge reports within **72 hours** and coordinate a fix before public disclosure.

## Scope & Known Architectural Constraints

The following are **known limitations** (not treated as critical bypasses):
- **OS screenshots / external cameras:** Browsers cannot physically prevent OS-level screen capture or filming a display; Screen Shield is strictly best-effort defense-in-depth.
- **Compromised client device:** Keyloggers, malware, or malicious browser extensions running while the vault is unlocked can read decrypted RAM contents.
- **First-load CDN metadata:** Tailwind CSS, Google Fonts, and the Firebase SDK are loaded from public CDNs when running the online app (the exported standalone HTML archive has zero external dependencies).
- **Firebase project config:** The client-side `firebaseConfig` object in `index.html` is public by design in Firebase web apps; data isolation relies strictly on Cloud Firestore Security Rules (`firestore.rules`) plus client-side AES-256-GCM encryption.
- **Weak passphrases:** Offline brute-force resistance depends on passphrase entropy.

## Out of Scope
- Automated denial-of-service against third-party CDNs or Firebase infrastructure.
- Reports containing or testing against real users' Firebase UIDs or vaults.
