# Release Checklist

## Pre-release

- [ ] Verify `family-tree.html` loads without JavaScript errors.
- [ ] Confirm all required runtime files are present in the same directory:
  - `family-tree.html`
  - `elk-api.js`
  - `elk-worker.min.js`
- [ ] Confirm the worker URL resolves relative to the application (`./elk-worker.min.js`).
- [ ] Verify no CDN, external script, or network runtime dependency is required.
- [ ] Check that third-party license notices for ELK.js (`EPL-2.0 OR GPL-3.0-or-later`) are retained.
- [ ] Review `README.md` instructions and release version in `CHANGELOG.md`.

## Runtime Verification

Serve the project over HTTP(S) — direct `file://` execution is **not** a supported release test environment.

- [ ] Serve the project using a local HTTP server (e.g., `python -m http.server 8000`).
- [ ] Open `http://localhost:8000/family-tree.html` in a **fresh browser profile** (no cached files or pre-existing `localStorage`).
- [ ] **Mandatory Web Worker verification** (a page load alone does not prove worker execution):
  - [ ] `elk-worker.min.js` is requested and returns HTTP 200 in DevTools **Network**.
  - [ ] DevTools **Console** shows no worker initialization errors or fallback warnings (e.g., `Falling back to non-web worker version`).
  - [ ] A larger tree lays out without freezing the main UI thread.
- [ ] Verify automatic graph layout and orthogonal connectors.
- [ ] Test adding, editing, and removing people, multiple parents, relationship types (`biological`, `adoptive`, `step`, `foster`), multiple spouses/partners (`marriage`, `partner`, `divorced`), and derived sibling highlighting.
- [ ] Check pan, zoom, collapsible legend, and responsive layout.
- [ ] Test JSON backup and restoration (including legacy scalar backups).
- [ ] Test GEDCOM 5.5.1 and GEDCOM 7.0 import/export.
- [ ] Verify data persists after refreshing the page.
- [ ] Test a larger family tree for layout stability and check `?profile=1` timings if needed.
- [ ] Verify graceful fallback message when the worker cannot start.

## Release

- [ ] Commit the final tested files.
- [ ] Tag the release using semantic versioning (e.g., `git tag v1.0.0`).
- [ ] Publish release notes from `CHANGELOG.md`.
- [ ] Verify the release archive contains all three runtime files (`family-tree.html`, `elk-api.js`, `elk-worker.min.js`).
- [ ] Test a fresh extraction offline rather than relying on an existing browser cache.
- [ ] Confirm the documented deployment URL works.

## Independent GEDCOM 7.0 Validation

- **Validator:** [`python-gedcom7`](https://github.com/DavidMStraub/python-gedcom7) `1.4.0` (`gedcom7.loads` + `gedcom7.validate`)
- **Date:** `2026-12-31`
- **Issue found & fixed:** On a `5.5.1 → 7.0` export of the local 96-person MyHeritage tree, `python-gedcom7` reported `131` errors (`96× INDI > RIN`, `35× FAM > RIN`) because `RIN` was removed in GEDCOM 7.0. Fixed in `serializeGEDCOM7()` by emitting `RIN` as a schema-declared `_RIN` extension under `HEAD.SCHMA` (leaving the `5.5.1` exporter unchanged).

| Fixture | Top-level records | Validation issues |
|---------|------------------:|------------------:|
| Synthetic representative (`UTF-8`, `@@`, `CONT`, `SEX X`/`U`, `PEDI OTHER`/`PHRASE`, `ADOP.FAMC.ADOP BOTH`, `BIRT`/`DEAT`/`CAUS`/`PLAC`/`RESI`/`EMAIL`, `MARR`, `_CUSTOM` + `SCHMA`) | 10 | **0** |
| Synthetic edge cases (unnamed `//`, single-word name, `foster`, 3-parent child, divorced/partner, blank note lines, `@@` escaping) | 9 | **0** |
| Local 96-person MyHeritage `5.5.1 → 7.0` export *(not committed)* | 133 | **0** *(down from 131)* |

## Post-release

- [ ] Verify the hosted application (`https://family.abhrankan.duckdns.org/` and/or GitHub Pages mirror).
- [ ] Check `elk-worker.min.js` loading and Console cleanliness on the deployed origin.
- [ ] Preserve a JSON backup before upgrading existing data.
