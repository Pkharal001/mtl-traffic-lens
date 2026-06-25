# MTL Traffic Lens 🚦
### Pedestrian & Vehicle Monitoring Dashboard — Montreal Intersections

A live, interactive web dashboard visualising pedestrian and vehicle count data collected from 43 Montreal intersections as part of a Concordia University MASc thesis on pedestrian safety.

🔗 **Live App:** [traffic-montview.lovable.app](https://traffic-montview.lovable.app)

---

## 📖 Background

This project is the visual front-end built on top of research conducted by **Ujjwal Khanna** (Concordia University, 2020). His thesis used computer vision (Faster R-CNN) to process ~200,000 images from Montreal traffic cameras and extract pedestrian and vehicle counts across 43 core intersections. This dashboard makes that dataset explorable and actionable.

> *"Computer Vision and Internet of Things Application to Enhance Pedestrian Safety"*
> — Ujjwal Khanna, MASc Thesis, Concordia University, 2020

---

## ✨ Features

| Feature | Description |
|---|---|
| 📊 **KPI Cards** | Total pedestrian & vehicle counts, busiest intersection, and peak hour at a glance |
| 🗺️ **Interactive Map** | All 43 Montreal intersections plotted with a heatmap layer — marker size reflects activity volume |
| 🔍 **Drill-Down** | Click any intersection marker to open a detail view with its own trend charts and stats |
| 📈 **Trend Charts** | Hourly counts, peak vs off-peak comparison, and daily trend over a selected date range |
| 🎛️ **Filters** | Filter by intersection, date range, and time of day (All / Peak / Off-Peak) |
| 📤 **CSV Upload** | Drag & drop new intersection count data with column validation |
| 📥 **CSV Export** | Download the currently filtered dataset as a CSV |

---

## 🛠️ Tech Stack

- **Frontend:** React + Tailwind CSS
- **Charts:** Recharts
- **Map:** Leaflet.js + OpenStreetMap + CARTO dark tiles
- **Backend/Database:** Lovable Cloud (powered by Supabase)
- **Deployment:** Lovable

---

## 🗄️ Database Schema

```
intersections
├── intersection_id       (text, primary key)
├── intersection_name     (text)
├── latitude              (float)
└── longitude             (float)

traffic_counts
├── id                    (uuid, primary key)
├── intersection_id       (text, foreign key)
├── timestamp             (timestamptz)
├── pedestrian_count      (integer)
└── vehicle_count         (integer)
```

---

## 📂 CSV Upload Format

To upload new data, your CSV must include these columns:

| Column | Type | Required |
|---|---|---|
| `intersection_id` | text | ✅ |
| `timestamp` | datetime (YYYY-MM-DD HH:MM:SS) | ✅ |
| `pedestrian_count` | integer | ✅ |
| `vehicle_count` | integer | ✅ |
| `intersection_name` | text | Optional |
| `latitude` | float | Optional |
| `longitude` | float | Optional |

---

## 🚀 Getting Started

This project is built and deployed via [Lovable](https://lovable.dev). To run a local version:

1. Clone the repository
```bash
git clone https://github.com/Pkharal001/mtl-traffic-lens.git
cd mtl-traffic-lens
```

2. Install dependencies
```bash
npm install
```

3. Start the development server
```bash
npm run dev
```

4. Open [http://localhost:5173](http://localhost:5173)

---

## 📊 Data Source

- **Images collected:** ~200,000 across 43 Montreal intersections
- **Collection period:** March 8–22, 2020 and May 1–11, 2020
- **Detection model:** Faster R-CNN (TensorFlow Object Detection API)
- **Source cameras:** Traffic cameras — Ville de Montréal

---

## 🗺️ Roadmap (v2.0)

- [ ] Live camera feed pipeline (Quebec MTQ API + Ontario 511)
- [ ] Extended mode classification (cyclists, trucks, transit)
- [ ] Vision Zero safety metrics (conflict hotspots, pedestrian exposure index)
- [ ] Day-of-week pattern analysis
- [ ] Intersection risk ranking by pedestrian-to-vehicle ratio
- [ ] Before/after intervention comparison view
- [ ] City planner export mode (decision-ready PDF reports)

---

## 👩‍💻 Built By

**Priti Khara** — Junior Data Analyst & Web Developer
- 📍 Toronto, Ontario
- 🎓 Computer Programming Diploma, Seneca College
- 💼 [LinkedIn](https://linkedin.com) | [GitHub](https://github.com)

**Research by:** Ujjwal Khanna, Concordia University
**Thesis:** [View on Concordia Spectrum](https://spectrum.library.concordia.ca/view/creators/Khanna=3AUjjwal=3A=3A.html)

---

## 📄 License

This project is open source. The underlying dataset belongs to Ujjwal Khanna / Concordia University.
