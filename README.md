# Customer Churn Prediction — MLP & Distributed Computing

**ICMS Sydney | Deep Learning & Distributed Computing**  

---

## Project Overview

The project builds a deep learning model to predict customer churn for retail businesses. Using a Multilayer Perceptron (MLP) trained on 440,882 customer records, the system identifies customers at risk of leaving before they churn.

---

## Business Problem

Retail businesses lose customers silently without early warning. By the time churn is detected, it is too late to act. This system predicts churn probability per customer so retention teams can intervene before customers leave. It costs 5x more to acquire a new customer than to retain an existing one, making early churn detection one of the highest-value applications of machine learning in retail.

---

## Model

| Component | Detail |
|-----------|--------|
| Model type | Multilayer Perceptron (MLP) |
| Framework | TensorFlow / Keras |
| Input features | 11 (after preprocessing) |
| Hidden layer 1 | 64 neurons, ReLU activation |
| Hidden layer 2 | 32 neurons, ReLU activation |
| Output layer | 1 neuron, Sigmoid activation |
| Optimiser | Adam |
| Loss function | Binary Crossentropy |
| Epochs | 20 |
| Batch size | 32 |
| Total parameters | 2,881 |

---

## Dataset

- **Source:** Kaggle — Muhammad Shahid Azeem, Customer Churn Dataset
- **Training records:** 440,882
- **Test records:** 64,374
- **Features:** Age, Tenure, Support Calls, Payment Delay, Total Spend, Subscription Type, Contract Length
- **Target:** Churn (1 = Left, 0 = Stayed)

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| Apache Spark | Distributed data processing engine |
| PySpark | Python API for distributed operations |
| Google Colab | Cloud notebook environment |
| TensorFlow / Keras | Deep learning model |
| Google Drive | Cloud dataset storage |
| Matplotlib / Seaborn | Visualisation |
| Scikit-learn | Evaluation metrics and train/test split |

---

## Results

| Metric | Score |
|--------|-------|
| Accuracy | 99.87% |
| Precision | 99.89% |
| Recall | 99.95% |
| F1 Score | 99.92% |

**Confusion Matrix**

|  | Predicted: Stay | Predicted: Churn |
|--|-----------------|-----------------|
| **Actual: Stay** | 9,786 ✓ | 53 ✗ |
| **Actual: Churn** | 24 ✗ | 49,976 ✓ |

24 missed churners out of 50,000 real churners — 99.95% of all actual churn was caught.

---

## Project Structure

```
customer-churn-prediction/
│
├── customer_churn_mlp.ipynb        # Main Colab notebook
├── Customer_Churn_Report.docx      # One page project report
├── Customer_Churn_Final_Deck.pptx  # Presentation slides
├── data/
│   └── customer_churn_dataset-training-master.csv
└── README.md
```

---

## How to Run

1. Open `customer_churn_mlp.ipynb` in Google Colab
2. Upload `customer_churn_dataset-training-master.csv` to the Colab files panel
3. Run all cells in order from Cell 1 to Cell 11
4. Cell 1 installs PySpark — this may take 1–2 minutes on first run
5. Training takes approximately 5–7 minutes for 20 epochs

---

## Pipeline Summary

```
Raw CSV (440,882 rows)
    ↓
PySpark — load, clean, encode, scale, split 80/20
    ↓
NumPy conversion (PySpark → Keras bridge)
    ↓
MLP training — 20 epochs, Adam, Binary Crossentropy
    ↓
Evaluation — Accuracy, Precision, Recall, F1, Confusion Matrix
    ↓
Output — churn probability per customer
```

---

*Customer Churn Prediction | MLP | ICMS Sydney*
