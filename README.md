# 🚛 FleetOps — Fleet Management System

A **DHTML web application** built with HTML, CSS, and JavaScript demonstrating dynamic behavior for a Fleet Management System. Includes a Java Servlet back-end architecture reference.

## 📸 Features

- **Dashboard** — Live KPI cards, vehicle tracking map, trip timeline
- **Vehicles** — Full CRUD (Add, Edit, Delete), search & filter, fuel bars
- **Drivers** — Driver roster, licence info, vehicle assignments
- **Trips** — Trip log with route, distance, and date
- **DHTML Explained** — Interactive demos of HTML/CSS/JS roles
- **Servlet Layer** — Java Servlet code, JDBC DAO, MySQL schema reference

## 🗂️ Project Structure

```
fleet-management/
├── index.html       ← Main DHTML application (single file)
└── README.md        ← This file
```

## 🚀 How to Run

### Option 1 — Open directly in browser
```bash
# Just double-click index.html  OR
open index.html
```

### Option 2 — Serve locally (recommended)
```bash
# Using Python
python -m http.server 8000

# Then open → http://localhost:8000
```

### Option 3 — Deploy to GitHub Pages
1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Set source to `main` branch, `/ (root)`
4. Your site will be live at `https://<username>.github.io/<repo-name>/`

## 🧩 DHTML Component Roles

| Layer | Role |
|---|---|
| **HTML** | Semantic structure — tables, forms, modals, sidebar navigation |
| **CSS** | Dark industrial theme, animations, hover states, responsive grid |
| **JavaScript** | Event handling, DOM mutation, state management, CRUD operations |
| **DOM** | Live tree that JS reads/rewrites on every user interaction |

## ⚙️ Servlet Architecture (Back-End Reference)

The **Servlet Layer** page inside the app shows:

- `GET /fleet/vehicles` — List all vehicles (returns JSON)
- `POST /fleet/addVehicle` — Add a new vehicle
- `POST /fleet/updateStatus` — Update vehicle status
- `POST /fleet/logTrip` — Log a new trip
- **JDBC DAO layer** — MySQL connection and queries
- **MySQL Schema** — `vehicles`, `drivers`, `trips` tables

## 🛠️ Technologies Used

- HTML5
- CSS3 (Grid, Flexbox, CSS Variables, Keyframe Animations)
- Vanilla JavaScript (ES6+)
- Google Fonts (Rajdhani, IBM Plex Mono, IBM Plex Sans)
- Java Servlet (architecture reference in UI)
- JDBC + MySQL (schema reference in UI)

## 📄 License

MIT License — free to use and modify.
