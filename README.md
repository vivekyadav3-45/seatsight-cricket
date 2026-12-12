# 🏏 SeatSight Cricket

### Know Your Seat Before You Buy.

**SeatSight Cricket** is an India-focused cricket stadium seat visualization platform designed to help fans explore stadiums, select seating locations, preview spectator views and compare seats before attending a match.

The project combines interactive 3D stadium visualization, seat selection, image galleries and a seat-view verification workflow.

> Currently in development. Wankhede Stadium is the first approximate 3D pilot. Seat-level views are simulations unless explicitly supported by verified real-world imagery.

---

## ✨ Project Overview

Choosing a cricket stadium seat can be difficult. Spectators often don't know what the pitch, boundary or scoreboard will look like from their selected location.

SeatSight Cricket aims to solve this problem through an interactive stadium exploration experience.

Users can explore stadium information, navigate seating locations, preview simulated views and compare different seats.

### Core Features

- 🏟️ **Stadium Explorer** — Browse and search Indian cricket venues.
- 🎮 **3D Stadium Visualization** — Explore a procedural 3D stadium environment.
- 💺 **Seat Selection** — Navigate through stands, levels, blocks, rows and seats.
- 👁️ **Seat View Preview** — Experience a simulated spectator perspective.
- 🔄 **Seat Comparison** — Compare two selected seating locations.
- 📸 **Photo Gallery** — Upload and explore seat-view photographs locally.
- 🌐 **360° Viewer** — Explore panoramic stadium imagery.
- ✅ **Verification Workflow** — Distinguish verified imagery from simulated views.
- 📱 **Responsive UI** — Designed for desktop and mobile screens.
- ⚙️ **Graphics Settings** — Switch between Low, Medium and High rendering quality.

---

## 🎨 Design Philosophy

SeatSight uses a premium sports-tech visual identity.

Design characteristics:

- Graphite and charcoal backgrounds.
- Electric lime highlights.
- Warm ivory sections.
- Editorial typography.
- Cinematic stadium imagery.
- Minimal interface elements.
- Responsive layouts.
- Immersive 3D viewing experience.

The goal is to create an intuitive interface that feels like a professional sports technology product.

---

## 🖥️ Technology Stack

| Technology | Purpose |
|---|---|
| React 19 | Frontend application |
| TypeScript | Type safety |
| Vite | Development and build tooling |
| Tailwind CSS 4 | Styling |
| Three.js | 3D graphics |
| React Three Fiber | React-based 3D rendering |
| Drei | 3D helpers and controls |
| React Router | Application navigation |
| Lucide React | Icons |
| Supabase | Planned database and storage integration |

---

## 🏟️ Stadium Coverage

The current registry contains 89 listed Indian cricket venues.

| Capability | Current status |
|---|---|
| Stadium registry | 89 venues |
| Individual 3D models | 1 approximate model |
| Pilot stadium | Wankhede Stadium, Mumbai |
| Other stadium models | Not yet available |
| Verified seat photographs | Not yet available |
| Real-world seat-level calibration | Not yet implemented |

The venue registry is not yet exhaustive. Additional domestic and women's cricket venues need research and verification.

---

## 🎮 3D Stadium Experience

The first 3D pilot focuses on Wankhede Stadium, Mumbai.

Current visualization features:

- Procedural stadium geometry.
- Multiple seating tiers.
- Instanced spectator seats.
- Cricket ground and pitch.
- Stadium roof structures.
- Scoreboards.
- Floodlights.
- Seat-specific camera positioning.
- Camera zoom and navigation.
- Rendering quality controls.
- Fullscreen viewing.
- Seat comparison.

**Important:** The current model is approximate. Stand positions, seat spacing, dimensions, roof supports and other architectural details are not fully verified.

---

## 📸 Seat View Verification

SeatSight distinguishes different types of viewing information.

| Status | Meaning |
|---|---|
| Verified Real View | Real photograph reviewed and verified |
| Verified 360° View | Reviewed panoramic photograph |
| Estimated 3D View | Geometric seat-view estimate |
| Simulated View | Generated using the 3D environment |
| No View Available | No preview available |

The current image workflow operates locally in the browser.

A shared cloud-based verification system is planned but not yet connected.

---

## 🗂️ Project Structure

```text
seatsight-cricket/
│
├── public/
│   ├── data/
│   │   ├── stadiums/
│   │   ├── views/
│   │   └── venues.csv
│   └── _redirects
│
├── src/
│   ├── components/
│   │   ├── Layout.tsx
│   │   ├── SeatPanel.tsx
│   │   ├── SeatMedia.tsx
│   │   ├── MediaView.tsx
│   │   └── Review.tsx
│   │
│   ├── data/
│   │   ├── registry.ts
│   │   ├── views.ts
│   │   ├── media.ts
│   │   ├── image.ts
│   │   └── compare.ts
│   │
│   ├── pages/
│   │   ├── Landing.tsx
│   │   ├── Stadiums.tsx
│   │   ├── StadiumDetail.tsx
│   │   ├── Seats.tsx
│   │   ├── SeatView.tsx
│   │   ├── Compare.tsx
│   │   ├── Admin.tsx
│   │   └── About.tsx
│   │
│   ├── three/
│   │   ├── StadiumScene.tsx
│   │   ├── Pano.tsx
│   │   ├── geometry.ts
│   │   ├── seats.ts
│   │   └── textures.ts
│   │
│   ├── types/
│   ├── App.tsx
│   ├── main.tsx
│   └── index.css
│
├── scripts/
│   ├── check-data.mjs
│   └── test-views.mjs
│
├── supabase/
│   └── schema.sql
│
├── docs/
│   ├── PHASE_A.md
│   └── DATA_PIPELINE.md
│
├── .env.example
├── .gitignore
├── index.html
├── package.json
├── netlify.toml
├── vercel.json
├── TESTING.md
└── README.md
```

---

## ⚙️ Installation and Setup

### Prerequisites

- Node.js 22 or newer.
- npm.
- Git.
- A modern web browser.

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/seatsight-cricket.git
```

### 2. Navigate to the project

```bash
cd seatsight-cricket
```

### 3. Install dependencies

```bash
npm install
```

### 4. Run data validation and tests

```bash
npm run check
```

### 5. Start the development server

```bash
npm run dev
```

Open:

```text
http://localhost:5173
```

### 6. Create a production build

```bash
npm run build
```

### 7. Preview the production build

```bash
npm run preview
```

---

## 🧪 Testing

The project includes automated checks for venue and seat-view data.

Run:

```bash
npm run check
```

Build:

```bash
npm run build
```

The December 12, 2026 testing report records:

- Data validation passed.
- TypeScript and production build passed.
- Nine routes tested at desktop and mobile viewport widths.
- Seat comparison tested.
- 360° upload and viewing workflow tested.
- Basic rendering and navigation checks passed.

### Known Testing Limitations

- Real mobile device testing is incomplete.
- Safari and Firefox testing is incomplete.
- Intel integrated GPU performance requires further testing.
- Cloud deployment has not been verified.
- Supabase integration has not been implemented.
- Some image-upload failure scenarios remain untested.

See [TESTING.md](TESTING.md) for details.

---

## 🔐 Environment Configuration

An `.env.example` file is included.

The current application does not require Supabase credentials to run locally.

Supabase integration is planned.

Never expose private API keys, database passwords or service-role credentials in frontend environment variables or public repositories.

---

## 🚀 Deployment

The project includes deployment configuration for:

### Netlify
1. Connect your GitHub repository.
2. Select the Vite build configuration.
3. Set the build command:

```bash
npm run build
```

4. Set the publish directory:

```text
dist
```

### Vercel

1. Import the GitHub repository.
2. Select Vite as the framework.
3. Set the build command to `npm run build`.
4. Set the output directory to `dist`.
5. Deploy.

Deployment has not yet been completed or verified.

---

## 🛣️ Development Roadmap

- [x] Initial React and Vite application.
- [x] Premium visual design foundation.
- [x] Indian cricket stadium registry.
- [x] Reusable procedural 3D engine.
- [x] Wankhede 3D pilot model.
- [x] Interactive seat selection.
- [x] Simulated seat-view experience.
- [x] Seat comparison.
- [x] Local photo and 360° viewer.
- [x] Basic image review workflow.
- [ ] Accurate architectural models for additional stadiums.
- [ ] Verified real-world seat photographs.
- [ ] Verified seat-level camera calibration.
- [ ] Secure admin authentication.
- [ ] Shared Supabase storage and database integration.
- [ ] Community photo submission and moderation.
- [ ] Advanced seat visibility analysis.
- [ ] Production deployment.
- [ ] Ticketing platform integrations.

---

## ⚠️ Current Limitations

SeatSight Cricket is an early-stage prototype.

- Only Wankhede currently has an individual 3D model.
- The Wankhede model is approximate.
- Most stadiums do not have individual seating layouts.
- Seat numbers and availability are demonstration data.
- Real seat-level photographs are not yet included.
- Uploaded images are stored locally in the browser workflow.
- Admin functionality is not yet protected by authentication.
- Supabase is not connected.
- Real ticket-booking functionality is not implemented.

Do not use simulated views or estimated measurements as a substitute for verified ticket information.

---

## 🎯 Long-Term Vision

The long-term vision is to build a comprehensive cricket stadium seat-view platform for India.

A cricket fan should eventually be able to:

1. Select any supported cricket stadium.
2. Explore the stadium in 3D.
3. Select a stand, block, row and seat.
4. Preview a verified real photograph or 360° view.
5. Understand pitch and scoreboard visibility.
6. Compare multiple seating locations.
7. Make a more informed ticket-purchasing decision.

**The goal is simple: Let cricket fans experience their seat before they reach the stadium.**

---

## 👨‍💻 Author

**Vivek Yadav**

Developer | Data & Technology Enthusiast

- GitHub: https://github.com/vivekyadav3-45
- LinkedIn: https://www.linkedin.com/in/vivek-yadav-907897241/

---

## 📄 License

No open-source license has been selected yet. All rights reserved by the project author unless a license is added to this repository.

---

⭐ If you find this project interesting, consider starring the repository and following its development.
