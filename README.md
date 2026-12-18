# 🅿️ Parklytics — Street Parking Intelligent System

An academic team mini-project prototype that estimates the probability of finding free street parking by area — where Kerala has no marked parking slots — using **simulated GPS and historical data**, a Flask backend and a Flutter app. All data in this prototype is synthetic; it has not been deployed or tested with real users.

> Academic Project | B.Tech in Artificial Intelligence & Data Science | MES College of Engineering, Kerala

---

## 🚀 Demo

### 📹 App Demo
> [▶️ Watch the full demo video](docs/demo.mp4)

---

### 🏗️ System Architecture

![System Architecture](docs/architecture.jpeg)

---

### 📊 Simulation Outputs

> The charts below come from the synthetic dataset used in this prototype, not from real-world measurement.

| Time-to-Park Reduction | Predicted vs Actual Occupancy | System Latency |
|:---:|:---:|:---:|
| ![TTP Reduction](docs/ttp_reduction.jpeg) | ![Predicted vs Actual](docs/predicted_vs_actual.jpeg) | ![System Latency](docs/system_latency.jpeg) |

---

## 🧠 How It Works

1. **30 days of synthetic parking data** generated across 5 Kozhikode road segments
2. **Flask REST API** serves occupancy estimates from the simulated data to mobile clients
3. **Simulated crowdsourced events** (parking detected / Bluetooth disconnect) update the prototype's state — designed so real user reports could feed it later
4. **IQR statistical filtering** removes occupancy anomalies before prediction
5. **Confidence scoring** blends historical probability (70%) with simulated live signals (30%)
6. **User feedback loop** is designed to adjust predictions based on reported outcomes

---

## 📊 Prototype Scope

| Metric | Value |
|---|---|
| AI Model MAE | **~1.2 spots** |
| API response time (100 users) | **< 50ms** |
| Road segments in simulation | **5 segments** in Kozhikode, Kerala |
| Data | **30 days of synthetic parking data** |

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Backend API | Flask (Python) |
| Data Processing | Pandas, NumPy |
| ML / Analytics | IQR Filtering, Confidence Scoring |
| Visualizations | Matplotlib, Seaborn |
| Mobile App | Flutter (Dart) |
| Routing | OSRM API |
| Location Search | Nominatim Geocoding |
| GPS Mapping | Haversine Formula |
| Data Storage | CSV (parking_history, events, feedback) |

---

## 📁 Project Structure

```
parklytics/
│
├── server.py                        # Flask REST API — main entry point
├── config.py                        # Centralized configuration (roads, paths, settings)
├── test_pipeline.py                 # End-to-end API pipeline test
├── requirements.txt
├── .gitignore
│
├── utils/
│   ├── data_cleaning.py             # IQR filtering & outlier removal
│   ├── occupancy_update.py          # Simulated state, confidence scoring, status labels
│   └── parking_events.py            # Event handling, GPS mapping, feedback logging
│
├── data/
│   ├── data_generator.py            # Generates 30-day synthetic parking dataset
│   ├── parking_history.csv          # Generated historical occupancy data
│   └── parking_events.csv           # Simulated crowdsourced event log
│
├── analysis/
│   ├── generate_graphs.py           # Presentation graph generator
│   └── graphs/                      # Output: PNG charts for reports/presentations
│
├── parklytics_app/                  # 📱 Flutter Mobile App
│   ├── lib/
│   │   └── main.dart                # Full app — map, navigation, UI, API calls
│   ├── assets/
│   │   └── car.png                  # Car icon for map marker
│   ├── pubspec.yaml                 # Flutter dependencies
│   └── README.md                    # Mobile app setup guide
│
└── docs/
    ├── architecture.jpeg            # System architecture diagram
    ├── ttp_reduction.jpeg           # Time-to-Park reduction graph
    ├── predicted_vs_actual.jpeg     # AI prediction accuracy graph
    ├── system_latency.jpeg          # Backend latency benchmark graph
    └── demo.mp4                     # Full app demo video
```

---

## ⚙️ Setup & Installation

### 1. Clone the repository
```bash
git clone https://github.com/your-username/parklytics.git
cd parklytics
```

### 2. Create virtual environment & install dependencies
```bash
python -m venv .venv
.venv\Scripts\activate      # Windows
source .venv/bin/activate   # Mac/Linux

pip install -r requirements.txt
```

### 3. Generate the dataset
```bash
python data/data_generator.py
```

### 4. Start the Flask server
```bash
python server.py
```
API will be live at `http://localhost:5000`

### 5. Test the pipeline
```bash
python test_pipeline.py
```

### 6. Generate presentation graphs
```bash
python analysis/generate_graphs.py
```

### 7. Run the Flutter app
```bash
cd parklytics_app
flutter pub get
flutter run
```

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Health check |
| GET | `/get-current-status` | Returns simulated occupancy for all roads |
| POST | `/parking-event` | Ingests crowdsourced parking event |
| POST | `/submit-feedback` | Records user feedback on availability |

### Example: POST `/parking-event`
```json
{
  "event": "parking_detected",
  "lat": 11.2648,
  "lng": 75.7681,
  "timestamp": "2026-01-01T18:00:00Z"
}
```

### Example Response: GET `/get-current-status`
```json
[
  {
    "road_name": "Main Beach Road",
    "occupied_spots": 74,
    "total_capacity": 80,
    "status": "Full",
    "confidence": 0.86
  }
]
```

---

## 🗺️ Monitored Roads (Kozhikode, Kerala)

| Road | Capacity |
|---|---|
| Main Beach Road | 80 spots |
| Red Cross Road | 30 spots |
| Customs Road | 25 spots |
| Joseph Road | 20 spots |
| Unnamed Alley (Rafi Rd) | 8 spots |

---

## 👤 Author

**Muhammed Mazin K**  
B.Tech in Artificial Intelligence & Data Science — MES College of Engineering, Kerala  
[LinkedIn](https://linkedin.com/in/your-link) • [GitHub](https://github.com/your-username)
