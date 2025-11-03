<<<<<<< HEAD

# 🔋 Energy Consumption Prediction using Machine Learning

This project predicts **daily energy consumption** using features like temperature, humidity, and time of day.  
It uses a simple **Linear Regression** model — perfect for beginners learning Machine Learning in Python.  
Developed as part of the **AICTE Internship (Week 1 Milestone)**.

---

## 📘 Project Overview

The project demonstrates how environmental factors (temperature, humidity, hour) affect electricity usage.  
Using a regression algorithm, the model learns patterns from data and predicts future energy consumption values.

---

## 🧠 Model Used
- **Linear Regression** (from Scikit-learn)
- Trained on 80% of the data, tested on 20%

**Evaluation Metrics:**
- Mean Squared Error (MSE)
- R² Score

---

## ⚙️ Setup Instructions

1. **Download or clone the repository**
   ```bash
   git clone <your_github_repo_link>
   cd AICTE_Project
   ```

2. **Install required libraries**
   ```bash
   pip install pandas matplotlib scikit-learn
   ```

3. **Run the project**
   ```bash
   python energy_prediction.py
   ```

4. **View Results**
   - Terminal: Model Accuracy (MSE, R² Score)
   - Graph Window: Actual vs Predicted Energy Usage

---

## 📊 Dataset Details

**File:** `energy_data.csv`  
**Columns:**
- `Day` → Day number (1–60)
- `Hour` → Time of day (0–23)
- `Temperature` → Ambient temperature (°C)
- `Humidity` → Relative humidity (%)
- `Energy_Consumption` → Electricity usage (Predicted variable)

---

## 🚀 Improvisations Done

- Added 50+ rows of synthetic real-world-like data for better training  
- Implemented model evaluation metrics for transparency  
- Included a visualization (Actual vs Predicted graph)  
- Improved readability and modularity for students learning ML  

---

## 🔗 GitHub Repository Link (Add yours below)
👉 **[GitHub Repository – Week 1 Milestone](https://github.com/your-username/AICTE_Energy_Prediction)**

---

### 👩‍💻 Developed by:
**Juliette**  
AICTE Internship (Machine Learning Domain)
=======
# Energy-Consumption-Prediction
>>>>>>> 99cd840e3f896e9e2ecd917f54a477be38d78db5
