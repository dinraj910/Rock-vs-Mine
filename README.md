
# 🪨 Rock vs Mine Prediction using Sonar Data ⛏️

<a href="https://colab.research.google.com/github/dinraj910/Rock-vs-Mine/blob/main/Rock_vs_Mine.ipynb" target="_parent"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a>

Welcome to the **Rock vs Mine Prediction** project! 🚢💣

This repository demonstrates how to use machine learning to classify sonar signals as either a **rock** or a **mine** using the [Sonar dataset](https://archive.ics.uci.edu/ml/datasets/connectionist+bench+(sonar,+mines+vs.+rocks)).

---

## 📊 Project Overview

- **Goal:** Predict whether an object detected by sonar is a **mine** (dangerous) or a **rock** (harmless).
- **Dataset:** Sonar signals bounced off objects at various angles, with 60 features per sample.
- **ML Approach:** Supervised classification using **Logistic Regression** (see notebook for code).
- **Platform:** Developed and tested in **Google Colab** for easy reproducibility.

---

## 🚀 How It Works

1. **Data Loading & Exploration:**
   - Load the sonar data (`sonar.all-data.csv`) with pandas.
   - Explore the shape and class distribution.
2. **Preprocessing:**
   - Split features and labels.
   - Train-test split (90% train, 10% test, stratified).
3. **Model Training:**
   - Train a Logistic Regression classifier.
4. **Evaluation:**
   - Check accuracy on both training and test data.
5. **Prediction:**
   - Input new sonar readings to predict if the object is a mine or a rock.

---

## 📁 Files

- `sonar.all-data.csv` — The sonar dataset used for training and testing.
- `Rock_vs_Mine.ipynb` — Main Colab notebook with all code and results.
- `README.md` — Project documentation (this file).

---

## 🛠️ Usage

1. **Clone the repository:**
   ```bash
   git clone https://github.com/dinraj910/Rock-vs-Mine.git
   ```
2. **Open the notebook in Colab:**
   - Click the Colab badge above or open `Rock_vs_Mine.ipynb` in [Google Colab](https://colab.research.google.com/).
3. **Upload the dataset:**
   - Upload `sonar.all-data.csv` to your Colab session.
4. **Run all cells:**
   - Follow the code and markdown explanations in the notebook.

---

## 🧑‍💻 Example Code Snippet

```python
import pandas as pd
import numpy as np
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score

data = pd.read_csv("/content/sonar.all-data.csv", header=None)
X = data.drop(columns=60, axis=1)
y = data[60]
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.1, stratify=y, random_state=1)
model = LogisticRegression()
model.fit(X_train, y_train)
print("Accuracy on test data:", accuracy_score(model.predict(X_test), y_test))
```

---

## 📈 Example Results

- **Accuracy:** ~85-90% (varies by run)
- **Sample Prediction:**
  - Input: `[0.0298, 0.0615, ..., 0.0073]`
  - Output: `Mine` 💣 or `Rock` 🪨

---

## 🤖 Technologies Used

- Python 🐍
- Pandas, NumPy
- Scikit-learn
- Google Colab

---

## 🌊 Applications

- Underwater object detection
- Naval mine detection
- Sonar signal analysis

---

## 🙌 Acknowledgements

- [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/connectionist+bench+(sonar,+mines+vs.+rocks)) for the dataset
- Open-source ML community

---

## 📬 Contact

For questions or collaboration, reach out via [GitHub Issues](https://github.com/dinraj910/Rock-vs-Mine/issues)!

---

*Made with ❤️ by dinraj910*
