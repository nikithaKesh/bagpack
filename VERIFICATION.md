# V15 verification

- JS syntax: app, secure-vault, service worker passed `node --check`.
- HTML: duplicate IDs, missing local script/style files and unresolved static SVG references checked.
- Browser: isolated Chromium document with original app scripts, actual seed data, in-memory storage fixture and no external network; tested page rendering (overview, library, collections, duplicate review, official accounts, categories and notes), 8-card library pagination and task completion. Visually inspected screenshots and corrected earlier high-specificity CSS conflicts.
- Secure-record presentation: isolated test-only injected dummy records, 3 cards per each of seven categories; tested mask/reveal/hide. The test hook is not part of the final project.
- Crypto: Node WebCrypto fixed verifier, wrong password rejection, AES-GCM encrypt/decrypt and legacy re-encryption primitive tests passed.
- Not fully tested: production browser navigation, origin-based persistence, PWA lifecycle, live Supabase sync, full end-to-end encrypted-vault unlock/migration, or all actions. Browser navigation was blocked in this environment; screenshot tests were carried out in an isolated document, not a deployed site. No claim of exact pixel equality.
