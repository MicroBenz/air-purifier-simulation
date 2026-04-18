# Air Purifier Placement Simulator

An interactive, physics-based web simulator that helps you find the optimal placement for an air purifier in your room. Visualizes airflow patterns, PM 2.5 dust particle behavior, and real-time AQI using an HTML5 Canvas particle system — no build step, no dependencies.

> UI and guidance text is in Thai (ภาษาไทย).

## Table of Contents

- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [Live Demo](#live-demo)
- [Getting Started](#getting-started)
- [Architecture](#architecture)
- [Simulation Details](#simulation-details)
- [Deployment](#deployment)
- [Troubleshooting](#troubleshooting)

---

## Key Features

- Real-time particle simulation of airflow and PM 2.5 dust using Canvas + `requestAnimationFrame`
- Drag-and-drop AC unit, air purifier, and bed to any position in the room
- Four air purifier models (Compact → Elite) with different CADR ratings and capture radii
- Adjustable room dimensions and air speed
- "Release PM 2.5" button to inject 150 dust particles instantly and watch purification
- Color-coded AQI (Air Quality Index) display updated in real time
- Educational placement guide with best-practice tips
- Responsive layout — works on mobile and desktop
- Automatic live deployment via GitHub Actions → Firebase Hosting

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Rendering** | HTML5 Canvas API |
| **Language** | Vanilla JavaScript (ES6+) |
| **Styling** | Tailwind CSS (CDN) |
| **Hosting** | Firebase Hosting |
| **CI/CD** | GitHub Actions |

No `npm install`, no bundler, no framework — open the HTML file and it works.

---

## Live Demo

The project is deployed automatically on every push to `main`:

- **Live URL:** `https://air-purifier-simulation.web.app`
- **Preview URLs:** Created automatically for every pull request

---

## Getting Started

### Prerequisites

- A modern browser (Chrome, Firefox, Safari, Edge) with HTML5 Canvas support
- Any HTTP server for local development (Python, VS Code Live Server, or Firebase CLI)

### 1. Clone the Repository

```bash
git clone https://github.com/tananan/air-purifier-simulation.git
cd air-purifier-simulation
```

### 2. Run Locally

The project is a single static HTML file with no build step. Pick any option:

**Option A — Python (no install needed)**

```bash
python3 -m http.server 8000 --directory public
```

Open [http://localhost:8000](http://localhost:8000).

**Option B — Firebase CLI (matches production environment)**

```bash
npm install -g firebase-tools
firebase login
firebase emulators:start --only hosting
```

Open [http://localhost:5000](http://localhost:5000).

**Option C — VS Code Live Server**

Open `public/index.html`, right-click → *Open with Live Server*.

---

## Architecture

### Directory Structure

```
air-purifier-simulation/
├── public/
│   └── index.html              # Entire application — HTML, CSS classes, and JS
├── .github/
│   └── workflows/
│       ├── firebase-hosting-merge.yml          # Deploy to live on push to main
│       └── firebase-hosting-pull-request.yml   # Preview URL on pull requests
├── firebase.json               # Firebase hosting config (serves public/, SPA rewrites)
├── .firebaserc                 # Firebase project alias
├── skills/                     # Claude Code Firebase skills (dev tooling only)
├── skills-lock.json
└── .gitignore
```

Everything lives in `public/index.html`. There is no separate CSS file, no JavaScript modules, and no build output directory.

### Request Lifecycle

```
Browser → Firebase CDN → public/index.html
                              ↓
                         Tailwind CSS (CDN)
                              ↓
                    Canvas particle simulation
                    (pure JS, runs in browser)
```

All routes rewrite to `/index.html` (configured in `firebase.json`).

---

## Simulation Details

### Particle Systems

Two independent particle systems run simultaneously inside a `requestAnimationFrame` loop:

| System | Count | Purpose |
|---|---|---|
| **Airflow (Flow)** | 120 particles | Visualizes how air circulates from the AC and is drawn into the purifier |
| **Dust (PM 2.5)** | Varies | Represents airborne particulates; removed when captured by the purifier |

### Physics Model

**Airflow particles** (`Flow` class):
- Spawn near the AC unit and drift outward
- Attracted toward the purifier with a force proportional to `model.power / distance²`
- Slow down near the bed (obstacle friction)
- Velocity decays by `0.94×` each frame

**Dust particles** (`Dust` class):
- Random initial positions across the room
- Drift slowly with minor random walk
- Pulled toward the purifier once within its capture radius
- Removed (purified) when they reach the purifier center
- Bounce off room boundary walls

**AQI calculation:**

```js
aqi = Math.floor(dust.length / 1.2)
```

Color thresholds:

| AQI Range | Color | Label |
|---|---|---|
| 0–50 | Green | ดี (Good) |
| 51–100 | Yellow | ปานกลาง (Moderate) |
| 101–150 | Orange | ไม่ดีสำหรับกลุ่มเสี่ยง |
| 151+ | Red | ไม่ดี (Unhealthy) |

### Air Purifier Models

| Model | CADR (m³/h) | Capture Radius | Canvas Size |
|---|---|---|---|
| Compact | 230 | 2.8 units | 30 px |
| Standard | 360 | 4.8 units | 42 px |
| Pro | 500 | 6.5 units | 55 px |
| Elite | 600+ | 8.5 units | 68 px |

CADR and radius values are inspired by Xiaomi air purifier specifications.

### Rendering Pipeline (per frame)

1. Clear canvas
2. Draw room boundary rectangle
3. Draw purifier coverage radius as a radial gradient
4. Update and draw airflow particles
5. Update and draw dust particles
6. Draw interactive objects: AC unit, air purifier, bed (with labels)
7. Recalculate and update AQI badge

### Room Scaling

```
scale = min(canvasWidth / roomWidth, canvasHeight / roomHeight, 60)  // max 60 px/m
```

The canvas auto-scales to fit any room dimensions the user sets.

---

## Deployment

### How It Works

Deployment is fully automated via GitHub Actions. No manual steps are needed after initial project setup.

| Event | Action |
|---|---|
| Push to `main` | Deploy to live Firebase Hosting channel |
| Pull request opened | Deploy to a temporary preview URL |
| Pull request closed | Preview channel is automatically deleted |

### Workflow Files

**`firebase-hosting-merge.yml`** — runs on `push` to `main`:

```
Checkout code
    ↓
FirebaseExtended/action-hosting-deploy@v0
    ↓
Uploads public/ → Firebase CDN
    ↓
Live at https://air-purifier-simulation.web.app
```

**`firebase-hosting-pull-request.yml`** — runs on `pull_request`:

```
Checkout code
    ↓
FirebaseExtended/action-hosting-deploy@v0 (channelId: pr-<number>)
    ↓
Preview URL posted as PR comment
```

### Required GitHub Secrets

| Secret | Description |
|---|---|
| `FIREBASE_SERVICE_ACCOUNT_AIR_PURIFIER_SIMULATION` | Firebase service account JSON key with Hosting Admin role |
| `GITHUB_TOKEN` | Provided automatically by GitHub Actions |

To regenerate the service account key:

```bash
# In the Firebase Console → Project Settings → Service Accounts
# Or via gcloud:
gcloud iam service-accounts keys create key.json \
  --iam-account firebase-adminsdk-xxxxx@air-purifier-simulation.iam.gserviceaccount.com
```

Paste the JSON content as the `FIREBASE_SERVICE_ACCOUNT_AIR_PURIFIER_SIMULATION` secret value.

### Manual Deployment

If you need to deploy manually without GitHub Actions:

```bash
npm install -g firebase-tools
firebase login
firebase deploy --only hosting
```

### Firebase Configuration

**`firebase.json`:**

```json
{
  "hosting": {
    "public": "public",
    "ignore": ["firebase.json", "**/.*", "**/node_modules/**"],
    "rewrites": [{ "source": "**", "destination": "/index.html" }]
  }
}
```

- Serves everything from the `public/` directory
- Single-page app rewrite catches all routes and serves `index.html`
- Config files and dotfiles are excluded from deployment

---

## Troubleshooting

### Canvas is blank / simulation doesn't start

- Open browser DevTools → Console tab and check for JavaScript errors
- Ensure you're serving the file over HTTP (not opening `file://` directly) — some browsers restrict Canvas when loaded from the filesystem
- Try a different browser; ES6 class syntax requires a modern browser

### Firebase deploy fails in GitHub Actions

1. Check that the `FIREBASE_SERVICE_ACCOUNT_AIR_PURIFIER_SIMULATION` secret is set in **Settings → Secrets → Actions**
2. Ensure the service account has the **Firebase Hosting Admin** IAM role
3. Verify `.firebaserc` points to the correct project ID (`air-purifier-simulation`)

### Preview URL not posted on pull request

- Confirm `GITHUB_TOKEN` has write permissions for pull requests in the workflow settings
- Check the **Actions** tab for the workflow run and expand the deploy step for the full Firebase output

### Simulation runs slowly on mobile

- Reduce the number of airflow particles or dust particles (edit the `FLOW_COUNT` and initial dust count constants in `index.html`)
- The simulation runs at full `requestAnimationFrame` rate (~60 fps); there is no built-in frame cap

---

## License

MIT © 2026 Tananan Tangthanachaikul
