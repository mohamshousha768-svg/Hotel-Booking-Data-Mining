# Hotel Booking Cancellation Prediction

An end-to-end **Data Mining & Machine Learning** project that analyzes hotel booking records and predicts booking cancellations using a **`RandomForestClassifier`** achieving **85.20% accuracy**.

---

## Overview

Hotel cancellations directly impact revenue management, staffing, and room allocation. This project walks through exploratory data analysis (EDA), missing-value inspection, preprocessing, and supervised classification on the hotel bookings dataset (`119,390` records across `32` initial attributes).

---

## Key Highlights

- **Problem Type:** Binary Classification (`is_canceled`)
- **Primary Model:** `RandomForestClassifier`
- **Model Accuracy:** **85.20%**
- **Workflow Covered:**
  - Dataset inspection (shape, columns, data types, and missing values such as `company`)
  - Data cleaning and feature preparation
  - Model training and performance evaluation inside Jupyter Notebook

---

## Project Structure

```text
Hotel_Booking_Data_Mining/
├── Hotel_Booking_Data_Mining.ipynb   # Main notebook (EDA, preprocessing, modeling, results)
├── hotel_bookings.csv                # Source dataset (119,390 rows)
├── requirements.txt                  # Python dependencies
├── .gitignore                        # Ignored cache, checkpoints, and local files
└── README.md                         # Project documentation
```

---

## Getting Started

### 1. Clone or Download the Repository
Keep `Hotel_Booking_Data_Mining.ipynb` and `hotel_bookings.csv` in the same directory so relative file paths work without changes.

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the Notebook
Open `Hotel_Booking_Data_Mining.ipynb` in **Jupyter Notebook**, **JupyterLab**, **VS Code**, or **Google Colab**, and run all cells from top to bottom.

---

## Tech Stack

- **Language:** Python
- **Data Manipulation & Analysis:** `pandas`, `numpy`
- **Visualization:** `matplotlib`, `seaborn`
- **Machine Learning:** `scikit-learn` (`RandomForestClassifier`)
- **Environment:** Jupyter Notebook