# Bagpack — Reference workspace redesign

## Run / upgrade

1. Back up the existing library and export the encrypted Secure Records backup before replacing anything.
2. Extract this archive. From the `bagpack` directory run `python -m http.server 8000` and open `http://localhost:8000`, or deploy the static files to the existing HTTPS origin. Keep the original browser profile and origin to retain its localStorage / IndexedDB data. Opening a different origin starts a separate data store.
3. Use the existing app PIN (unchanged). Secure Records has a separate, fixed master password supplied in the request. Its hint is “A familiar nickname, a symbol and four digits.” A legacy vault prompts for its former passphrase and the configured password to re-encrypt it. No plaintext master password is stored in the project. A fixed verifier is still susceptible to offline guessing; keep this project private.
4. Refresh after deployment; the service-worker cache version has been bumped. Do not clear site data to refresh assets.

## Implemented

- Overview: editorial header, quick URL/text capture, pin management, live health calculations and donut, checklist completion, recent activity filters, category composition, secure section shortcuts.
- Library: reference-style compact cards with categories, domain, descriptions and Open / Edit / Details; filter toolbar, pagination, compact view and backup/restore integration. Private links are excluded from ordinary Library, recent activity, collection selection and duplicate review. Existing page size of 48 retained, rather than hard-coding the inconsistent example count.
- Collections: three-column layout, resource count, Add from Library, searchable membership editor, rename, description and delete. Workbench uses the same card system. Categories link to filtered Library (Private Vault links to its own view).
- Notes: All / Notes / To-do lists filter, color filter, ordinary rich Markdown note editor preserved. New dedicated to-do list creation, tagged tasks, add/edit/delete, completion, progress, clear completed, pin, color, title and dashboard integration. Lists use a versioned JSON envelope in the existing note content column, preserving storage/backup/cloud schema compatibility. Older builds will show the envelope as raw text.
- Secure Records: shared tabs, search, category cards, password strength and masking, mobile-number copy, bank-card illustrations, existing import and encrypted backup. Password verifier is salted PBKDF2-SHA256; encryption still AES-256-GCM with per-vault salt and random IV. Lock on leaving the page, tab visibility loss or inactivity remains enabled.
- Shared light theme, navy/mint accents, serif headings, responsive layouts. Existing dark theme preference retained. Workbench, Cloud and security to-do use the shared styling since no dedicated reference screens were supplied.
- Existing library seed retained. Existing general backup module integrated into its original state scope; previously it was unable to access the app's private state. Fixed filtered duplicate deletion index, preservation of statuses after initial migration, and custom categories. Collection membership synchronization now reconciles deletions; cloud operations need verification on the real backend.

## Differences and limitations

- Screenshots provide mock record counts, pin names, example notes and secure details. These are not imported or faked. Real counts and contents come from the existing browser or bundled seed. Secure-record dashboard shortcuts do not display counts while locked.
- CVV and bank PIN storage are intentionally not added. The encrypted vault's backup export remains available, but encrypted backup restoration UI was not implemented (the existing plain JSON import remains available). Passkeys are reference records only, not actual WebAuthn credentials.
- Private Vault is the original PIN-gated link area, not the AES-encrypted Secure Records vault. Its underlying seed, local storage and general backups may contain unencrypted private links. The app PIN is a convenience gate, not strong security. Existing third-party CDN scripts remain; no independent security audit has been performed. Do not use this as the sole storage for valuable credentials.
- Cloud sync, authenticated link-checking function, third-party dependencies and actual device/browser appearance require deployment testing. No live backend changes made.
- Browser automation attempted but the environment blocks local/HTTPS/file navigation. Syntax, static HTML references and cryptographic primitive checks passed; end-to-end UI interactions were not verified.
