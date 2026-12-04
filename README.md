# AeroSight — Aerial Object Detection & Surveillance Studio

**AeroSight** is an end-to-end aerial surveillance and object detection platform powered by **YOLO Oriented Bounding Boxes (OBB)** trained on the **DOTA v1.0** dataset. It pairs an asynchronous **FastAPI** backend—featuring native `1024px` inference, sliding-window tiling with internal-border fragment suppression, Intersection-over-Smaller (IoS) + cross-class rotated polygon NMS, and bi-temporal change detection—with a minimal dark-theme web studio built in a single self-contained [frontend/index.html](frontend/index.html).

---

## Interface & Live Demo Screenshots

### Hero Landing & Interactive Cursor OBB Reveal
Moving the pointer across the hero aerial shoreline paints a live YOLO-OBB detection trail (`LiquidReveal` canvas) over the base frame.

![AeroSight Hero Landing](report_assets/hero_landing.png)

### 01 · Live OBB Object Detection
Supports curated DOTA validation scenes (`P0003`–`P0075`), custom image uploads, live weight switching (`yolov8n-obb.pt`, `best.pt`), confidence/IoU tuning, 15-class filtering, and `Annotated OBB` / `Brush Reveal` / `Original` inspection modes.

![AeroSight Live OBB Detection](report_assets/demo_obb_detection.png)

### 02 · Bi-Temporal Change Detection
Compares `T0` vs `T1` captures using Shapely polygon matching to highlight **New Assets** (green), **Missing Assets** (red), and **Persistent** infrastructure with per-class delta breakdowns.

![AeroSight Bi-Temporal Change Detection](report_assets/demo_change_detection.png)

### 03 · Evaluation Metrics, Run History & Alerts
Displays real DOTA validation metrics (`70.5%` mAP@0.50, `85.0%` Precision, `63.6%` Recall), per-class AP bars, normalized confusion matrix, SQLite run history, and threshold-based alert notifications.

![AeroSight Metrics and Telemetry](report_assets/metrics_analytics.png)

### Surveillance Archive & Performance Summary
Curated archive cards trigger one-click live detection or temporal comparison in the studio, followed by scroll-driven validation metrics.

![AeroSight Surveillance Archive](report_assets/surveillance_archive.png)

![AeroSight Stats and Footer](report_assets/stats_and_footer.png)

---

## Key Engineering Highlights

1. **Oriented Bounding Boxes (15 DOTA v1.0 Classes)**
   - Detects arbitrarily rotated objects (`plane`, `ship`, `storage-tank`, `baseball-diamond`, `tennis-court`, `basketball-court`, `ground-track-field`, `harbor`, `bridge`, `large-vehicle`, `small-vehicle`, `helicopter`, `roundabout`, `soccer-ball-field`, `swimming-pool`) using 8-coordinate rotated polygons.
2. **High-Precision Tiled Inference & Rotated Polygon NMS**
   - Runs single-pass inference up to `1536px` at native `>=1024px` scale to avoid unnecessary border slicing.
   - For larger orthophotos, slices into `1024×1024` tiles with `256px` overlap, filters internal-border cut fragments (`8px` margin), and merges predictions using Shapely **IoU + Intersection-over-Smaller (IoS)** and **cross-class duplicate suppression**.
3. **Bi-Temporal Change Engine**
   - Matches `T0` and `T1` OBB polygons via spatial IoU and centroid proximity to isolate asset arrivals, departures, and class count deltas.
4. **Minimal Dark-Theme Single-File UI**
   - Pure HTML/CSS/ES-module interface (`Onest` typeface, rem-based adaptive viewport grid, Lenis smooth scroll, `rAF` spring physics, and static offline demo fallback).

---

## Verified Validation Metrics (`DOTAv1_smoke/val`)

Evaluated across the DOTA validation scenes (`802` ground-truth oriented boxes) at `conf=0.52`, `iou=0.45` with `yolov8n-obb.pt` on NVIDIA RTX 3050 (CUDA):

| Metric | Value |
| :--- | :--- |
| **Detection Precision** | **85.0%** (`TP=510, FP=90`) |
| **mAP @ 0.50** | **70.5%** |
| **Recall** | **63.6%** |
| **Average Inference Latency** | **353.3 ms** |

---

## Directory Structure

```text
AeroSight/
├── backend/
│   ├── main.py              # FastAPI routes, static mounts & root UI serving
│   ├── inference.py         # Tiled YOLO-OBB engine, IoS + cross-class polygon NMS
│   ├── change_detection.py  # Bi-temporal polygon matching & delta visualizer
│   ├── database.py          # SQLite persistence for surveillance runs & alerts
│   ├── samples/             # Curated DOTA validation demo scenes
│   └── static/runs/         # Annotated surveillance run outputs
├── frontend/
│   ├── index.html           # Self-contained dark-theme AeroSight studio UI
│   ├── public/
│   │   ├── favicon.svg      # AeroSight rotated-OBB reticle favicon
│   │   └── demo/            # Bundled demo & validation assets
│   ├── src/                 # Original React + Vite source modules
│   └── vite.config.ts       # Vite dev proxy forwarding /api and /static to :8088
├── ml/
│   ├── train.py             # YOLO-OBB training script
│   ├── evaluate.py          # Evaluation & metrics exporter
│   ├── split_dota.py        # 1024x1024 DOTA tiling utility
│   ├── data.yaml            # Full DOTA v1.0 dataset config
│   └── data_smoke.yaml      # Smoke-test dataset config
├── report_assets/           # Live UI screenshots embedded in README
├── requirements.txt         # Python dependencies
├── run.bat                  # Windows one-click launcher (:8088 + :5173)
└── run.sh                   # Linux/macOS launcher (:8088 + :5173)
```

---

## Quick Start

### Windows (One-Click)
```cmd
run.bat
```

### Linux / macOS
```bash
chmod +x run.sh
./run.sh
```

### Manual Launch
1. **Start FastAPI Backend** (`http://127.0.0.1:8088`):
   ```bash
   cd backend
   python -m uvicorn main:app --host 127.0.0.1 --port 8088
   ```
2. **Start Frontend Dev Server** (`http://localhost:5173`) — or open `http://127.0.0.1:8088/` directly:
   ```bash
   cd frontend
   npm install
   npm run dev
   ```

---

## API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Serves the AeroSight studio UI |
| `GET` | `/api/health` | Returns backend status, active weights, and compute device |
| `POST` | `/api/detect` | Runs YOLO-OBB detection on uploaded or sample aerial imagery |
| `POST` | `/api/change-detection` | Runs bi-temporal `T0` vs `T1` comparison and delta matrix |
| `GET` | `/api/metrics` | Returns evaluation metrics and per-class AP |
| `GET` | `/api/history` | Fetches logged surveillance runs from SQLite |
| `GET` | `/api/alerts` | Fetches triggered surveillance alerts |
| `GET` | `/api/models` | Lists available model weights and active selection |
| `POST` | `/api/models/select` | Switches active YOLO-OBB weights at runtime |
| `GET` | `/api/samples` | Lists curated DOTA validation demo scenes |

---

## Disclaimer
*Prototype for aerial object detection and temporal analysis demonstration. Detects object classes only and does not distinguish military vs. civilian assets.*
