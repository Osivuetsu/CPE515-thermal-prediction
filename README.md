# 🌡️ Classroom Thermal Comfort Prediction

> A machine learning system to predict indoor temperature across a 3×3 classroom sensor grid based on real-time observable conditions.

---

## 📌 Overview

This project builds a supervised machine learning pipeline to predict the temperature at any point inside a university classroom. Given five simple inputs — session, number of people, windows open, fan state, and outdoor temperature — the model predicts the general classroom temperature, the average temperature per zone, and the temperature at all 36 sensor corner points.

The classroom is located in the **Faculty of Engineering, University of Benin (UNIBEN), Nigeria** and was divided into a **3×3 grid of 9 zones**, each with 4 corner measurement points.

---

## 🏫 Classroom Setup

| Property | Value |
|---|---|
| Length | 9.62 m |
| Breadth | 9.52 m |
| Grid | 3 × 3 (9 zones) |
| Zone size | 3.207 m × 3.173 m |
| Measurement points | 36 corners (4 per zone) |
| Windows | 9 total, H = 87 cm, W = 62 cm |

### Zone Map

```
+----------------+----------------+----------------+
|  A1            |  A2            |  A3            |
|  Front-Left    |  Front-Centre  |  Front-Right   |
+----------------+----------------+----------------+
|  B1            |  B2            |  B3            |
|  Mid-Left      |  Mid-Centre    |  Mid-Right     |
+----------------+----------------+----------------+
|  C1            |  C2            |  C3            |
|  Back-Left     |  Back-Centre   |  Back-Right    |
+----------------+----------------+----------------+
             FRONT OF CLASS (Board)
```

Each zone has 4 corners: **TL** (Top-Left), **TR** (Top-Right), **BL** (Bottom-Left), **BR** (Bottom-Right).

---

## 📂 Dataset

**File:** `classroom_log_5day_fans.xlsx`

| Property | Value |
|---|---|
| Days | 5 (Fri 06/03 – Thu 13/03/2025) |
| Sessions per day | 3 (Morning, Afternoon, Evening) |
| Zones | 9 |
| Corners per zone | 4 |
| Total rows | 540 |

### Sessions

| Session | Time Range | Avg People | Avg Outdoor Temp |
|---|---|---|---|
| Morning | 07:00 – 12:00 | ~50–58 | ~27–29 °C |
| Afternoon | 12:00 – 15:00 | ~65–73 | ~35–38 °C |
| Evening | 16:00 – 17:00 | ~30–40 | ~30–33 °C |

### Columns

| Column | Description |
|---|---|
| Day | Day label (Day 1 – Day 5) |
| Date | Calendar date |
| Session | Morning / Afternoon / Evening |
| Time Range | Session time window |
| Outdoor Temp (°C) | Outdoor temperature |
| No. of People | Students in class |
| Windows Open | Number of open windows (max 9) |
| Open Height (cm) | Always 87 cm (fixed) |
| Open Width (cm) | Varies by session |
| Opening (%) | Window opening percentage |
| Zone | Zone ID (A1 – C3) |
| Zone Position | Descriptive label |
| Corner | Top-Left / Top-Right / Bottom-Left / Bottom-Right |
| Fans | Fan state — On / Off |
| **Temperature (°C)** | **Indoor temperature ← TARGET** |

---

## 🤖 Model

### Problem Type
Regression — predicting a continuous temperature value in °C.

### Features Used
```
Day_Num, Session_Enc, Outdoor_Temp, Num_People,
Windows_Open_Num, Open_Height_cm, Open_Width_cm,
Opening_Pct_Num, Fans_Enc, Zone_Enc, Corner_Enc
```

### Models Trained
| Model | Description |
|---|---|
| Linear Regression | Baseline model |
| Random Forest | Ensemble of decision trees — recommended |
| XGBoost | Gradient boosting — typically highest accuracy |

### Evaluation Metrics
- **MAE** — Mean Absolute Error (°C)
- **RMSE** — Root Mean Squared Error (°C)
- **R²** — R-squared score (closer to 1.0 = better)

---

## 🚀 How to Run

### On Google Colab (Recommended)

1. Open `classroom_temp_prediction_v2.ipynb` in [Google Colab](https://colab.research.google.com)
2. Run **Step 0** — installs all dependencies automatically
3. Run **Step 1** — upload `classroom_log_5day_fans.xlsx` when prompted
4. Click **Run All** — trains all 3 models end to end
5. Go to **Step 8** — enter your 5 inputs and get predictions
6. Run **Step 9** — downloads all model files to your computer

### Prediction Inputs (Step 8)

```python
session      = 'Afternoon'   # Morning / Afternoon / Evening
num_people   = 68            # number of students in class
windows_open = 9             # number of windows open (0 – 9)
fans         = 'On'          # On / Off
outdoor_temp = 36.0          # current outdoor temperature in °C
```

### Prediction Output

- ✅ General class temperature (single average °C)
- ✅ Average temperature per zone (all 9 zones)
- ✅ Full corner-level table (all 36 readings)
- ✅ Heatmap — visual 3×3 grid of zone temperatures

---

## 💾 Saved Model Files

After training, download and keep all 7 files:

```
rf_model.pkl        ← Random Forest model
lr_model.pkl        ← Linear Regression model
xgb_model.pkl       ← XGBoost model
le_session.pkl      ← Session encoder
le_zone.pkl         ← Zone encoder
le_corner.pkl       ← Corner encoder
le_fans.pkl         ← Fans encoder
```

> ⚠️ All 7 files are required together. The model cannot predict without the encoders.

To reload without retraining, run **Step 10** in the notebook and upload all 7 `.pkl` files.

---

## 🛠️ Requirements

```
pandas
numpy
scikit-learn
xgboost
matplotlib
seaborn
joblib
openpyxl
```

All libraries are installed automatically by the first cell in the notebook.

---

## 📁 Repository Structure

```
├── classroom_log_5day_fans.xlsx        # Dataset
├── classroom_temp_prediction_v2.ipynb  # Training & prediction notebook
├── README_ClassroomTempPrediction.docx # Full project documentation
├── CPE515_GroupL.docx                  # Group members list
├── rf_model.pkl                        # Random Forest model
├── lr_model.pkl                        # Linear Regression model
├── xgb_model.pkl                       # XGBoost model
├── le_session.pkl                      # Encoder
├── le_zone.pkl                         # Encoder
├── le_corner.pkl                       # Encoder
├── le_fans.pkl                         # Encoder
└── README.md                           # This file
```

---
