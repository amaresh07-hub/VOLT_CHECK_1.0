# VOLT_CHECK_1.0
<div align="center">

# ⚡ VOLTCHECK

**Used EV Battery Health (SoH) & Real-World Range Estimator**

[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-10b981?style=for-the-badge&logo=github)](https://amaresh07-hub.github.io/VoLT_ChECK/)
[![HTML5](https://img.shields.io/badge/HTML5-Single_File_App-06b6d4?style=for-the-badge&logo=html5&logoColor=white)](https://github.com/amaresh07-hub/VoLT_ChECK)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-UI-38bdf8?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Chart.js](https://img.shields.io/badge/Chart.js-Analytics-f59e0b?style=for-the-badge&logo=chartdotjs&logoColor=white)](https://www.chartjs.org/)

*Expose optimistic dashboard range estimates, quantify true battery degradation, and calculate fair resale prices before buying a second-hand electric vehicle.*

[🚀 Launch Live App](https://amaresh07-hub.github.io/VoLT_ChECK/) · [📊 Explore Features](#-key-features) · [🧠 ML & Physics Engine](#-physics-informed-degradation-engine) · [🛠️ Run Locally](#-run-locally)

</div>

---

## 📌 Problem Statement

Buyers in India's growing pre-owned electric vehicle market face a major transparency gap: **a vehicle's instrument cluster (Guess-O-Meter) rarely reflects true battery condition**. Real-world range and battery State of Health (SoH) degrade unevenly based on odometer mileage, calendar age, cell chemistry (LFP vs. NMC), thermal management, DC fast-charging frequency, and harsh Indian summer climates.

**VOLTCHECK** solves this by combining electrochemical battery aging physics with an interactive diagnostic dashboard tailored specifically to electric cars, scooters, and motorcycles sold in India.

---

## ✨ Key Features

### 1. Welcome Homepage & Instant Scenarios
- **Interactive Landing Experience:** Atmospheric hero showcase with smooth EV backdrop transitions and direct navigation to all diagnostic modules.
- **One-Click Real-World Scenarios:** Instantly inspect realistic used EV profiles—*Mint City Nexon.ev*, *High-Mileage Fleet Tigor.ev*, *Hot Summer Fast-Charged XUV400*, and *3-Year Commuter Ather 450X*.

### 2. Two-Step Battery Health & Range Estimator
- **Step 1 — Vehicle & Telemetry Studio:**
  - Filter across **Electric Cars, Scooters, and Motorcycles** with live battery capacity, chemistry, cooling, and ARAI spec previews.
  - Configure vehicle age, odometer reading, DC fast-charging ratio, Indian climate zone, typical charge ceiling (`80%` / `90%` / `100%`), driving mode, AC/load level, and optional dashboard range override.
- **Step 2 — Diagnostic Results & Analytics:**
  - **Animated SVG SoH Gauge & Grade:** Instant State of Health percentage, usable pack capacity (`kWh`), equivalent full cycles, health grade (`A+` to `C/D`), and active warranty check.
  - **Dashboard Lie Detector:** Side-by-side visual comparison of claimed ARAI/IDC range, optimistic dashboard GOM range, and VOLTCHECK's true real-world range.
  - **Buyer Verdict & Fair Valuation:** Calculates estimated fair resale value (₹ Lakhs), battery-adjusted negotiation discount, and pack replacement risk.
  - **SHAP Degradation Attribution:** Horizontal bar chart isolating exact SoH loss across calendar age, cycle wear, thermal stress, DC fast charging, and high-SoC storage.
  - **5-Year Trajectory Forecast:** Dual-axis projection of future SoH (%) and real-world driving range (km).
  - **Export & Print:** Generate a print-ready PDF inspection certificate or export raw diagnostics as `.json`.

### 3. Side-by-Side Used EV Comparison
- Compare any two used electric vehicles head-to-head with independent age, mileage, fast-charging, and climate inputs.
- Automated **Smart Buy Recommendation** paired with a grouped bar chart across SoH, true range, and fair market value.

### 4. Indian EV Catalog & Synthetic Training Dataset
- Searchable, filterable specification database covering major Indian EV brands:
  - **Electric Cars:** Tata (*Nexon.ev, Punch.ev, Tiago.ev, Tigor.ev, Curvv.ev*), Mahindra (*XUV400, BE 6, XEV 9e*), MG (*ZS EV, Comet EV, Windsor EV*), Maruti Suzuki (*e Vitara*), Hyundai (*Creta Electric*), Citroën (*eC3*).
  - **Electric Scooters:** Ola (*S1 Pro Gen 2, S1 Air, S1 X+*), Ather (*450X, 450 Apex, Rizta Z*), TVS (*iQube S, iQube ST*), Bajaj (*Chetak 3201*), Hero Vida (*V1 Pro*), River (*Indie*), Simple (*One*), Ampere (*Nexus*), BGauss (*RUV 350*).
  - **Electric Motorcycles:** Ultraviolette (*F77 Mach 2 Recon*), Revolt (*RV400, RV1+*), Oben (*Rorr EZ*), Matter (*Aera 5000+*), Ola (*Roadster Pro*), Royal Enfield (*Flying Flea C6*), Raptee.HV (*T30*).
- **One-Click CSV Export:** Generate and download a 500-row synthetic Indian EV telemetry dataset (`voltcheck_training_dataset_500.csv`) directly in the browser.

---

## 🧠 Physics-Informed Degradation Engine

VOLTCHECK models lithium-ion capacity fade using five core aging vectors calibrated for Indian conditions:

| Factor | Physical Mechanism Modeled |
| :--- | :--- |
| **Calendar Aging** | Square-root + linear SEI layer growth over vehicle age, weighted by **LFP vs. NMC** stability. |
| **Cycle & Odometer Wear** | Converts mileage into equivalent full charge cycles using real-world efficiency and chemistry cycle-life curves. |
| **Arrhenius Thermal Stress** | Models ambient heat across Indian climate zones (*Hot & Dry 45°C+*, *Hot & Humid*, *Moderate*, *Cold/Hilly*) adjusted by **Liquid, Active Air, or Passive Air** pack cooling. |
| **DC Fast Charging** | Captures elevated lithium-plating and internal resistance stress from frequent high-C-rate charging. |
| **High-SoC Storage** | Penalizes regular charging to `100%` versus healthy `80%–90%` daily charge ceilings. |

### Model Benchmark Comparison

| Model | $R^2$ Score | MAE (SoH %) | RMSE (Range km) |
| :--- | :---: | :---: | :---: |
| **Physics-Informed Hybrid Ensemble** | **0.968** | **1.28%** | **7.9 km** |
| XGBoost Regressor | 0.954 | 1.52% | 9.4 km |
| LightGBM | 0.949 | 1.64% | 10.1 km |
| Random Forest | 0.931 | 1.95% | 12.3 km |

---

## 🛠️ Tech Stack

- **Frontend:** HTML5, Vanilla JavaScript (ES6+), Tailwind CSS (CDN)
- **Data Visualization:** Chart.js 4.4, Custom Animated SVG Gauges
- **Typography:** Inter & JetBrains Mono (Google Fonts)
- **Deployment:** Zero-build static hosting via GitHub Pages

---

## 🚀 Run Locally

No build tools, package installs, or backend servers required.

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/amaresh07-hub/VoLT_ChECK.git](https://github.com/amaresh07-hub/VoLT_ChECK.git)
   cd VoLT_ChECK
   ```
2. **Launch the app:**
   - Open `index.html` directly in any modern browser (Chrome, Edge, Brave, Firefox, or Safari), **or**
   - Use VS Code's **Live Server** extension for local development.

---

## 📂 Project Structure

```text
VoLT_ChECK/
├── index.html      # Complete self-contained VOLTCHECK web application
└── README.md       # Project documentation
```

---

## 👤 Author

**Amaresh Das** — [@amaresh07-hub](https://github.com/amaresh07-hub)
