# Attention Studio — Shared Standards

Applies to all five apps: Attention Reset, Deep Focus Studio, Dopamine Menu, Better Habits, Screen-Free Life.
Each app is built separately, on request, as its own single self-contained HTML file. Never merge apps. Never build an app until its own brief is supplied.

## Brand
- Attention Studio · Personal Productivity Collection
- Promise: "Take control of your time. Protect your attention. Build better routines."
- Tone: adult, calm, gender-neutral, plain. No childish art, no clinical styling, no ADHD positioning, no heavy wellness language.
- Never claim medical/therapeutic validity, addiction treatment, or measurement of dopamine or other neurochemistry.

## Color tokens
```css
--bg:#F7F5F0;  --surface:#FFFFFF; --text:#252722;
--text-2:#6B6D64;      /* small/body secondary text (4.8:1 on bg) */
--text-3:#777970;      /* spec grey: large text (>=18px or 14px bold) and non-text only (4.05:1 on bg) */
--accent:#899687;      /* sage: fills, chart series, focus rings, icons. NOT for small text (3.1:1) */
--accent-strong:#5F6B5D; /* sage for text, links, primary buttons with white text (5.6:1) */
--accent-2:#B6A998;    /* taupe: decorative/secondary chart series only (2.3:1) */
--accent-soft:#EEF0EC; --accent-2-soft:#F2EEE8;
--border:#E9E6DE;      /* decorative dividers only */
--border-strong:#C9C5BA; /* card emphasis, secondary buttons */
--border-input:#8E8B80;  /* input outlines: 3.4:1 on white, meets WCAG non-text contrast */
--focus:#5F6B5D;         /* focus ring (sage #899687 is only 2.8:1 on ivory) */
--success:#46704C; --warning:#8A6420; --error:#A3463D;  /* all >=4.9:1 on white and on their soft tints */
/* Dark theme (reference implementation: attention-reset.html) */
/* bg #1A1B18, surface #23251F, text #ECEAE3, text-2 #ADAFA5, accent-strong #AEBBAA (dark text on it), success #8DB892, warning #D3A75A, error #E08B80 */
--success-soft:#EAF1EA; --warning-soft:#F6EFE2; --error-soft:#F5E7E5;
```
Contrast figures were computed with the WCAG formula. Re-check any new text/background pair.

## Typography
- Stack: `-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif`. No web fonts.
- Scale: page title 28/600, section 18/600, card title 15/600, body 15/400, label 13/500, caption 12/400. Line height 1.5 body, 1.25 headings.
- Metrics: `font-variant-numeric: tabular-nums`.

## Layout and components
- Spacing scale 4/8/12/16/24/32/48. Radii: 6 (inputs, chips), 10 (buttons), 14 (cards), 18 (modals).
- Shadows: `0 1px 2px rgba(37,39,34,.04), 0 4px 16px rgba(37,39,34,.04)`; modals slightly stronger. No gradients, no neon.
- Navigation: left sidebar ≥ 960px; bottom tab bar < 720px; collapsible in between. Brand mark + app name at top of sidebar.
- Buttons: primary (accent-strong fill, white text), secondary (white, border-strong), ghost, danger (error). Min target 40px (44px on touch).
- Inputs: white, 1px border-strong, 6px radius, visible label above, helper/error text below, error state uses --error and an icon, not color alone.
- Modals: native `<dialog>`, focus trapped, Esc closes, focus returns to opener. Destructive confirms name the exact consequence; full reset requires typing the app name.
- Toasts: bottom-right (bottom-center on mobile), `role="status"`, auto-dismiss 4s, errors persist until dismissed. Undo for single-record deletes.
- Empty states: icon, one-line explanation, one primary action, optional "Load sample data".
- Icons: inline SVG, 1.5px stroke, 20px, `currentColor`, `aria-hidden` unless meaningful.
- Motion: 150–220ms ease-out; honour `prefers-reduced-motion`.
- Charts: hand-built inline SVG. Sage primary series, taupe secondary, gridlines in --border, labelled axes and date range, `<title>`/`aria-label` summary plus a text/table alternative. Empty chart shows an empty state, never fake data.

## Technical rules
- One HTML file, embedded CSS + vanilla JS, no CDN, network, analytics or tracking. Works from `file://` offline.
- Storage adapter with one interface (`get/set/delete/clear/exportAll/importAll`): IndexedDB → localStorage fallback → in-memory with a persistent warning banner. Settings shows which backend is active.
- Namespacing: IndexedDB database `attention-studio-<app-slug>`; localStorage keys prefixed `as.<app-slug>.`.
- Every record: `id` (crypto.randomUUID with fallback), `createdAt`, `updatedAt` (ISO strings). Dates stored as local `YYYY-MM-DD` where day-level.
- Backup format: `{ "brand":"attention-studio", "app":"<slug>", "schemaVersion":N, "exportedAt":ISO, "data":{...} }`. Filename `attention-studio-<slug>-backup-YYYY-MM-DD.json`. Import validates app + schema, previews counts, offers Replace or Merge, and never partially applies a bad file.
- Sample data flagged `sample:true`, shown with a "Sample" badge and removable in one action without touching real records.
- Settings always includes: export, import, remove sample data, reset all data, and a plain-language storage notice (clearing browser data, private windows, or switching browsers/devices can lose data; back up regularly). Show "last backup" date and a gentle reminder after 14 days.
- All stats derive from stored records. No hardcoded progress.
- Accessibility: semantic landmarks, labels on every control, visible focus ring (2px --focus + offset), full keyboard operation, `aria-live` for updates, WCAG AA contrast.
- Hash routing (`#/view`). The skip link must move focus with JS, not change the hash.
- Shared code lives as fragments in `/projects/sandbox/.qa/dfs/` (`shared.css`, `shared-core.js`, `shared-ui.js`). `build.py` there shows how an app's HTML is assembled from them. Avoid duplicate element IDs between page filters and modal forms.
- Timers must use timestamps (Date.now at start plus accumulated time), never tick counting. Test them with Playwright's `page.clock`.
- Reuse the Attention Reset file as the reference for shared code: the storage adapter, modal/confirm/toast, chart builder, backup validation and import preview, sample-data handling.
- Only Chromium is available for automated QA in this sandbox. Firefox and WebKit need system libraries that can't be installed here.

## QA before delivery
Run in a real browser (Playwright, offline, from file://): every button and form, add/edit/delete, persistence across reload, export → reset → import round-trip, empty states, invalid input, 375px/768px/1280px widths, keyboard-only pass, zero console errors. Report only what was actually tested; state what wasn't (e.g. real Safari/iOS).

## Delivery per app
`attention-studio/<slug>/<slug>.html` plus `README.md` containing: user guide, feature summary, local storage and backup explanation.
Slugs: `attention-reset`, `deep-focus-studio`, `dopamine-menu`, `better-habits`, `screen-free-life`.
