# 🌱 FoodProt-Lite
### An Interactive Research Prototype for Plant Protein Functionality Analysis and Solubility Prediction

<p align="center">
  <a href="https://foodprot-lite-a5gddtlqp7bbku8atrlg85.streamlit.app/">🌐 Live Demo</a> •
  <a href="https://github.com/aqsaakanwal/FoodProt-Lite">💻 GitHub Repository</a>
</p>

## 📌 Overview

**FoodProt-Lite** is an independent, research-oriented computational prototype designed to explore plant protein functionality through data analysis, visualization, and machine learning.

Plant protein functionality is influenced by several factors, including protein source, pH, temperature, concentration, and processing conditions. Understanding these relationships is important for exploring the potential applications of plant proteins in food formulation and product development.

FoodProt-Lite brings together data exploration, data quality assessment, functional property visualization, and machine learning-based solubility prediction in an interactive web application.

The project connects **Food Science, Plant Protein Research, Data Analytics, and Machine Learning** to demonstrate how computational tools can support exploratory research in food science.

> **Project scope:** This is an independent educational prototype using synthetic demonstration data. It is not an official FoodProt database, experimentally validated prediction system, or an affiliated institutional project.

---

## 🎯 Project Objectives

- Explore relationships between plant protein characteristics and functional properties.
- Organize and analyze structured plant protein data.
- Examine the influence of pH, temperature, and protein concentration.
- Develop an exploratory machine learning workflow for solubility prediction.
- Visualize plant protein functionality through an interactive dashboard.
- Demonstrate the application of Python and machine learning in food science research.

---

## ✨ Key Features

### 1. 📊 Interactive Research Dashboard
- Overview of the dataset and application.
- Summary statistics and key indicators.
- Interactive data visualizations.
- Exploration of plant protein characteristics.

### 2. 🧹 Data Quality Assessment
- Dataset inspection and profiling.
- Missing-value assessment.
- Duplicate record checks.
- Data consistency and quality exploration.

### 3. 🔬 Plant Protein Data Explorer
Explore protein-related variables, including:

- Protein source and category.
- pH.
- Temperature.
- Protein concentration.
- Processing and extraction methods.
- Functional property measurements.

### 4. 🤖 Machine Learning-Based Solubility Prediction

FoodProt-Lite incorporates a **Random Forest Regression** workflow to explore relationships between input processing and formulation variables and plant protein solubility.

Model inputs include:
- Protein source/category.
- pH.
- Temperature.
- Protein concentration.
- Processing or extraction method.

The model provides exploratory predictions based on the prototype's synthetic dataset.

### 5. 📈 Model Evaluation

The prototype reports the following demonstration model metrics:

| Evaluation Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | 3.2740 |
| Root Mean Squared Error (RMSE) | 4.2058 |
| R² Score | 0.5363 |

**Important:** These metrics are based on synthetic demonstration data. They should not be interpreted as experimentally validated performance or evidence of generalization to real plant protein systems.

### 6. 📉 Functional Property Visualization
Interactive visual exploration of relationships between protein characteristics, processing variables, and functional properties.

---

## 🔄 Research Workflow

1. Prepare and organize the demonstration dataset.
2. Inspect data structure and quality.
3. Clean and standardize selected variables.
4. Explore relationships among protein and processing characteristics.
5. Prepare features for machine learning.
6. Train a Random Forest Regression model.
7. Evaluate the model using regression metrics.
8. Integrate the analysis workflow into a Streamlit dashboard.
9. Deploy the prototype as an interactive web application.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computing |
| Scikit-learn | Machine learning and model evaluation |
| Random Forest Regression | Solubility prediction |
| Plotly | Interactive visualizations |
| Streamlit | Interactive web application |
| Joblib | Model serialization and loading |

---

## 📁 Project Structure

```text
FoodProt-Lite/
│
├── app.py
├── requirements.txt
├── README.md
│
├── models/
│   └── functionality_model.pkl
│
└── venv/
```

*The virtual environment (`venv/`) is used for local development and should not be committed to the repository.*

---

## 🚀 Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/aqsaakanwal/FoodProt-Lite.git
cd FoodProt-Lite
```

### 2. Create a Virtual Environment

Python 3.12 is recommended for the development environment.

**Windows PowerShell:**

```powershell
py -3.12 -m venv venv
```

### 3. Install Dependencies

```powershell
.\venv\Scripts\python.exe -m pip install -r requirements.txt
```

### 4. Run the Application

```powershell
.\venv\Scripts\python.exe -m streamlit run app.py
```

The application will be available locally at:

```text
http://localhost:8501
```

---

## 🧪 Research Scope and Limitations

FoodProt-Lite is an exploratory educational prototype. Its current scope has several limitations:

- The demonstration dataset contains 250 synthetic records.
- Synthetic observations do not represent actual laboratory measurements.
- Model performance has not been validated against independent experimental datasets.
- The reported regression metrics are specific to the demonstration dataset.
- Predictions should not be used as a substitute for laboratory testing or scientific validation.

### Future Research Directions

Potential future improvements include:

- Integration of experimentally measured plant protein datasets.
- Expansion of protein sources and functional property measurements.
- Evaluation using independent experimental datasets.
- Comparison of alternative regression algorithms.
- Improved model interpretability.
- Investigation of processing–structure–function relationships.
- Development of evidence-based predictive workflows.

---

## 🌍 Live Application

Explore the interactive prototype:

**[Launch FoodProt-Lite](https://foodprot-lite-a5gddtlqp7bbku8atrlg85.streamlit.app/)**

**[View Source Code on GitHub](https://github.com/aqsaakanwal/FoodProt-Lite)**

---

## 👩‍💻 Author

**Aqsa Kanwal**  
Food Science & Technology | Computational Food Science | Plant Protein Research | Machine Learning

GitHub: [@aqsaakanwal](https://github.com/aqsaakanwal)

---

## 📜 Disclaimer

FoodProt-Lite is an independent educational and research-oriented prototype developed for learning, computational exploration, and demonstration purposes.

It is not affiliated with the official FoodProt project, and its synthetic dataset and model outputs should not be considered experimentally validated scientific findings.
