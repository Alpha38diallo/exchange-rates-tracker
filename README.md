# 🌍 Exchange Rates Tracker

A complete Data Engineering project that extracts, transforms, stores, and analyzes currency exchange rates through an end-to-end ETL pipeline.

---

## 📌 Project Overview

This project demonstrates the implementation of a real-world Data Engineering workflow:

- Extract exchange rates from a public API
- Transform raw JSON data into a structured dataset
- Load data into PostgreSQL
- Analyze currency data
- Generate visual reports
- Build an interactive dashboard with Streamlit

The objective is to showcase skills in API integration, ETL development, data storage, data analysis, and data visualization.

---

## 🚀 Technologies Used

### Data Engineering
- Python
- Pandas
- Requests

### Database
- PostgreSQL
- SQLAlchemy
- Psycopg2

### Data Visualization
- Matplotlib
- Streamlit

### Testing
- Pytest

### Environment Management
- Virtual Environment (venv)
- Python Dotenv

---

## 📂 Project Structure

```text
exchange-rates-tracker/
│
├── extraction/
│   └── extract_rates.py
│
├── transformation/
│   └── transform_rates.py
│
├── database/
│   ├── create_tables.sql
│   ├── create_tables.py
│   ├── load_postgres.py
│   └── config.py
│
├── analysis/
│   └── currency_analysis.py
│
├── dashboard/
│   ├── app.py
│   └── assets/
│       ├── africa.png
│       ├── americas.png
│       ├── asia.png
│       ├── europe.png
│       ├── oceania.png
│       └── continent_champions.png
│
├── data/
│   ├── raw/
│   │   └── rates.json
│   └── processed/
│       └── exchange_rates.csv
│
├── tests/
│   └── test_transform.py
│
├── requirements.txt
└── README.md
```

---

## ⚙️ ETL Pipeline

### 1️⃣ Extraction

Download exchange rates from a public API.

```bash
python extraction/extract_rates.py
```

Output:

```text
data/raw/rates.json
```

---

### 2️⃣ Transformation

Convert raw JSON data into a structured CSV file.

```bash
python transformation/transform_rates.py
```

Output:

```text
data/processed/exchange_rates.csv
```

---

### 3️⃣ Loading

Store processed data in PostgreSQL.

Create database:

```sql
CREATE DATABASE exchange_rates_db;
```

Create tables:

```bash
python database/create_tables.py
```

Load data:

```bash
python database/load_postgres.py
```

---

### 4️⃣ Analysis

Generate visual reports comparing the strongest currencies by continent.

```bash
python analysis/currency_analysis.py
```

Generated charts are stored in:

```text
dashboard/assets/
```

---

# 📊 Project Visualizations

## 🌍 Top 5 Currencies in Africa

<p align="center">
  <img src="dashboard/assets/africa.png" alt="Africa Currencies" width="900">
</p>

---

## 🇪🇺 Top 5 Currencies in Europe

<p align="center">
  <img src="dashboard/assets/europe.png" alt="Europe Currencies" width="900">
</p>

---

## 🌏 Top 5 Currencies in Asia

<p align="center">
  <img src="dashboard/assets/asia.png" alt="Asia Currencies" width="900">
</p>

---

## 🌎 Top 5 Currencies in the Americas

<p align="center">
  <img src="dashboard/assets/americas.png" alt="Americas Currencies" width="900">
</p>

---

## 🇦🇺 Top 5 Currencies in Oceania

<p align="center">
  <img src="dashboard/assets/oceania.png" alt="Oceania Currencies" width="900">
</p>

---

## 🏆 Continental Champions Comparison

<p align="center">
  <img src="dashboard/assets/continent_champions.png" alt="Continental Champions" width="900">
</p>

---

## 🧪 Running Tests

```bash
pytest
```

---

## 🔧 Installation

### Clone the Repository

```bash
git clone https://github.com/Alpha38diallo/exchange-rates-tracker.git
```

### Move into the Project

```bash
cd exchange-rates-tracker
```

### Create a Virtual Environment

```bash
python3 -m venv venv
```

### Activate the Environment

macOS / Linux:

```bash
source venv/bin/activate
```

Windows:

```bash
venv\Scripts\activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 📈 Skills Demonstrated

✅ REST API Integration

✅ JSON Data Processing

✅ ETL Pipeline Development

✅ Data Cleaning & Transformation

✅ PostgreSQL Database Management

✅ SQL Data Loading

✅ Data Visualization with Matplotlib

✅ Dashboard Development with Streamlit

✅ Automated Testing with Pytest

✅ Version Control with Git & GitHub

---

## 🎯 Future Improvements

- Historical exchange rate tracking
- Automated daily updates
- Docker containerization
- Apache Airflow orchestration
- Interactive financial indicators
- Cloud deployment (AWS, Azure, GCP)

---

## 👨‍💻 Author

**Alpha Diallo**

Data Analyst | Aspiring Data Engineer

GitHub: https://github.com/Alpha38diallo

---

## 📜 License

This project is intended for educational and portfolio purposes.