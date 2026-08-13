# 🌐 SmartYatra: AI-Powered Smart Tourism & Spatial Travel Intelligence Platform

[![Live Application](https://img.shields.io/badge/Live_App-SmartYatra_Cloud-2563EB?style=for-the-badge&logo=streamlit)](https://smartyatra-telangana.streamlit.app/)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-LSTM_Deep_Learning-EE4C2C?style=for-the-badge&logo=pytorch)](https://pytorch.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-ML_Microservice-009688?style=for-the-badge&logo=fastapi)](https://fastapi.tiangolo.com/)
[![Supabase](https://img.shields.io/badge/Supabase-Cloud_PostgreSQL-3ECF8E?style=for-the-badge&logo=supabase)](https://supabase.com/)

> **Live Interactive Cloud Demo:** [https://smartyatra-telangana.streamlit.app/](https://smartyatra-telangana.streamlit.app/)

---

## 📌 Executive Summary

**SmartYatra** is an enterprise-grade AI and Spatial Travel Intelligence platform engineered specifically for **Telangana Tourism**. It addresses critical challenges in modern travel planning: **unpredictable overcrowding, severe climate hazards (monsoon downpours & summer heatwaves), uncoordinated transport selection, and travel budget overruns**.

By combining **Machine Learning, PyTorch Deep Learning (LSTM), Geospatial Intelligence (GIS / OSMnx), and Real-time Weather APIs**, SmartYatra delivers dynamic, data-driven itineraries tailored to user preferences and environmental safety conditions.

---

## 🏗️ System Architecture & Data Pipeline

```
  ┌────────────────────────┐      ┌──────────────────────────┐      ┌──────────────────────────┐
  │   Crated Tourism Data  │ ───► │  Multi-Stage ML Engine   │ ───► │   FastAPI Microservice   │
  │   (9 Regional Datasets)│      │ (Ridge/RF/XGBoost/LSTM) │      │  (Model Inference API)   │
  └────────────────────────┘      └──────────────────────────┘      └────────────┬─────────────┘
                                                                                 │
                                                                                 ▼
  ┌────────────────────────┐      ┌──────────────────────────┐      ┌──────────────────────────┐
  │ Streamlit Frontend App │ ◄─── │  Supabase Cloud Postgres │ ◄─── │  Open-Meteo Weather API  │
  │ (Interactive UI/Maps)  │      │  (User Session & Logs)   │      │  (Real-Time Climate)     │
  └────────────────────────┘      └──────────────────────────┘      └──────────────────────────┘
```

---

## 🤖 Machine Learning & AI Pipeline Breakdown

SmartYatra's backend intelligence is powered by a 4-stage Machine Learning architecture:

### 1. 🎯 Stage 3: Personalized Spot Recommendation Engine
- **Model Architecture:** **Ridge Regression (`sklearn.linear_model.Ridge`)**
- **Feature Vector (6-Dimensional):**
  $$\text{Input Vector} = [\text{Rating}, \text{Popularity Score}, \text{Entry Fee Fit}, \text{Spatial Proximity}, \text{Weather Suitability}, \text{Preference Boost}]$$
- **Implicit Preference Learning:** Reads real-time user interaction logs (`add_to_trip`) stored in Supabase Cloud PostgreSQL to compute dynamic category preference boosts (Heritage, Religious, Nature, Leisure).
- **Spatial Sorting:** Ranks recommended destinations nearest-first using Haversine geographical distance calculations.

### 2. 📊 Stage 2: Tourist Footfall & Crowd Density Regressor
- **Model Architecture:** **RandomForestRegressor & XGBoost Regressor**
- **Functionality:** Predicts date-specific daily visitor counts and capacity occupancy ratios (**Low, Moderate, High, Overcrowded**) for over 50 major destinations.
- **Input Features:** Base popularity score, spot rating, day of week, month, seasonality index, and geocoded regional festival schedules.

### 3. 💰 Stage 1: Multimodal Travel Cost & Transport Classifier
- **Trip Cost Regressor (`RandomForestRegressor`):** Predicts total trip expenditure (in ₹ INR) based on trip duration, group size, total route distance, transport mode, accommodation tier, and season.
- **Transport Optimizer (`RandomForestClassifier`):** Recommends optimal travel vehicles (**Car, Bike, Bus, Auto**) factoring in passenger count, budget limits, road access ratings, and live rainfall constraints.

### 4. 🌧️ Stage 4: PyTorch LSTM Climate Intelligence
- **Model Architecture:** **PyTorch Long Short-Term Memory (LSTM) Neural Network**
- **Functionality:** Trained on multi-year daily climate datasets to forecast local temperature, humidity, and precipitation trends.
- **Real-Time Hazard Alerts:** Fuses LSTM forecasts with the **Open-Meteo Live API** to trigger automatic travel advisories (e.g., active monsoon warnings or high-temperature alerts).

### 5. 🗺️ Spatial & GIS Navigation Engine
- **Haversine Formula:** Computes precise straight-line aerial distances in kilometers.
- **OSMnx Graph Shortest Path Routing:** Generates real road network driving paths and interactive route polylines using **Folium**.

---

## 🛠️ Complete Technology Stack

| Domain | Technologies & Libraries |
| :--- | :--- |
| **Core Language** | Python 3.10+ |
| **Data Processing & Analytics** | Pandas, NumPy, SciPy |
| **Machine Learning** | Scikit-learn, XGBoost, Ridge Regression, Random Forest |
| **Deep Learning** | PyTorch (LSTM Neural Networks) |
| **Backend & Microservices** | FastAPI, Uvicorn, REST APIs |
| **Database & Cloud Storage** | Supabase Cloud PostgreSQL, SQLAlchemy |
| **GIS & Spatial Mapping** | OSMnx, NetworkX, Folium, Geopy, Haversine |
| **Frontend Framework** | Streamlit, HTML5, Custom CSS3 / Bento Grid UI |
| **External APIs** | Open-Meteo Meteorological API, Nominatim Geocoding API |
| **Deployment & Hosting** | Streamlit Community Cloud, GitHub |

---

## 📁 Dataset Reference (`Data/` Directory)

This repository includes 9 curated datasets powering the models and analytical tools:

| Dataset File | Description & Contents | Key Columns |
| :--- | :--- | :--- |
| `other spots.csv` | Master repository of tourist destinations in Telangana | `id`, `name`, `category`, `rating`, `popularity`, `entry_fee`, `district`, `lat`, `lon` |
| `crowd_data.csv` | Historical daily visitor counts & crowd density logs | `spot_id`, `date`, `visitor_count`, `capacity_occupancy_ratio`, `is_holiday` |
| `climate.csv` | Daily weather observation records for model training | `date`, `district`, `max_temp`, `min_temp`, `rainfall_mm`, `humidity` |
| `climate_historical.csv` | Long-term historical climate records for PyTorch LSTM training | `date`, `district`, `temperature_2m`, `precipitation`, `relative_humidity` |
| `transport_mode_dataset.csv` | Training data for vehicle recommendation model | `distance_km`, `budget_limit`, `num_people`, `rainfall_mm`, `transport_mode` |
| `trip_budget_prediction_dataset.csv` | Training dataset for travel budget regressor | `duration_days`, `num_travelers`, `route_distance_km`, `stay_tier`, `actual_cost` |
| `accommodations.csv` | Hotel & stay tier options across Telangana districts | `district`, `stay_tier`, `avg_cost_per_night_inr`, `rating` |
| `festivals_geocoded.csv` | Cultural festivals with dates & geocoded locations | `festival_name`, `district`, `start_date`, `end_date`, `lat`, `lon` |
| `nearby_amenities.csv` | Essential facilities near destinations | `spot_id`, `amenity_type`, `distance_m`, `rating` |

---

## 📱 Application Modules

1. **🌐 Overview & Platform Architecture**
   - High-level project metrics, dataset statistics, and interactive model execution diagrams.
2. **📍 Destination Explorer**
   - Filter tourist spots by category (Heritage, Nature, Leisure, Religious), popularity level (Top Attractions vs Offbeat Hidden Gems), and district. Spots are automatically displayed **nearest-first** based on spatial distance.
3. **🎯 Predictive Trip Planner**
   - Single-click **"Pre-fill Top 5 Destinations"** itinerary builder.
   - Generates AI budget bounds, vehicle mode selection, footfall forecasts, climate hazard warnings, and day-by-day travel schedules.
4. **🗺️ Interactive Map Navigator**
   - Real-time GIS map displaying destination pins, spatial route polylines, and direct mobile navigation links.

---

## 🚀 How to Create & Push This Portfolio Repo to GitHub

If you want to publish this dedicated Data & Portfolio repository to your own GitHub account:

```bash
# 1. Navigate into the portfolio directory
cd SmartYatra-Portfolio

# 2. Initialize git repository
git init

# 3. Add all files & commit
git add .
git commit -m "Initial commit: SmartYatra Data & Architecture Portfolio"

# 4. Link your new GitHub remote repository (replace with your repo URL)
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/SmartYatra-Portfolio.git

# 5. Push to GitHub
git push -u origin main
```

---

## 📜 License & Credits

Developed as part of an advanced AI/ML project focusing on Smart Tourism and Data Science.  
- **Live App:** [https://smartyatra-telangana.streamlit.app/](https://smartyatra-telangana.streamlit.app/)
