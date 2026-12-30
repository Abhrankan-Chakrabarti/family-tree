# Offline Family Tree Builder

A lightweight, offline-first family tree editor built with plain HTML, CSS, JavaScript, and a locally bundled [ELK.js](https://github.com/kieler/elkjs) layout engine. No build step, backend, or CDN is required.

## Features

- **Add, edit, and remove people** with optional names (for unknown relatives), birth year/date, gender (`M`, `F`, `X`, `U`), notes, and independent **Manage Relationships** controls for multiple parents (`father`, `mother`, `parent` · `biological`, `adoptive`, `step`, `foster`) and spouses/partners (`marriage`, `partner`, `divorced`).
- **Automatic graph layout** using ELK.js (`layered` algorithm, orthogonal routing, `BRANDES_KOEPF` node placement) rendered with relationship-coded SVG connectors, collision-avoiding spouse detours, and a collapsible legend.
- **Derived sibling highlighting** on hover/selection (full, half, adoptive, foster, and step-siblings computed dynamically, never stored redundantly).
- **Local persistence** via browser `localStorage` under the `myFamilyTree` key.
- **Import & export** in JSON backup format and **GEDCOM 5.5.1 / 7.0** (`.ged`, defaulting to 5.5.1 on export; preserves event metadata, `PEDI`/`PHRASE`, nested `ADOP.FAMC.ADOP`, UTF-8, and unknown extension tags).
- **Pan & zoom viewport** (30%–250% zoom controls, click-and-drag panning, responsive mobile layout).
- **100% offline** — all dependencies are stored in this repository.

## Repository Structure

```text
family-tree/
├── family-tree.html       # Complete application (UI, state, import/export, SVG rendering)
├── elk-api.js             # Local ELK.js browser API wrapper (runs the layout in a Web Worker)
├── elk-worker.min.js      # Minified ELK.js Web Worker bundle (no CDN needed)
├── README.md              # Project documentation
├── RELEASE_CHECKLIST.md   # Pre-release, worker, and post-release verification checklist
└── CHANGELOG.md           # Release notes and version history
```

## Local Setup

Because ELK.js runs inside a Web Worker (`new Worker('./elk-worker.min.js')`), most browsers block loading the worker when opening `family-tree.html` directly via `file://`. Serve the folder over a local HTTP server instead:

### Using Python

```bash
cd family-tree
python3 -m http.server 8000
```

Then open [http://localhost:8000/family-tree.html](http://localhost:8000/family-tree.html).

*(On Windows, use `python -m http.server 8000` if `python3` is unavailable.)*

### Using Node.js

```bash
cd family-tree
npx serve .
```

Then open the printed localhost URL and navigate to `/family-tree.html`.

### Using VS Code

Open the folder in VS Code, install the **Live Server** extension, right-click `family-tree.html`, and choose **Open with Live Server**.

## Offline Distribution & Browser Requirements

The application is **offline-capable** (no backend, CDN, or internet connection required), but it must still be served over **HTTP(S)** for reliable browser Web Worker operation. Opening `family-tree.html` directly via `file://` is **not** a supported deployment method.

### Required Files

Keep all three runtime files together in the same directory without renaming or relocating them (unless you update their references in `family-tree.html`):

- `family-tree.html` — Application interface, family data management, SVG rendering, and import/export logic.
- `elk-api.js` — ELK.js browser API and layout integration.
- `elk-worker.min.js` — Locally bundled Web Worker used for graph layout.

### Verifying an Offline Copy

Before distributing an offline archive:

1. Extract the files into a clean directory and disconnect from the internet.
2. Start a local static HTTP server (e.g., `python -m http.server 8000`) and open `http://localhost:8000/family-tree.html` in a **fresh browser profile**.
3. Confirm in DevTools that `elk-worker.min.js` loads with HTTP 200 in **Network** and that **Console** has no worker initialization errors or non-worker fallback warnings (such as `Falling back to non-web worker version`).
4. Create/edit relationships, refresh to verify `localStorage` persistence, and test JSON backup/restore and GEDCOM import/export.

### Known Limitations

- Direct `file://` execution is not supported for full layout because browsers restrict Web Worker loading over `file://`.
- If Web Worker initialization fails, the app shows a diagnostic message and falls back to a simplified grid layout (not the full ELK layout engine).
- Family data is stored in browser `localStorage`, isolated per browser and origin (different browsers or ports have separate storage).
- There is no automatic cloud synchronization or multi-user collaboration; use **Backup JSON** regularly.

## ELK.js Architecture

1. **Local Web Worker setup** — `family-tree.html` loads `./elk-api.js` and initializes ELK with a relative worker URL:
   ```js
   const ELK_WORKER_URL = new URL('./elk-worker.min.js', window.location.href).href;
   const elk = new ELK({ workerUrl: ELK_WORKER_URL });
   ```
   Running layout inside a Web Worker keeps the UI responsive while ELK computes node positions and edge routes.

2. **Two-pass measurement & layout** — Person cards are first rendered into the DOM so the browser computes each card's real height (`requestAnimationFrame`), and those dimensions are passed into `buildElkGraph()`.

3. **Graph model** —
   - Each person becomes a `person:<id>` node.
   - Each unique `(fatherId, motherId)` parent pair creates a compact `10×10` junction node (`family:<n>`) with edges from the parents to the junction and from the junction to their children.
   - Layout options use the `layered` algorithm directed `DOWN` with `ORTHOGONAL` edge routing, `LAYER_SWEEP` crossing minimization, `BRANDES_KOEPF` node placement (override via `?layout=NETWORK_SIMPLEX`), and `GREEDY` cycle breaking.
   - Opt-in browser rendering timings are available via `?profile=1` (logs counts and durations to DevTools Console; disabled by default).

4. **SVG edge rendering** —
   - Parent–child edges are drawn from ELK's computed `startPoint`, `bendPoints`, and `endPoint` coordinates.
   - Spouse links are drawn separately as dashed pink (`#db2777`) SVG paths so they don't distort ELK's generation ordering.

5. **Graceful fallback** — If the Web Worker cannot start (for example, if opened via `file://`), the app displays a diagnostic message and arranges cards in a simple grid so the editor remains usable.

## Data Storage & Privacy

- All tree data stays in your browser's `localStorage` (`myFamilyTree`). Clearing browser data will remove it unless you export a backup.
- Use **Backup JSON** regularly to save a copy of your tree.
- **Import JSON** and **Import .GED** replace the current tree after a confirmation prompt.

## Self-Hosted Deployment (Gitea + Nginx)

The repository is hosted on self-hosted Gitea (`https://git.abhrankan.duckdns.org/abhrankan/family-tree.git`) and served as a static site via Nginx on EC2 (since Gitea does not include built-in Pages):

- **URL:** `https://family.abhrankan.duckdns.org/`
- **Checkout path:** `/var/www/family-tree`
- **Access & headers:** Protected by Nginx `auth_basic` (`Basic realm="Family Tree"`), Let's Encrypt TLS, `X-Robots-Tag: noindex, nofollow, noarchive`, and `X-Frame-Options: DENY`.
- **Updating:** Pull the latest commits on the EC2 host:
  ```bash
  git -C /var/www/family-tree pull --ff-only
  ```

## GitHub Pages Deployment

Since this is a static site with local dependencies, you can host it directly on GitHub Pages:

1. Open the repository on GitHub: [Abhrankan-Chakrabarti/family-tree](https://github.com/Abhrankan-Chakrabarti/family-tree).
2. Go to **Settings** → **Pages**.
3. Under **Build and deployment** → **Source**, select **Deploy from a branch**.
4. Choose branch **`main`** and folder **`/ (root)`**, then click **Save**.
5. After deployment finishes, the app will be available at:
   ```text
   https://abhrankan-chakrabarti.github.io/family-tree/family-tree.html
   ```

> **Tip:** GitHub Pages automatically serves `index.html` at the root URL (`https://abhrankan-chakrabarti.github.io/family-tree/`). If you want the root URL to load the app directly, rename `family-tree.html` to `index.html` (or add a redirect `index.html`).

## License

`elk-api.js` and `elk-worker.min.js` are part of the Eclipse Layout Kernel (`elkjs`), licensed under EPL-2.0 OR GPL-3.0-or-later.
