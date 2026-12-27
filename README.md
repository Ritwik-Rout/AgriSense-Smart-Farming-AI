# 🌱 AgriSense
### Smart-Farm Crop Health & Yield Intelligence Platform

AgriSense is an AI-powered precision agriculture project designed to help agricultural operators monitor field conditions and estimate crop-treatment requirements using Machine Learning.

The project demonstrates classical ML, neural networks, NLP, Transformers, sequence models, data engineering, model compression, and REST API deployment.

## 🚀 Live Application

🌐 **[Launch AgriSense Dashboard](https://agrisense-smart-farming-ai.onrender.com/dashboard)**

📖 **[Explore Swagger API](https://agrisense-smart-farming-ai.onrender.com/docs)**

💚 **[API Health Check](https://agrisense-smart-farming-ai.onrender.com/health)**

> Hosted on Render's free tier. The application may take approximately one minute to wake up after inactivity.

## 🎯 Problem Statement

Agricultural operators managing multiple fields need an efficient way to identify crops that may require attention.

AgriSense supports data-driven decision-making by analysing agricultural sensor readings and estimating treatment risk.

## ✨ Working Features

- Crop-treatment probability prediction
- High, medium, and low risk classification
- Interactive farm sensor input dashboard
- Single-field prediction
- Batch prediction through REST API
- Input validation using Pydantic
- API health and model information endpoints

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| Programming | Python |
| Machine Learning | Scikit-learn |
| Data Processing | NumPy, Pandas |
| Backend | FastAPI, Pydantic |
| Frontend | HTML, CSS, JavaScript |
| Server | Uvicorn |
| Version Control | GitHub |
| Cloud Hosting | Render |

## 🧠 Machine Learning Implementation

The deployed application uses a Logistic Regression classifier within a Scikit-learn Pipeline.

**Prediction workflow:**

1. User enters field sensor readings.
2. JavaScript sends the inputs to FastAPI.
3. Pydantic validates the values.
4. StandardScaler preprocesses the features.
5. Logistic Regression calculates treatment probability.
6. FastAPI returns the prediction.
7. The dashboard displays the risk assessment.

### Model Inputs

- Soil moisture (0–1)
- Temperature (°C)
- Humidity (0–100%)
- Days since irrigation

### Model Outputs

- Treatment probability
- Treatment required: Yes/No
- Risk level: Low/Medium/High

## 📂 Project Modules

| Module | Topic |
|---|---|
| Week 4 Day 2 | ML Foundations |
| Week 4 Day 3 | Model Types |
| Week 4 Day 3 | Model Selection |
| Week 4 Day 5 | Neural Networks |
| Week 5 Day 1 | Tensors & AutoGrad |
| Week 5 Day 2 | CNN, RNN & LSTM |
| Week 5 Day 3 | NLP Preprocessing |
| Week 5 Day 4 | Transformers |
| Week 5 Day 5 | Data Engineering |
| Week 6 Day 3 | Model Compression |
| Week 6 Day 4 | FastAPI Deployment |

These modules demonstrate different ML and AI concepts. They are not all integrated into the deployed dashboard.

## 💻 Run Locally

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the application:

```bash
uvicorn week6_day4_api_deployment:app --host 0.0.0.0 --port 8000
```

Open:

- Dashboard: http://localhost:8000/dashboard
- Swagger: http://localhost:8000/docs
- Health: http://localhost:8000/health

## 📡 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | API information |
| GET | `/dashboard` | Interactive dashboard |
| GET | `/health` | Health status |
| GET | `/model_info` | Model details |
| POST | `/predict` | Single-field prediction |
| POST | `/batch_predict` | Multiple-field prediction |

### Example Input

```json
{
  "soil_moisture": 0.2,
  "temperature_c": 38,
  "humidity_pct": 30,
  "days_since_irrigation": 15
}
```

### Example Response Structure

```json
{
  "treatment_probability": 0.99,
  "needs_treatment": true,
  "risk_level": "high"
}
```

*The probability is illustrative. Actual predictions are calculated by the deployed model.*

## ⚠️ Current Limitations

- The deployed model uses 1,000 synthetic training samples.
- The original 800-row agricultural dataset is not included.
- The prediction model has not been validated for real-world agricultural decisions.
- Yield prediction, NLP, and sequence modelling are implemented as separate learning modules rather than integrated dashboard features.

## 🔮 Future Improvements

- Train and evaluate models using real agricultural datasets.
- Integrate crop-yield prediction.
- Add field-note analysis using NLP.
- Visualize historical sensor trends.
- Add user authentication and field management.
- Improve model monitoring and explainability.

## 👨‍💻 Developer

**Ritwik Kumar Rout**

Machine Learning | Python | FastAPI Decisions.**
