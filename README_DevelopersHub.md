# 🤖 AI/ML Engineering Internship — DevelopersHub Corporation

**Due Date:** 26th June, 2026
**Tasks Completed:** 3 out of 6 (Task 1, Task 3, Task 4)

---

## 📁 Repository Structure

```
DevelopersHub_AIML_Internship/
│
├── Task1_Iris_EDA/
│   ├── task1_iris_eda.ipynb
│   ├── task1_scatter.png
│   ├── task1_pairplot.png
│   ├── task1_histograms.png
│   ├── task1_boxplots.png
│   └── task1_correlation.png
│
├── Task3_Heart_Disease_Prediction/
│   ├── task3_heart_disease.ipynb
│   ├── task3_eda.png
│   ├── task3_correlation.png
│   ├── task3_confusion_matrix.png
│   ├── task3_roc_curve.png
│   └── task3_feature_importance.png
│
├── Task4_Health_Chatbot/
│   └── task4_health_chatbot.ipynb
│
├── requirements.txt
└── README.md
```

---

## ✅ Task 1: Exploring and Visualizing the Iris Dataset

**Objective:** Learn how to load, inspect, and visualize a dataset to understand data trends and distributions.

**Dataset:** Iris Dataset (via Seaborn)

**Models Applied:** None — pure exploratory data analysis (EDA)

**Key Steps:**
- Loaded dataset using pandas, inspected shape/columns/head
- Generated summary statistics with `.info()` and `.describe()`
- Created scatter plots and pairplots to show feature relationships
- Created histograms to show value distributions
- Created box plots to identify outliers per species

**Key Findings:**
- Petal length and petal width are very strongly correlated (~0.96)
- Setosa species is clearly separable from the other two species
- Very few outliers — the dataset is clean and well-balanced (50 samples/species)

---

## ✅ Task 3: Heart Disease Prediction

**Objective:** Build a model to predict whether a person is at risk of heart disease based on health data.

**Dataset:** Heart Disease UCI Dataset

**Models Applied:** Logistic Regression, Decision Tree

**Key Steps:**
- Cleaned the dataset (handled missing values, removed duplicates)
- Performed EDA on age, cholesterol, and target distribution
- Trained and compared Logistic Regression vs Decision Tree classifiers
- Evaluated using Accuracy, ROC-AUC, and Confusion Matrix
- Analyzed feature importance to identify key risk predictors

**Key Findings:**
- Both models significantly outperform random guessing (ROC-AUC > 0.5)
- Chest pain type, max heart rate, and number of major vessels are top predictors
- Logistic Regression gave more stable, interpretable probability outputs

---

## ✅ Task 4: General Health Query Chatbot (Prompt Engineering)

**Objective:** Create a chatbot that answers general health questions using an LLM, with safety filters.

**Tools:** Hugging Face Inference API (Mistral-7B-Instruct, free tier — no paid API key required)

**Key Steps:**
- Designed a system prompt to make the chatbot friendly, concise, and safety-aware
- Implemented a keyword-based safety filter that intercepts emergency queries
  *before* they reach the LLM
- Tested with example queries (sore throat, paracetamol safety, sleep tips)
- Tested emergency-query handling (chest pain / breathing difficulty)
- Built an interactive command-line chat loop

**Key Findings:**
- Prompt engineering alone can effectively shape tone and safety behavior without fine-tuning
- Pre-LLM keyword filtering is more reliable for emergency detection than depending on the model alone
- Every response includes a clear medical disclaimer

---

## 🛠️ How to Run

```bash
# 1. Clone the repo
git clone https://github.com/YOUR_USERNAME/DevelopersHub_AIML_Internship.git
cd DevelopersHub_AIML_Internship

# 2. Install dependencies
pip install -r requirements.txt

# 3. Launch Jupyter and open any task notebook
jupyter notebook
```

> **Recommended:** Run notebooks in Google Colab for zero-setup execution (all datasets load via public URLs or Seaborn).

---

## 👨‍💻 Author

**Ahmed**
AI/ML Engineering Intern @ DevelopersHub Corporation
🔗 LinkedIn: *[Your LinkedIn Profile]*
🐙 GitHub: *[Your GitHub Profile]*

---

## 🏷️ Tags

`Python` `Machine Learning` `EDA` `Classification` `Prompt Engineering` `LLM` `Hugging Face` `scikit-learn` `Internship` `DevelopersHub`
