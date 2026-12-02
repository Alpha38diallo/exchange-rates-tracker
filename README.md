# 🌍 Exchange Rates Tracker

A complete Data Engineering project that extracts, transforms, stores, and analyzes currency exchange rates through an end-to-end ETL pipeline.

---

## 📌 Project Overview

Exchange Rates Tracker demonstrates a complete Data Engineering workflow, from data extraction to analytical reporting.

The project collects exchange rates from a public API, transforms the raw data into a structured format, stores it in PostgreSQL, and generates visual analyses of the strongest currencies across different continents.

This project showcases practical skills in:

- API Integration
- ETL Pipeline Development
- Data Transformation
- PostgreSQL Database Management
- Data Analysis
- Data Visualization
- Git & GitHub Version Control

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

### 1️⃣ Data Extraction

The extraction layer connects to a public Exchange Rates API and downloads the latest currency exchange rates.

Run:

```bash
python extraction/extract_rates.py
```

Output:

```text
data/raw/rates.json
```

---

### 2️⃣ Data Transformation

The transformation layer converts raw JSON data into a clean and structured CSV dataset.

Run:

```bash
python transformation/transform_rates.py
```

Output:

```text
data/processed/exchange_rates.csv
```

---

### 3️⃣ Data Loading

The processed dataset is loaded into PostgreSQL for storage and analysis.

Create the database:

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

### 4️⃣ Data Analysis & Visualization

The analysis module generates visual reports highlighting the strongest currencies across continents.

Run:

```bash
python analysis/currency_analysis.py
```

Generated charts are automatically saved in:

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

## 📈 Key Features

- Automated API data extraction
- JSON to CSV transformation
- PostgreSQL data loading
- Multi-step ETL pipeline
- Currency comparison analysis
- Continent-based visual reporting
- Reproducible workflow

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

### Move into the Project Directory

```bash
cd exchange-rates-tracker
```

### Create a Virtual Environment

```bash
python3 -m venv venv
```

### Activate the Environment

macOS/Linux:

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 📈 Skills Demonstrated

✅ REST API Integration

✅ ETL Pipeline Development

✅ JSON Data Processing

✅ Data Cleaning and Transformation

✅ PostgreSQL Database Management

✅ SQL Data Loading

✅ Data Analysis with Pandas

✅ Data Visualization with Matplotlib

✅ Automated Testing with Pytest

✅ Version Control with Git & GitHub

---

## 🎯 Future Improvements

Planned enhancements for future versions:

- Develop an interactive Business Intelligence dashboard
- Build a Streamlit analytical application
- Add historical exchange rate tracking
- Automate daily data ingestion
- Dockerize the entire pipeline
- Implement workflow orchestration with Apache Airflow
- Deploy the project to a cloud platform (AWS, Azure, or GCP)
- Add advanced financial KPIs and trend analysis

---

## 👨‍💻 Author

**Alpha Diallo**

Data Analyst | Aspiring Data Engineer

GitHub: https://github.com/Alpha38diallo

---

## 📜 License

This project is intended for educational and portfolio purposes.