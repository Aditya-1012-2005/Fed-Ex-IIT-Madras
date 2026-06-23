# ✈️ FedEx Cargo Capacity Stress Predictor

> 🥈 **2nd Place — Opsium by FedEx × IIT Madras**  
> Air cargo load optimization using ML-driven capacity stress classification

---

## 📌 Overview

This project was built for **Opsium**, a national logistics and operations case competition organized by **FedEx in collaboration with IIT Madras**. Our team — **PavBhaji** — tackled the problem of real-time air cargo capacity management by designing an ML pipeline that predicts **capacity stress levels** per flight, enabling smarter load planning and ULD (Unit Load Device) allocation.

The core idea: rather than reacting to overloaded or underutilized flights after the fact, can we **predict stress before departure** and intervene proactively?

---

## 🧠 Problem Statement

FedEx handles thousands of cargo flights daily across global hubs. Inefficiencies in:
- Load factor deviations from planned values
- ULD volume mismatches
- Stack inefficiencies in cargo packing

...result in wasted capacity, missed SLAs, and increased operational costs. The goal was to build a data-driven system to classify each flight's **Capacity Stress Level** (`High`, `Medium`, `Low`) based on operational features.

---

## 🔧 Solution Pipeline

### 1. Synthetic Data Generation
We generated **500 synthetic flight records** across major FedEx hub routes:
- **Origins:** MEM (Memphis), CDG (Paris), DXB (Dubai), HKG (Hong Kong)
- **Destinations:** LAX, FRA, SIN, BOM

Features include load factor, net weight, package volume, ULD volume, and stack efficiency — both actual and planned values.

### 2. Feature Engineering
Derived four key delta features to capture operational deviation:

| Feature | Description |
|---|---|
| `NET_WEIGHT_DIFFERENCE` | Actual vs. planned cargo weight |
| `ULD_UTILIZATION_GAP` | Actual vs. recommended ULD volume |
| `STACK_INEFFICIENCY` | Deviation from planned stack efficiency |
| `ULD_MISMATCH_SCORE` | ULD matching score delta |

### 3. Target Label: Capacity Stress Level
Rule-based labeling aligned with FedEx operational thresholds:
- **High:** Load factor > 0.9 with significant stack inefficiency
- **Low:** Load factor < 0.6 (underutilized)
- **Medium:** Everything in between

### 4. Model: Random Forest Classifier
```
n_estimators = 200 | max_depth = 8 | train/test split = 80/20
```

Trained on 8 features including origin/destination (label-encoded), achieving strong classification performance across all three stress categories.

### 5. Decision Support Output
The model outputs per-flight stress predictions alongside operational metrics, directly usable for dispatcher decision support and load rebalancing.

---

## 📊 Visualizations

The notebook includes exploratory and decision-support charts:
- Load factor distribution and trends across sampled flights
- Net weight deviation vs. package volume (scatter)
- Load factor vs. net weight difference (scatter)
- Predicted stress level distribution (bar chart)

---

## 🗂️ Repository Structure

```
├── PavBhaji_Opsium_Final_round.ipynb   # Main notebook
└── README.md
```

---

## 🛠️ Tech Stack

| Layer | Tools |
|---|---|
| Data & EDA | `pandas`, `numpy` |
| Modeling | `scikit-learn` (RandomForestClassifier) |
| Visualization | `matplotlib`, `seaborn` |
| Environment | Google Colab |

---

## 🚀 Getting Started

```bash
# Clone the repository
git clone https://github.com/Aditya-1012-2005/<repo-name>.git
cd <repo-name>

# Install dependencies
pip install pandas numpy scikit-learn matplotlib seaborn

# Open the notebook
jupyter notebook PavBhaji_Opsium_Final_round.ipynb
```

Or open directly in **Google Colab** by uploading the `.ipynb` file.

---

## 👥 Team PavBhaji

Built for **Opsium — FedEx × IIT Madras** | National Logistics Case Competition

---

## 📄 License

MIT License
