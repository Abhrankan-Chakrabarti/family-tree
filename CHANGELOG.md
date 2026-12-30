# Changelog

All notable changes to **Offline Family Tree Builder** are documented in this file.

## [1.0.0] — 2026-12-30

### Verification Status

- **Local HTTP verification (`90a144d`):** Passed (`family-tree.html`, `elk-api.js`, and `elk-worker.min.js` returned HTTP `200`; zero Console errors/warnings; no `/favicon.ico` 404; parent–child ELK layout passed without freezing).
- **EC2 live-host verification (`https://family.abhrankan.duckdns.org/`):** Pending post-release validation (site is behind Nginx HTTP Basic Auth).

### Highlights

- **Offline operation:** No backend, CDN, or external runtime dependency required.
- **Local layout engine:** Bundled ELK.js (`elk-api.js` + `elk-worker.min.js`) executing graph layout inside a Web Worker.
- **Canonical relationship model:** `parents[]` (`father`, `mother`, `parent` · `biological`, `adoptive`, `step`, `foster`) and `spouses[]` (`marriage`, `partner`, `divorced`), with derived legacy compatibility projections (`fatherId`, `motherId`, `spouseId`).
- **Independent relationship management UI:** Dedicated **Manage Relationships** sidebar panel decoupled from basic person editing, plus `Links` shortcut on every card.
- **Relationship-aware visualization:** Color/dash-coded parent–child and spouse edges, narrow-gap collision-avoiding orthogonal spouse detours, top-aligned generation layers, continuous bridged family junctions, collapsible legend, and hover/selection derived sibling highlighting (`full`, `half`, `adoptive`, `foster`, `step`).
- **Performance:** Precomputed/filtered spouse routing (~29× faster on a 94-person tree), `BRANDES_KOEPF` default node placement (override via `?layout=NETWORK_SIMPLEX`), and opt-in `?profile=1` browser rendering profiler.
- **Data portability:** JSON backup/restore (backward-compatible with legacy scalar backups) and preservation-first **GEDCOM 5.5.1** (default export) and **GEDCOM 7.0** import/export (`DEAT`, `CAUS`, `PLAC`, `MARR`, `RESI`, `EMAIL`, `NPFX`, `CONT`/`CONC`, `PEDI`/`PHRASE`, nested `ADOP.FAMC.ADOP`, UTF-8, BOM stripping, `@VOID@`, leading `@@` escaping, `HEAD.SCHMA` extension declarations).
- **Local persistence:** Browser `localStorage` under the `myFamilyTree` key.
- **Documentation:** Added `RELEASE_CHECKLIST.md`, `CHANGELOG.md`, self-hosted Gitea/Nginx deployment instructions, and inline SVG favicon.

### Distribution Requirements

The release must include all three runtime files in the same directory:

- `family-tree.html`
- `elk-api.js`
- `elk-worker.min.js`

### Known Limitations

- Direct `file://` execution is not supported for full Web Worker operation because browsers restrict worker loading over `file://`; serve over HTTP(S) instead.
- If Web Worker initialization fails, the application displays a diagnostic message and falls back to a simplified grid layout.
- Data is stored locally per browser and origin in `localStorage` with no automatic cloud sync or multi-user collaboration.

### Upgrade Recommendation

Export a **Backup JSON** file before replacing or upgrading an existing installation. Keep all three runtime files together when extracting or updating the release.

### Dependencies & Licensing

Bundled ELK.js files (`elk-api.js`, `elk-worker.min.js`) retain their upstream license: **EPL-2.0 OR GPL-3.0-or-later**.
