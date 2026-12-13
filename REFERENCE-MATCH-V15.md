# Bagpack V15 — reference fidelity revision

V15 is a revision of the supplied V14 project, not a separate mockup. Its data formats, local storage keys, seed data, account PIN, vault encryption and existing Supabase configuration are retained. The new `reference-v15.css` is loaded last and cached by the updated service worker. It overrides older visual rules that caused gradient buttons, incorrect account cards and colored top borders. No test-only vault hooks or demo credentials are part of the application.

## Reference coverage
- Overview: measured 20% desktop sidebar, matching top bar, editorial heading, quick capture, six dock slots, dark health panel, notes/checklist, activity, composition and secure shortcuts.
- Library: 4 columns x 2 rows, single filter row, white cards, compact toggle, pagination, flat navy pill actions. The source image shows eight cards but says 1–12; V15 uses 8 and truthful pagination. The prior workbench/favorites filter remains accessible via All types.
- Collections: three white cards, distinct portfolio/game/tool icons, count, dashed preview, add from library, menu.
- Private Vault: shield monogram, visibility icon, local-only control, short cards; PIN gating retained.
- Secure Records: shared tabs and search; custom renderers for Passwords (meter, reveal), Bank Cards (colored card and reveal details), IDs (mask, issue/expiry), Email Accounts (category/2FA), Mobile Numbers (copy, recovery), Passkeys & Recovery (mask and status); Security To-do uses consistent layout.
- Notes: list filters, color dots, item count, compact list cards, full checklist title, progress, task input/category, task checkboxes and remove/edit, clear completed, list options, regular Markdown editor retained.
- Duplicate Review: three summary boxes, side-by-side review groups, search and suggestions, explicit selection/remove.
- Official Accounts: four-column flat white cards, profile monograms, check mark, visit/edit/menu controls.
- Categories: four-column grid, dot, real counts, category meter.
- Workbench and Cloud use the same design system; no distinct reference supplied.

## Intentional differences and limitations
Actual saved content drives counts, task lists and pins, not example content from the screenshots. Private records remain locked by default. No CVV is saved; its visual field is an informational placeholder. Vault counts aren't shown while locked. Font is a condensed editorial serif approximation using local/system typefaces (no original design font or editable design file supplied). Smaller devices reflow. Screenshot references are raster images, so exact pixel equality isn't claimed. Original secure backup export and plaintext JSON import remain; encrypted-backup restoration UI is not implemented.

## Running and upgrading
Back up local and secure records before replacing hosted files. Preserve the existing site origin and directory for local data. Start in the extracted `bagpack` directory with `python -m http.server 8000` and open `http://localhost:8000`. If the browser still displays V14, refresh after the new service worker installs; use a hard refresh, or unregister the service worker in DevTools (do not clear site data). The fixed vault password verifier and hint are unchanged from V14. The user-supplied password should remain private; do not publish this fixed-password project as a shared credential manager.
