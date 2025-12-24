ECAREP

Efficient, Modularized Renewable Energy Generation Forecasting System

📘 Project Abstract

ECAREP is a modular and efficient forecasting framework designed to predict Tamil Nadu’s renewable energy generation using CEA (Central Electricity Authority) data from 2019–2025.
The project integrates Linear Regression, ARIMA, and LSTM models — where LSTM demonstrates 94.2% forecasting accuracy for total renewable generation.

The system captures seasonal patterns, climate variations, and multi-source energy dynamics, enabling accurate predictions for grid management and energy planning.

🔑 Key Highlights

Data Source: CEA monthly generation data (2019–2025) for Wind, Solar, and Hydro.

Models Used:

Baseline: Linear Regression, ARIMA

Advanced: LSTM (best performer with 94.2% accuracy)

Seasonality & Climate Sensitivity:
Encodes month-wise seasonality and captures weather-driven variability.

Performance:
LSTM achieved ~94.2% accuracy for total generation prediction.

Applications:
Grid operations, renewable integration scheduling, and energy procurement planning.

Practicality:
Modular design supports easy retraining with new CEA data.

Future Work:
Add temperature, irradiance, wind speed, and explore attention-based or hybrid DL-statistical models.

📂 Dataset Requirements

File Type: .xlsx (Excel file)
Sheet Name: TN_RE_2019_2024

✅ Required Columns (exact names)
Column Name	Description
Year	e.g., 2019, 2020
Month	Full month name (e.g., “January”)
Wind Generation (MU)	Monthly wind energy
Solar Generation (MU)	Monthly solar energy
Hydro Generation (MU)	Monthly hydro energy

The script computes:
Total Generation (MU) = Wind + Solar + Hydro
and merges Year + Month into a Date index (first day of each month).

🧱 Repository Structure
ecarep/
│
├── __init__.py
├── data_io.py        # File upload + Excel reader
├── preprocess.py     # Date index, total generation, sorting
├── plotting.py       # Unified plotting style
│
└── main.py           # Main workflow calling all modules

🚀 Quick Start
▶️ Run in Google Colab (Recommended)

Open a new Google Colab notebook.

Upload or clone this repository.

Set working directory to repo root.

Install dependencies:

%pip install statsmodels scikit-learn tensorflow seaborn openpyxl pandas matplotlib


Run the main script:

%run main.py


When prompted, upload your Excel file (TN_RE_2019_2024 sheet).

🌱 Impact & Future Scope

Demonstrates deep learning superiority in renewable energy forecasting.

Enables real-time forecasting and grid optimization.

Scalable design supports state- or region-level expansion.

Future enhancement: integrate weather features and hybrid DL-ARIMA methods.
