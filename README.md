# How to Build All Six Projects — Visual Guide

A step-by-step, screenshot-driven guide to the six portfolio projects: **Matriot Guest App**, **NorthStar Payments**, **Ironwood**, **Clearpath**, **Grounded Docs**, and **Agent City**. For each one you get what it is, how it is built, how to create it, how to run it locally, how to customize it, how to deploy it where applicable, and how to verify it. The guide also covers installing **Hermes Agent**, connecting it to an external model endpoint, and publishing the docs in **GitBook**.

**Live guide:** this page (GitHub Pages)
**Interactive apps:** [Matriot](https://henrimety.github.io/matriot-guest-app/) · [NorthStar](https://henrimety.github.io/northstar-payments/) · [NorthStar merchant app](https://henrimety.github.io/northstar-payments/merchant-app.html) · [Ironwood](https://henrimety.github.io/ironwood/) · [Clearpath](https://henrimety.github.io/tax-services-app/) · [Grounded Docs repo](https://github.com/henrimety/rag-qa-lab) · [Agent City](https://henrimety.github.io/agent-city/). Start the RAG app locally to use its dashboard at `http://127.0.0.1:8000/dashboard`.

> The first five are independent static prototypes. They are not the official Marriott app, a real payments processor, a consulting firm, tax software, or a real city simulation. All five run without a build step; the only external services are fonts, map tiles, weather (Matriot), and the demo data baked into the apps. Grounded Docs is a local Python service with a local embedding index; it is not a GitHub Pages site and can optionally use an LLM API.

---

## The six projects at a glance

| Project | What it is | Live | Repo / branch | Stack |
|---|---|---|---|---|
| **Matriot Guest App** | Interactive guest journey for Marriott Savannah Riverfront: stay, explore, order, concierge, account; live weather, real map, room rates. | https://henrimety.github.io/matriot-guest-app/ | `henrimety/matriot-guest-app` / `main` | Single `index.html` + `og-image.png` |
| **NorthStar Payments** | Marketing site for a fictional interchange-plus payments company, plus a merchant app (statement, test payments, ledger, disputes, concierge). | https://henrimety.github.io/northstar-payments/ · `/merchant-app.html` | `henrimety/northstar-payments` / `master` | HTML/CSS/JS, multi-file |
| **Ironwood** | AI & cloud consulting practice site with a scored diagnostic, cost calculator, team, FAQ, chat assistant, and contact form. | https://henrimety.github.io/ironwood/ | `henrimety/ironwood` / `main` | HTML/CSS/JS |
| **Clearpath** | Single-file 2025 federal tax-filing UX prototype: W-2 boxes, Schedule C, deductions, Child Tax Credit, results, print/PDF, simulated e-file. | https://henrimety.github.io/tax-services-app/ | `henrimety/tax-services-app` / `master` | Single `index.html` |
| **Grounded Docs** | Local RAG service: 8 docs/42 chunks, MiniLM + BM25/RRF retrieval, extractive or LLM answers, citations, abstention, and a corpus/retrieval/eval dashboard. | Local: start the server; dashboard `/dashboard` | `henrimety/rag-qa-lab` / `main` | FastAPI, Fastembed, NumPy, pytest |
| **Agent City** | A Three.js city of 11 project buildings, 12 backdrop blocks, 34 file cars, traffic, four public places, and day/night lighting. | https://henrimety.github.io/agent-city/ | `henrimety/agent-city` / `main` | Single HTML + vendored three.min.js |

**Before you start:** a browser, VS Code or any editor, Git, and Python 3 for the local preview commands. The first five are static — no database, no server-side code, no build step. Grounded Docs needs Python 3.10+ and `uv`, runs on `127.0.0.1:8000`, and is not deployed to GitHub Pages.

---

## The universal loop (every project)

1. Work in the repo folder, not on the live site.
2. Make one change, then run it locally before pushing.
3. Commit with a clear message.
4. Push to the default branch. Static projects rebuild on GitHub Pages in about 30–90 seconds; the RAG service needs a restart/redeploy on its Python host.
5. Open the live URL (or the local dashboard) and verify the change.

**Local preview command** (Windows PowerShell; macOS/Linux use `python3`):

```bash
cd /path/to/project
py -m http.server 8000
# then open http://localhost:8000
```

Use a local server rather than double-clicking the HTML when the app fetches files or uses modules. For the single-file apps, double-clicking also works.

**GitHub Pages deploy:** repo → **Settings → Pages** → **Source: Deploy from a branch** → choose the default branch (`main` or `master`) and **/ (root)** → **Save**. The URL is `https://henrimety.github.io/<repo>/`. Updates are automatic on push; hard-refresh if the browser shows the old version.

---

## 01 · Matriot Guest App

**Live:** https://henrimety.github.io/matriot-guest-app/ · **Repo:** `henrimety/matriot-guest-app` (`main`)

![Matriot Guest App home screen](assets/01-matriot-hero.png)

*What you are looking at: a dark pine/brass guest UI with a Savannah riverfront hero, live weather, and the primary journey actions. It is a UX prototype, not the official Marriott app.*

### What it does
Five tabs — **Stay**, **Explore**, **Order**, **Concierge**, **Account** — prototype a guest journey:

- **Stay:** photo hero, live Savannah weather (Open-Meteo), reservation with real December 2026 rates, a tap-to-use digital key, and live order/request status.
- **Explore:** four room types (2 Queen $182, King $224, River View $259), an Executive Suite quote card, and an OpenStreetMap of the property, River Street, City Market, and Forsyth Park.
- **Order:** Blue Savannah Bistro / Atrium Bar in-room dining with a cart and kitchen tracker.
- **Concierge:** chat that acts — towels, late checkout, Magnolia Spa, suite quotes, live weather, and real requests in app state.
- **Account:** Bonvoy-style profile, stays, order history, preferences, and a demo reset.

State persists in `localStorage`; **Account → Reset prototype** clears it.

### How it is built
- `index.html` — the whole app: HTML, CSS, and vanilla JavaScript in one file. No framework, no build step.
- `og-image.png` — social preview image.
- `README.md` — overview and run notes.

Dependencies load from CDNs: Leaflet 1.9.4 (SRI-pinned), Google Fonts, OpenStreetMap tiles, Open-Meteo, and Unsplash photos. Offline, the shell still runs but the map and weather will not.

### How to create it
1. Create a public repo named `matriot-guest-app`.
2. Add `index.html` as the only required file (plus `og-image.png` for the social preview).
3. Run it locally: double-click `index.html`, or `py -m http.server 8000` and open `http://localhost:8000`.
4. Confirm the weather strip and map render (needs internet).
5. Deploy: **Settings → Pages → main / (root) → Save**.
6. Verify: live URL returns 200, no console errors, weather/map load, a concierge action changes the UI, reset clears storage.

### Customize
Search `index.html` for `General McIntosh` (property), `182` / `224` / `259` (room rates), and `32.08` / `81.09` (Savannah coordinates for weather/map). Change the values, save, refresh. Keep a backup before large edits because everything is in one file.

![Matriot Stay view](assets/02-matriot-stay.png)

*The Stay view: room cards, rates, and the booking flow. The same file drives the other tabs.*

---

## 02 · NorthStar Payments

**Live:** https://henrimety.github.io/northstar-payments/ · **Merchant app:** https://henrimety.github.io/northstar-payments/merchant-app.html · **Repo:** `henrimety/northstar-payments` (`master`)

![NorthStar marketing homepage](assets/03-northstar-hero.png)

*The marketing site: interchange-plus pitch, savings calculator, pricing, features, API section, and a quote form that opens the visitor's email app.*

### What it is
A fictional payments company. The site sells **interchange-plus pricing: 0.25% + $0.10** on top of interchange, with no statement fee, no PCI penalty fee, and no early-termination fee on standard accounts. The calculator assumes 1.80% interchange plus that markup. The marketing page includes an API/endpoint section and a validated quote form.

`merchant-app.html` is a separate interactive prototype: statement review, test payments, ledger, funding/status steps, concierge chat, account preferences, and an endpoint table covering payments, refunds, disputes, transfers, and webhooks. Demo data only; no card numbers are collected or stored.

### How it is built

| File | What it does |
|---|---|
| `index.html` | Marketing page: hero, calculators, pricing, features, API/code tabs, endpoint table, FAQ, quote form, dialogs. |
| `site.css` | Marketing styles. |
| `site.js` | Calculators, quote validation and `mailto:` building, code tabs, mobile menu, dialogs, year. |
| `hero.webp` | Hero image. |
| `merchant-app.html` | Merchant app shell. |
| `app.css` | Merchant app styles. |
| `app.js` | Merchant app state/screens: statement, payments, concierge, account, test payments, ledger, disputes. |

### How to create it
1. Create a public repo named `northstar-payments`.
2. Add the seven files at the root — the marketing page and its assets, plus the merchant app and its assets. Root-level files are what make both URLs work.
3. Run locally: `py -m http.server 8000`, then open `http://localhost:8000/` and `http://localhost:8000/merchant-app.html`.
4. Deploy: **Settings → Pages → master / (root) → Save**.
5. Test both journeys: change the calculator inputs; submit the quote form; in the merchant app, switch tabs and create a test payment.
6. Verify the hero image loads and there are no console errors.

### Customize
Open `site.js` and change the constants at the top: `INTERCHANGE = 0.018`, `MARKUP_RATE = 0.0025`, `FIXED_FEE = 0.10`, and `CONTACT_EMAIL`. These drive both calculators and the quote email. Update the matching copy in `index.html` so the page and math stay in sync. Merchant demo data lives in `app.js`.

![NorthStar pricing section](assets/04-northstar-pricing.png)

*The pricing/estimate section. The math is in `site.js`.*

![NorthStar merchant app](assets/05-northstar-merchant.png)

*The merchant app: a separate route, same repo, demo data only.*

---

## 03 · Ironwood — AI & Cloud Consulting

**Live:** https://henrimety.github.io/ironwood/ · **Repo:** `henrimety/ironwood` (`main`)

![Ironwood homepage](assets/06-ironwood-hero.png)

*The Ironwood practice site: positioning, services, diagnostic, cost calculator, team, FAQ, chat assistant, and contact form.*

### What it is
An independent AI and cloud consulting practice for mid-market companies. The page covers where AI and cloud actually pay, the working process, a **scored diagnostic** (answers produce a score out of 100 and a band with dimension breakdowns), a **cost calculator** (idle/region/headroom scenarios), a team page (Adebowale Olofintuyi, Jerry Emetulu, Doyin Oke), an FAQ, a chat assistant, and a contact form that opens a pre-filled email.

### How it is built

| File | What it does |
|---|---|
| `index.html` | Full page: header, services, diagnostic, calculator, team, FAQ, contact, chat. |
| `styles.css` | Visual design, layout, responsive rules, animations. |
| `app.js` | Diagnostic scoring, cost calculations, service/team data, chat assistant, contact form, mobile menu, scroll effects. |
| `preview.html` | Standalone self-contained preview (inline CSS/JS). Useful for sharing one file; not linked from the live site. |

### How to create it
1. Create a public repo named `ironwood`.
2. Add `index.html`, `styles.css`, and `app.js` at the root. The page loads the CSS/JS relatively, so names and locations must match.
3. Run locally by opening `index.html`, or `py -m http.server 8000`.
4. Deploy: **Settings → Pages → main / (root) → Save**.
5. Exercise the interactive parts: run the diagnostic to the end and check the score/band; move the cost sliders; open the chat and send a message; submit the contact form and confirm the email opens.
6. Decide about `preview.html`: commit it if it is current, or remove it if it is a scratch export so the repo matches what is deployed.

> **Working-tree note:** as of this guide, `styles.css` has 2 uncommitted lines and `preview.html` is untracked. Commit them deliberately if they are intended; otherwise restore/remove them before pushing.

### Customize
Team names/bios are in `index.html`; service definitions and diagnostic questions are in `app.js`; the contact email appears in the `mailto:` links in `app.js`; styling is in `styles.css`. Keep the element IDs the JavaScript queries (diagnostic form, contact fields) if you restructure the HTML.

![Ironwood services section](assets/07-ironwood-services.png)

*The services section. The diagnostic and calculator are the interactive parts that make it more than a brochure.*

---

## 04 · Clearpath — Tax Filing Prototype

**Live:** https://henrimety.github.io/tax-services-app/ · **Repo:** `henrimety/tax-services-app` (`master`)

![Clearpath homepage](assets/08-clearpath-hero.png)

*Clearpath: a plain-language 2025 federal tax-filing UX prototype covering dependents, business income, interest, deductions, and credits.*

### What it is
A single-file tax-filing prototype. It includes a W-2 builder (Box 1 and Box 2 up front; Boxes 3–20 expandable, including Social Security/Medicare withholding and state/local boxes), Schedule C with an editable expense list, other income, standard vs. itemized deductions (SALT capped at $10,000), the Child Tax Credit ($2,200 per qualifying child under 17), a simplified self-employment tax estimate (15.3% on 92.35% of net profit, half above the line), a review screen, results, print/PDF, and a clearly labelled simulated e-file.

**Limits:** 2025 federal brackets, standard deduction, Child Tax Credit, and a simplified SE estimate only. No state tax, credit phaseouts, other credits, business-loss limits, IRS transmission, data collection, or storage. **Not tax advice.**

### How it is built
- `index.html` — the entire app: questions, inputs, calculations, review, results, print/PDF, simulated e-file.
- `README.md` — features, run instructions, scope/limitations.

### How to create it
1. Create a public repo named `tax-services-app`.
2. Add `index.html` and `README.md`.
3. Run locally by opening `index.html`, or `py -m http.server 8000`.
4. Deploy: **Settings → Pages → master / (root) → Save**.
5. Walk a sample return: a simple W-2-only case, then add a Schedule C loss or a child and compare the estimate. Test print/PDF and the simulated e-file.
6. Check the math manually for one case against the 2025 brackets and standard deduction; re-check after changing any tax constant.

### Customize
Search `index.html` for `2025`, `bracket`, `standardDeduction`, and `childCredit` to find the tax constants. Change a value, save, refresh. Keep the README's limitations section accurate if you add features.

![Clearpath income section](assets/09-clearpath-income.png)

*The income and deduction flows. The app expands progressively so the visitor only sees relevant questions.*

---

## 05 · Grounded Docs — RAG Assistant

**Local:** http://127.0.0.1:8000 · **Dashboard:** http://127.0.0.1:8000/dashboard · **Repo:** `henrimety/rag-qa-lab` (`main`)

![Grounded Docs answering with citations](assets/10-rag-hero.png)

*Grounded Docs: an extractive answer with five cited passages. The dashboard adds the corpus browser, retrieval score probe, and evaluation report.*

### What it is

A small retrieval-augmented generation service over a fictional Kestrel Freight engineering corpus. It ingests Markdown and text, splits it into section-aware chunks, embeds the chunks with MiniLM, builds a BM25 index, fuses dense and lexical ranks with RRF, and answers only from the retrieved passages. The default offline mode returns verbatim excerpts with source chips and scores; an optional OpenAI-compatible key adds synthesized answers.

The bundled corpus has 8 documents and 42 chunks. The 13-question eval has 10 answerable and 3 unanswerable cases, including abstention. The current suite has 22 passing tests and a 13/13 eval: recall@5 1.00, MRR 1.00, answer-point coverage 1.00, and answer accuracy 1.00. Those are curated smoke results, not a general benchmark.

### How it is built

- `app/main.py` — FastAPI routes, the assistant and dashboard pages, `/api/ask`, `/api/search`, `/api/documents`, `/api/chunks`, `/api/eval`, and `/api/reindex`.
- `app/text.py` — Markdown-aware chunking, tokenization, and the BM25 index.
- `app/embeddings.py` — Fastembed/ONNX MiniLM embeddings with L2-normalized vectors.
- `app/index.py` — persistent chunk/embedding index, dense search, BM25, and RRF fusion.
- `app/generate.py` — extractive fallback and optional LLM generation with abstention.
- `static/index.html`, `styles.css`, `app.js` — the chat UI.
- `static/dashboard.html`, `dashboard.css`, `dashboard.js` — the dashboard.
- `eval/questions.json` — thirteen eval cases with expected sources and answer points.
- `eval_runner.py` — evaluation harness and CLI.

### How to create it

1. Create a public repo named `rag-qa-lab`.
2. Add the Python app, corpus, eval set, tests, and static UI. The dashboard is served by the same FastAPI app; it is not a separate project.
3. Install and run locally: `uv venv`, install `requirements.txt`, then start `uvicorn app.main:app --host 127.0.0.1 --port 8000`. The first start downloads MiniLM and builds the index.
4. Open the assistant at `/` and the dashboard at `/dashboard`. Use **Rebuild index** after changing `docs/`.
5. Verify: run `python eval_runner.py` (13/13) and `python -m pytest -q` (22 passing). In the dashboard, check 8 documents/42 chunks, a retrieval result with scores, and a 13-row eval table.
6. Optional LLM synthesis: set `RAG_LLM_API_KEY` and restart; the default remains extractive and local.

**Deployment note:** GitHub Pages hosts static files, so it cannot run this Python service. Run it locally or on a host that can start a process and keep the index (or rebuild it on startup). The dashboard is served by the same FastAPI app.

### Customize

Add `.md` or `.txt` files under `docs/` and rebuild. Add eval cases in `eval/questions.json` with `expected_sources` and `answer_points`; include unanswerable cases. Tune `RAG_CHUNK_CHARS`, `RAG_CHUNK_OVERLAP`, `RAG_TOP_K`, and `RAG_CANDIDATE_K`. The dashboard and API are the fastest way to see the effect of a change.

---

## 06 · Agent City — A City of Builds

**Live:** https://henrimety.github.io/agent-city/ · **Repo:** `henrimety/agent-city` (`main`)

![Agent City](assets/11-agent-city-hero.png)

*Agent City: a 3D city of eleven project buildings, a backdrop of city blocks, a plaza, park, market, transit stop, and traffic. Each file is a color-coded car parked in front of its building.*

### What it is
A single-file Three.js prototype that turns a list of projects into a small working city. Eleven project buildings stand in a row, with a backdrop of twelve city blocks behind them; Union Plaza, Riverside Park, Market Row, and a transit stop fill the foreground. Every project file is a car with a name tag, painted in its building's color and parked in its own spot. A separate traffic mix of sedans, vans, a truck, and a bus runs along the street.

The scene runs a day/night cycle with streetlights, window lights, headlights, and taillights. It includes shadows, canvas-generated signs, and procedural buildings rather than external models. Drag the canvas to look around and scroll to zoom. It is a visual prototype of a portfolio, not a simulation of a real city or traffic system.

### How it is built
- `agent-city.html` — the whole app: HTML, CSS, vanilla JavaScript, and a vendored three.min.js (three@0.128 UMD).
- `README.md` — run notes and the build inventory.
- `three.min.js` — the Three.js runtime, pinned locally so the page works from `file://` without a network call.

The buildings use a shared material set, glass fronts, window grids, awnings, doors, balconies, roof tanks/vents/antennas, and canvas-generated name signs. The file cars are simple models with glass, wheels, headlights, and taillights; the traffic adds vans and a truck. Places include a fountain, benches, planters, trees, a pond, market stalls, bus shelters, a crosswalk, and a stop sign. The camera is a custom spherical orbit with drag and wheel zoom.

### How to create it
1. Create a public repo named `agent-city`.
2. Add `agent-city.html`, `README.md`, and `three.min.js` at the root.
3. Open `agent-city.html` directly, or run `python3 -m http.server 8000` and open `http://localhost:8000/`.
4. Verify: 11 project buildings, 12 backdrop blocks, 34 file cars parked, 0 color mismatches, 11 traffic vehicles plus a bus, and 4 places; check that drag, scroll-zoom, and building clicks work.
5. Deploy: **Settings → Pages → main / (root) → Save**.

**Deployment note:** GitHub Pages serves the static single file; there is no backend. The scene and traffic run entirely in the browser.

### Customize
Search `PROJECTS` for building names, colors, districts, files, and tasks; the `heights` array controls the project-row heights. `PLACES` controls the four place cards. `trafficColors` and `trafficZ` control the traffic mix. `camState` holds the orbit target, radius, and angles. Keep the counts in this guide and the README in sync with the data.

---

## Hermes Agent — install, run, and connect an external endpoint

Hermes Agent is Nous Research's open-source agent. It runs in a terminal, as a desktop app, or on messaging surfaces, and works with many LLM providers — including any OpenAI-compatible endpoint.

### 1. Install

| Platform | Easiest path | Command / note |
|---|---|---|
| **Windows 11 22H2+** | Microsoft Store, or the signed MSIX/`.appinstaller` bundle | Open and install. For a source/CLI install, run PowerShell: `iex (irm https://hermesagent.com/install.ps1)` |
| **macOS 13+ (Apple Silicon)** | DMG from hermesagent.com | Open the DMG and move `Hermes Agent.app` to Applications. |
| **Linux** | AppImage, or the source script | Make the AppImage executable and run it; or `curl -fsSL https://hermesagent.com/install.sh | bash` |
| **Any / source** | Git source install | Needs Git, curl, tar, and SHA-256 utilities. The script bootstraps Python/Node through its package manager. |

**Windows install layout:** source code in `%LOCALAPPDATA%\hermes\hermes-agent\`, launcher in `%LOCALAPPDATA%\hermes\bin\`, data (config, sessions, secrets) in `%LOCALAPPDATA%\hermes\`. A desktop bundle keeps its own data directory. If `hermes` is not found, reopen the terminal and check the launcher directory is on `PATH`.

### 2. Run

```bash
hermes                 # interactive chat
hermes desktop         # native desktop app (alias: hermes gui)
hermes setup           # guided first-run setup
hermes model           # choose provider and model
hermes doctor          # health/connectivity check
hermes chat -q "..."   # single non-interactive query
hermes --help          # full command list
```

Use `hermes setup --portal` for the one-command Nous Portal path (OAuth + provider + Tool Gateway). After install, reopen the shell so the launcher is on `PATH`.

### 3. Connect an external endpoint

There are two common meanings. Use **A** for an external LLM API; use **B** if you want the desktop app to use a Hermes gateway running on another machine.

#### A. Point Hermes at an external model endpoint (OpenAI-compatible)

The safest path is the wizard: run `hermes model`, choose **Custom Endpoint** (or the matching provider), then enter the base URL, API key, and model ID. The wizard writes the correct config.

If you edit `config.yaml` directly, the shape is a `providers` entry plus a default model:

```yaml
providers:
  my-endpoint:
    api: https://your-endpoint.example.com/v1
    key_env: MY_ENDPOINT_API_KEY
    transport: chat_completions

model:
  default: your-model-id
  provider: my-endpoint
```

- Put the key in `%USERPROFILE%\.hermes\.env` as `MY_ENDPOINT_API_KEY=your-key`, or use `hermes config set MY_ENDPOINT_API_KEY your-key`. Never commit the key or inline it in `config.yaml`.
- For a **keyless local server** such as Ollama, omit the key and use `api: http://localhost:11434/v1`.
- Some services use the Anthropic-compatible path instead; the docs call this out as a different `transport`.
- Test with `hermes doctor`, then `hermes chat -q "hello"`. A 401 means the key is wrong/missing; a 404 on the model often means the base URL needs the correct `/v1` path or the model ID is different.

#### B. Connect the desktop app to a remote Hermes gateway

If Hermes is already running on another machine and you want the desktop app to use it as the backend: **Settings → Machines → Add connection → Remote gateway**, enter the remote URL and session token, and save/reconnect. On a single-gateway setup you can also point a profile at its own backend from the profile rail (**Connect to a remote host…**). Non-interactive/CI use can set `HERMES_DESKTOP_REMOTE_URL` and `HERMES_DESKTOP_REMOTE_TOKEN`.

> **Security:** Hermes runs commands and can read/write files on the machine it runs on. Use a dedicated profile for untrusted work, keep secrets in `.env`, and review approval prompts. Do not paste API keys into chat or commit them.

---

## GitBook — create the site and update it

The book is already configured: `book.json` sets the title/author/description, `SUMMARY.md` is the table of contents, and `README.md` is the home page. One-time setup:

1. **Sign in.** Open <https://app.gitbook.com/join> and choose **Continue with GitHub** (fastest — `henrimety` is already your GitHub account) or create an account with an email you can verify.
2. **Create the book.** In the workspace click **New book** → **Import from GitHub** (or **Create from GitHub**). Authorize GitBook to read your repositories, then select `henrimety/portfolio-docs`.
3. **Point it at the right root.** Use branch `main` and the repo root `/` as the documentation root. GitBook should detect `README.md` as the home page and `SUMMARY.md` as the TOC. If it asks for a book name, use `how-to-build-all-five-projects`.
4. **Publish.** Click **Publish** / **Sync**. The site will be at `https://<your-workspace>.gitbook.io/how-to-build-all-five-projects` (or `https://henrimety.gitbook.io/...` for a personal workspace). Add the five live links plus the Grounded Docs repo and local dashboard URL to the home page.
5. **Update later.** Edit the Markdown in the repo, commit and push:

   ```bash
   cd portfolio-docs
   git add -A
   git commit -m "Update docs"
   git push
   ```

   Then open GitBook → **Sync** (or wait for the automatic sync) and **Publish**. Images in `assets/` use relative paths, so they travel with the book.

---

## Troubleshooting

| Problem | What to try |
|---|---|
| Blank white page | Open DevTools → Console for the error; check the file path and that you opened the right `index.html`. |
| Page unstyled | Confirm the CSS file exists at the referenced path and the filename case matches; hard-refresh. |
| Map blank (Matriot) | You need internet for OpenStreetMap tiles and the Leaflet CDN; check console errors. |
| Weather blank (Matriot) | Check the coordinates and network access to Open-Meteo. |
| Quote form does nothing (NorthStar) | Ensure `site.js` loads and a mail app is the default; the form builds a `mailto:` link. |
| Contact form does nothing (Ironwood) | It intentionally opens a pre-filled email; check the default mail client. |
| Pages 404 after push | Wait a minute for the build; confirm the default branch and root folder; check the Pages deployment status. |
| Dashboard 404 or stale data | Confirm the RAG server is running and you opened `/dashboard`; click **Rebuild index** if `docs/` changed. |
| Retrieval looks unrelated | Check the query and the k/candidate-k values; inspect the corpus and add eval cases for the missing answer. |
| Changes not visible | Hard-refresh, or confirm you pushed to the branch Pages builds from. |
| Hermes: command not found | Reopen the terminal, check the launcher directory on `PATH`, run `hermes doctor`. |
| Hermes: API key not set | Run `hermes model`, or set the key environment variable in `.env`. |
| Hermes: 404/401 from endpoint | Check the base URL (including `/v1`), the key, and the exact model ID. |

**Backup habit:** keep the repos as the source of truth. Before large changes, commit or tag a version; optionally ZIP the folder. The live site is a build of the repo, not the other way around.

---

*Guide last updated December 2026. Screenshots are live captures of the deployed apps.*
