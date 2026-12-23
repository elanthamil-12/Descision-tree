# 🎓 Student Result Predictor (Random Forest + Gradio)

A beginner-friendly Machine Learning notebook that predicts whether a student will **Pass** or **Fail** based on their **Study Hours** and **Attendance (%)**. Built with **scikit-learn**, **Pandas**, **Matplotlib**, and **Gradio**, it also inspects bootstrap samples and visualizes every individual decision tree inside the Random Forest.

## ✨ Features

- **Random Forest Classification:** Trains a `RandomForestClassifier` (`n_estimators=3`, `criterion='gini'`, `max_depth=2`, `bootstrap=True`, `random_state=0`) on student study hours and attendance data.
- **Bootstrap Sample Inspection:** Displays the exact bootstrapped DataFrame subsets (`estimators_samples_`) used to train each tree in the forest.
- **Decision Tree Visualization:** Plots all 3 individual decision trees using `sklearn.tree.plot_tree` and `matplotlib`.
- **Interactive Gradio Web App:** Includes a slider-based web interface (`share=True`) to test live predictions for any combination of study hours and attendance.

## 🛠️ Tech Stack

- **Machine Learning:** `scikit-learn` (`RandomForestClassifier`, `plot_tree`)
- **Data Handling:** `pandas`
- **Visualization:** `matplotlib`
- **Frontend UI:** `gradio` (`gr.Interface`)

## 📊 Sample Dataset

| study_hours | Attendance | result |
| :---: | :---: | :---: |
| 1 | 40 | 0 (Fail) |
| 2 | 80 | 0 (Fail) |
| 3 | 80 | 1 (Pass) |
| 4 | 40 | 1 (Pass) |
| 5 | 80 | 0 (Fail) |
| 6 | 40 | 1 (Pass) |

## 🚀 Getting Started

### 1. Prerequisites
- Python 3.8+ or Google Colab

### 2. Installation

Install the required libraries:

```bash
pip install pandas matplotlib scikit-learn gradio
