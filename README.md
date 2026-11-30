# BodyHunter — Cold Case Geospatial Intelligence Dashboard

[![Next.js](https://img.shields.io/badge/Next.js-16.3-black?logo=next.js)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue?logo=typescript)](https://www.typescriptlang.org/)
[![Leaflet](https://img.shields.io/badge/Leaflet-1.9-green?logo=leaflet)](https://leafletjs.com/)
[![Tailwind CSS](https://img.shields.io/badge/TailwindCSS-v4-38bdf8?logo=tailwindcss)](https://tailwindcss.com/)

**BodyHunter** is an advanced open-source geospatial and forensic profiling platform designed to model, simulate, and analyze search spaces in unsolved cold cases. 

The primary baseline implementation centers on the **Marta del Castillo** case (Seville, 2009), analyzing judicial statements, telecommunication logs, transport windows, and spatial probability distributions.

---

## 🚀 Key Modules & Implemented Features

### 1. Geographic Profiling Engine (Rossmo Model)
* **Mathematical Decay Formulation**: Implements Kim Rossmo’s geographic profiling algorithm combining buffer comfort zones ($B$) with distance-decay penalty exponents ($g$).
* **Forensic Heatmaps**: Generates dynamic probability grids identifying the highest-likelihood disposal zones based on suspect anchors (crime scenes, residences, habitual leisure spots).
* **Sensitivity Analysis**: Interactive sliders allowing live calibration of buffer thresholds and decay parameters.

### 2. Multi-Modal Isochrone & Transport Analysis
* **Temporal Reach Windows**: Models reachable perimeters for discrete travel windows (15, 30, 45, 60+ min) corresponding to critical judicial timelines.
* **Multi-Modal Speeds**: Supports distinct profiles (pedestrian, scooter/moped, passenger vehicle, off-road).
* **CARTO Basemaps Integration**: Secure raster dark-matter tile rendering via customizable API key (`NEXT_PUBLIC_CARTO_API_KEY`).

### 3. Chronological Itinerary & Route Reconstruction
* **Step-by-Step Waypoint Builder**: Sequential reconstruction starting from primary anchors (Calle León XIII) through consecutive witness and suspect transit points.
* **Final Search Radius Projection**: Dynamically computes terminal search perimeters from end-of-route coordinates based on residual departure windows.

### 4. Telecom BTS & Spatio-Temporal Coherence Engine
* **Cell Tower (BTS) Overlay**: Visualizes cellular base station sectors, azimuths, and radiation envelopes across Seville and metropolitan surroundings.
* **Mobile CDR / Ping Tracking**: Maps historical call detail records (CDRs) and data sessions against chronological suspect claims.
* **Gamified Coherence Validation Panel**: Evaluates each declared timeline version against antenna physics and travel speeds, calculating a mathematical coherence and plausibility score.

### 5. Monte Carlo Stochastic Spatial Simulation
* **Particle Cloud Modeling**: Simulates thousands of stochastic travel paths factoring in speed variations, detour probabilities, and navigational uncertainty.
* **Confidence Perimeter Rings**: Computes **P50**, **P75**, and **P90** percentile confidence hulls to define prioritized forensic search perimeters.

### 6. Swiss-Minimalist Forensic UI
* **High-Density Data Layout**: Inspired by Swiss graphic design principles—clean typographic hierarchy, muted slate backgrounds, high-contrast neon forensic indicators, and modal settings.
* **Dual-Hypothesis Comparison**: Side-by-side split screen mode to visually contrast competing judicial theories simultaneously.

---

## 🛠️ Tech Stack

* **Framework**: [Next.js](https://nextjs.org/) (App Router, React 19)
* **Language**: [TypeScript](https://www.typescriptlang.org/)
* **State Management**: [Zustand](https://github.com/pmndrs/zustand)
* **Mapping & GIS**: [Leaflet](https://leafletjs.com/), [React-Leaflet](https://react-leaflet.js.org/), [Turf.js](https://turfjs.org/), [CARTO Basemaps](https://carto.com/basemaps/)
* **Styling**: [Tailwind CSS](https://tailwindcss.com/), Lucide Icons
* **Data Layer / ORM**: [Prisma](https://www.prisma.io/) (SQLite schema for case persistence)

---

## ⚙️ Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/rogergarciapages/bodyhunter.git
cd bodyhunter
```

### 2. Install dependencies
```bash
npm install
```

### 3. Environment configuration
Create a `.env.local` file from the provided template:
```bash
cp .env.example .env.local
```

Add your CARTO Basemaps API key:
```env
NEXT_PUBLIC_CARTO_API_KEY=your_carto_api_key_here
```
*(You can obtain a free non-commercial basemap key from [carto.com/basemaps/apikey](https://carto.com/basemaps/apikey/))*

### 4. Run the development server
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## ⚖️ Ethical Notice & Scope

This application is developed strictly for educational, academic, and research purposes in the fields of forensic criminology, spatial analysis, and geographic information systems (GIS). All baseline scenarios use publicly documented judicial rulings and open trial testimonies.
