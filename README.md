# HeatSafe Pakistan 🇵🇰
### AI-Powered Weather Forecasting, Heat-Risk Intelligence & Agentic Monitoring System

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)
[![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Scikit--learn-orange.svg)](https://scikit-learn.org/)
[![Deep Learning](https://img.shields.io/badge/Deep%20Learning-TensorFlow%20%7C%20PyTorch-red.svg)](https://www.tensorflow.org/)
[![Streamlit](https://img.shields.io/badge/Dashboard-Streamlit-FF4B4B.svg)](https://streamlit.io/)
[![LangGraph](https://img.shields.io/badge/Agents-LangGraph-green.svg)](https://www.langchain.com/langgraph)
[![License](https://img.shields.io/badge/License-MIT-lightgrey.svg)](LICENSE)

**HeatSafe Pakistan** is an AI-powered environmental monitoring and heat-risk forecasting platform designed to improve weather awareness and support the safety of outdoor and construction workers in Karachi, Pakistan.

The platform combines real-time weather and air-quality data, machine learning, deep learning, time-series forecasting, and Agentic AI to generate 24-hour environmental forecasts, identify hazardous conditions, and deliver actionable weather intelligence.

Built around an automated serverless data pipeline and a multi-agent architecture, HeatSafe integrates predictive analytics, intelligent alerts, explainable AI, and a conversational knowledge assistant into one interactive dashboard.

---

## 🎯 Project Objectives

- Forecast environmental and weather conditions for the next 24 hours.
- Monitor air quality and environmental hazards affecting outdoor workers.
- Automate weather-data collection and feature engineering.
- Compare statistical, classical machine learning, and deep learning models.
- Use autonomous AI agents to generate forecasts, alerts, and weather reports.
- Detect data drift and model performance degradation.
- Provide understandable and actionable weather intelligence.
- Improve environmental awareness for construction workers and other vulnerable outdoor populations.

---

## 🌟 Key Features

### 1. Automated Weather & Air-Quality Data Pipeline

The system collects environmental observations from external weather and air-quality APIs.

**Data sources:**
- OpenWeather API
- AQICN API
- Historical weather observations

**Pipeline capabilities:**
- Automated data collection.
- Source fusion and timestamp alignment.
- Missing-value detection and imputation.
- Duplicate observation handling.
- Feature engineering and transformation.
- Rolling averages and rate-of-change calculations.
- Time-based feature extraction.
- Historical data backfilling.
- Automated hourly pipeline execution.

Raw observations and processed features are maintained separately to support reproducibility and model training.

### 2. Six-Metric Environmental Forecasting

HeatSafe forecasts six major environmental metrics over a 24-hour horizon.

| Metric | Forecast Information |
|---|---|
| Air Quality Index (AQI) | Predicted air pollution levels |
| Temperature | Temperature in °C |
| Precipitation | Expected rainfall in mm and rain probability |
| Humidity | Relative humidity percentage |
| UV Index | Ultraviolet radiation intensity |
| Wind | Wind speed and direction |

These forecasts help identify changing environmental conditions and potential risks to outdoor workers.

### 3. Machine Learning & Deep Learning Models

The forecasting pipeline evaluates multiple model families to identify the most suitable model for each prediction task.

**Statistical forecasting**
- SARIMAX
- Prophet

**Classical machine learning**
- Ridge Regression
- Random Forest

**Deep learning**
- Long Short-Term Memory (LSTM)

**Model evaluation:**

All models are evaluated using chronological train-validation splits to prevent information leakage.

Evaluation metrics include:
- Root Mean Squared Error (RMSE)
- Mean Absolute Error (MAE)
- R² Score

Each model is compared against a naive baseline that uses the observation from 24 hours earlier.

The best-performing model is selected based on validation performance and registered in the model registry. Existing production models are replaced only when a new model demonstrates better validation results.

### 4. Hopsworks Feature Store & Model Registry

Hopsworks provides centralized feature and model management.

**Feature Store:**
- Stores processed environmental features.
- Maintains historical observations.
- Supports training and inference data retrieval.
- Stores forecast outputs and monitoring records.

**Model Registry:**
- Registers trained forecasting models.
- Tracks model versions.
- Maintains model evaluation information.
- Supports selection of the best-performing model.

### 5. Agentic AI Architecture — LangGraph

HeatSafe uses a multi-agent architecture built with LangGraph.

Four specialized agents collaborate through a shared state and Forecast Ledger.

#### A. Forecast Agent

Responsible for generating environmental forecasts.

Responsibilities:
- Retrieves the latest processed features.
- Loads the best registered forecasting models.
- Generates 24-hour forecasts for all six metrics.
- Saves forecast outputs to the Feature Store.
- Shares forecast results with other agents.
- Executes hourly following data ingestion.

#### B. Alert Agent

Responsible for identifying hazardous environmental conditions.

Responsibilities:
- Evaluates all six forecast metrics.
- Applies predefined hazard-detection rules.
- Identifies potentially dangerous weather and air-quality conditions.
- Generates alerts for:
  - General public.
  - Sensitive groups.
  - Outdoor and construction workers.
- Uses LLM-assisted alert generation with rule-based fallback mechanisms.

#### C. Weather Report Agent

Responsible for generating understandable weather intelligence.

Responsibilities:
- Combines environmental forecasts and active alerts.
- Produces a news-style weather report.
- Summarizes expected environmental changes.
- Communicates potential risks and recommended precautions.
- Generates reports daily and whenever a new alert is triggered.
- Uses fallback reporting when LLM services are unavailable.

#### D. Drift Agent

Responsible for monitoring data quality and forecasting performance.

It monitors two types of drift:

**Data Drift**
- Compares live environmental features against training data.
- Identifies changes in feature distributions.
- Calculates drift scores.
- Detects potential changes in incoming environmental data.

**Model Drift**
- Compares recent forecasting errors against historical validation errors.
- Identifies deterioration in model performance.
- Monitors forecasting reliability.

When drift exceeds configured thresholds, the agent:
- Records the drift event.
- Notifies the monitoring system.
- Triggers an additional model-training run when required.

### 6. Forecast Ledger & Agent Monitoring

HeatSafe maintains centralized monitoring records to provide traceability across its agentic workflows.

**Forecast Ledger**
- Forecast timestamp.
- Predicted environmental metric.
- Forecasted value.
- Associated model information.

**Agent Call Logs**
- LLM prompts.
- Generated responses.
- Execution latency.
- Request status.
- Failed API calls.

**Drift Logs**
- Event timestamp.
- Affected metric.
- Drift category.
- Drift score.
- Configured threshold.
- Action taken.

These records support debugging, performance monitoring, and analysis of agent decisions.

### 7. Explainable AI (XAI)

HeatSafe integrates model explainability to improve transparency and interpretability.

Explainability capabilities include:
- SHAP-based feature importance.
- Analysis of influential environmental variables.
- Understanding the contribution of input features to predictions.
- Visualization of important forecasting features.

This helps users understand which environmental factors influence model predictions.

### 8. Interactive Streamlit Dashboard

The Streamlit dashboard provides a centralized interface for environmental monitoring and forecasting.

**Dashboard components:**

- **Weather Overview:** Current environmental conditions and 24-hour forecasts.
- **Forecast Analytics:** Visualizations of all six predicted metrics.
- **Weather Intelligence:** AI-generated news-style weather reports.
- **Agent Activity:** Recent agent decisions and environmental alerts.
- **Data Analytics:** Exploratory data analysis and historical trends.
- **Model Explainability:** SHAP-based model interpretation.
- **Drift Monitoring:** Data drift, model drift, and detected events.
- **Failure Monitoring:** Failed agent calls and LLM service errors.
- **AI Assistant:** Conversational heat-health guidance using RAG.

### 9. Retrieval-Augmented Generation (RAG) Assistant

HeatSafe also includes an evidence-grounded AI assistant for heat-health information.

Capabilities:
- Retrieves relevant information from a structured knowledge base.
- Uses document-based retrieval and relevance filtering.
- Supports TF-IDF retrieval.
- Provides optional FAISS-based semantic search.
- Supports multilingual sentence-transformer embeddings.
- Uses Groq API for optional LLM-powered responses.
- Includes fallback responses when external LLM services are unavailable.
- Provides source references and document identifiers with retrieved guidance.
- Supports knowledge-base expansion through document ingestion.

The assistant is designed to provide accessible heat-health information without presenting unsupported medical claims.

---

## 🏗️ System Architecture

The overall architecture combines automated data engineering, predictive modelling, agentic reasoning, and interactive visualization.

```mermaid
flowchart TD
    A[OpenWeather API] --> C[Data Ingestion Pipeline]
    B[AQICN API] --> C
    C --> D[Data Cleaning and Feature Engineering]
    D --> E[Hopsworks Feature Store]

    E --> F[Training Pipeline]
    F --> G[SARIMAX / Prophet]
    F --> H[Ridge / Random Forest]
    F --> I[LSTM]

    G --> J[Model Evaluation]
    H --> J
    I --> J
    J --> K[Hopsworks Model Registry]

    E --> L[LangGraph Agent Workflow]
    K --> L

    L --> M[Forecast Agent]
    M --> N[Forecast Ledger]
    M --> O[Alert Agent]
    M --> P[Weather Report Agent]
    M --> Q[Drift Agent]

    O --> R[Environmental Alerts]
    P --> S[Weather Intelligence]
    Q --> T[Drift Monitoring]
    Q --> F

    N --> U[Streamlit Dashboard]
    R --> U
    S --> U
    T --> U
```

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn |
| Deep Learning | TensorFlow / PyTorch |
| Time-Series Forecasting | SARIMAX, Prophet |
| Feature Store | Hopsworks |
| Model Registry | Hopsworks |
| Agentic Framework | LangGraph |
| LLM Integration | Groq API |
| Weather Data | OpenWeather API |
| Air Quality Data | AQICN API |
| Explainable AI | SHAP / LIME |
| RAG | TF-IDF, FAISS, Sentence Transformers |
| Workflow Automation | GitHub Actions |
| Dashboard | Streamlit |
| Version Control | Git & GitHub |
| Testing | Python Unittest / Pytest |

---

## ⚙️ Automated Pipeline & Scheduling

The project uses GitHub Actions to automate recurring workflows.

| Workflow | Execution |
|---|---|
| Weather and AQI ingestion | Hourly |
| Feature engineering | Hourly |
| Forecast generation | Hourly |
| Model training | Daily |
| Drift-triggered training | When configured drift thresholds are exceeded |
| Weather reporting | Daily and after new alerts |

The automated workflows reduce manual intervention and support continuous environmental monitoring.

---

## 📊 Exploratory Data Analysis

Exploratory Data Analysis is performed before model training to understand environmental data characteristics.

Analysis includes:

- Distribution analysis of environmental metrics.
- Missing-value analysis.
- Outlier identification.
- Temporal trends and seasonal patterns.
- Correlation analysis.
- Hourly and daily variations.
- Relationships between weather conditions and air quality.

These analyses support feature selection, preprocessing decisions, and model development.

---

## 📁 Project Structure

```text
HeatSafe-Pakistan/
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── historical/
│
├── flows/
│   ├── ingestion/
│   ├── feature_pipeline/
│   ├── training/
│   └── monitoring/
│
├── models/
│   ├── statistical/
│   ├── machine_learning/
│   └── deep_learning/
│
├── knowledge/
│   ├── guidance.json
│   └── source_documents/
│
├── streamlit_app/
│   ├── app.py
│   ├── rag_engine.py
│   ├── data_services.py
│   └── requirements.txt
│
├── tests/
│   └── test_rag.py
│
├── prefect.yaml
├── requirements.txt
├── Makefile
├── manifest.csv
├── README.md
└── HeatSafe_HackInsight2026_Presentation.pptx
```

*The directory structure represents the logical organization of the project. Individual module names may differ between the local implementation and the published repository.*

---

## 🚀 Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/WajihaAd/Heatsafe-Pakistan2.git

cd Heatsafe-Pakistan2
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows**
```bash
venv\Scripts\activate
```

**Linux / macOS**
```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Configure the required API credentials and service connections.

Example `.env` configuration:

```env
OPENWEATHER_API_KEY=your_openweather_api_key
AQICN_API_TOKEN=your_aqicn_api_token

GROQ_API_KEY=your_groq_api_key

HOPSWORKS_API_KEY=your_hopsworks_api_key
HOPSWORKS_PROJECT=your_hopsworks_project
```

Additional configuration may be required for the workflow scheduler and deployment environment.

**Security:** Never commit API keys, credentials, or private configuration files to GitHub.

### 5. Launch the Dashboard

```bash
streamlit run streamlit_app/app.py
```

---

## ☁️ Deployment

The project supports a cloud-oriented deployment architecture using managed services.

- **Dashboard:** Streamlit Community Cloud.
- **Feature Store and Model Registry:** Hopsworks.
- **Workflow Automation:** GitHub Actions.
- **LLM Services:** Groq API.
- **Data Sources:** OpenWeather and AQICN.

**Live Dashboard:** [Add deployed application URL]

**GitHub Repository:** https://github.com/WajihaAd/Heatsafe-Pakistan2

---

## 📑 Project Report

The project documentation covers:

1. Environmental data sources and collection methodology.
2. Data cleaning, integration, and imputation strategies.
3. Feature engineering and historical data preparation.
4. Exploratory Data Analysis.
5. Statistical, classical ML, and deep learning model selection.
6. Training methodology and validation results.
7. Forecasting performance against the naive baseline.
8. Model registry and version management.
9. LangGraph agent architecture and execution.
10. Environmental alert generation and fallback mechanisms.
11. Data drift and model drift detection.
12. LLM performance, failed calls, and monitoring.
13. Explainable AI and feature importance.
14. Implementation challenges, issues, and solutions.

---

## 🔮 Future Enhancements

Potential extensions include:

- More localized environmental monitoring across Karachi.
- Integration with additional meteorological and air-quality providers.
- Improved Urdu and multilingual weather communication.
- Advanced worker-specific risk recommendations.
- More extensive historical environmental datasets.
- Enhanced forecasting uncertainty and confidence intervals.
- Integration with additional public-health information sources.

---

## ⚕️ Disclaimer

HeatSafe Pakistan is an experimental environmental forecasting and informational platform. Its forecasts and AI-generated alerts are intended to support environmental awareness and decision-making.

Predictions are not medically validated and should not replace official meteorological warnings, professional medical advice, or emergency guidance.

---

## 👩‍💻 Author

**Wajiha Adnan**

BS Computer Science — Data Science  
NED University of Engineering & Technology

- GitHub: [@WajihaAd](https://github.com/WajihaAd)
- Project: [HeatSafe Pakistan](https://github.com/WajihaAd/Heatsafe-Pakistan2)

---

*Built with Python, Machine Learning, Agentic AI, and a commitment to safer outdoor working environments.*
