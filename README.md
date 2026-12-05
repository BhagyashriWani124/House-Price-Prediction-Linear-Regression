# 🏡 House Price Prediction Using Linear Regression

A beginner-friendly Machine Learning project that predicts median house values using **Linear Regression** and the California Housing dataset.

This project demonstrates a complete basic machine learning workflow, from data exploration and visualization to model training, prediction, and evaluation.

---

## 📌 Project Overview

House price prediction is a regression problem in which a machine learning model learns relationships between housing characteristics and house values.

In this project, a Linear Regression model is trained using the California Housing dataset provided by Scikit-learn.

The project covers:
- Loading and understanding a real-world dataset.
- Exploratory Data Analysis (EDA).
- Data visualization and correlation analysis.
- Feature and target separation.
- Training and testing data splitting.
- Linear Regression model training.
- Prediction and model evaluation.

## 🎯 Project Objectives

- Understand the basic workflow of supervised machine learning.
- Explore housing data and identify important features.
- Build a Linear Regression model using Scikit-learn.
- Evaluate model performance using standard regression metrics.
- Understand the limitations of a basic regression model.

## 📊 Dataset Information

**Dataset:** California Housing Dataset

**Source:** Scikit-learn built-in dataset.

| Property | Description |
|---|---|
| Total records | 20,640 |
| Input features | 8 |
| Target variable | MedHouseVal |
| Problem type | Supervised Learning |
| ML task | Regression |

The dataset includes features such as median income, housing age, average rooms, population, and geographical coordinates.

**Note:** The target variable `MedHouseVal` is measured in units of $100,000.

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas – Data manipulation
- NumPy – Numerical operations
- Matplotlib – Data visualization
- Seaborn – Statistical visualization
- Scikit-learn – Machine Learning

## 📁 Project Structure

```text
House-Price-Prediction-Linear-Regression/
│
├── task1_ml_linear_regression.ipynb
├── Project Report.pdf
├── README.md
└── .gitignore
```

## ⚙️ Installation and Setup

Follow these steps to run the project on your computer.

### 1. Install Python

Install Python 3.10 or later from:

https://www.python.org/downloads/

During installation on Windows, select **Add Python to PATH**.

### 2. Clone the Repository

Open a terminal and run:

```bash
git clone https://github.com/BhagyashriWani124/House-Price-Prediction-Linear-Regression.git
```

### 3. Navigate to the Project Folder

```bash
cd House-Price-Prediction-Linear-Regression
```

### 4. Create a Virtual Environment (Recommended)

For Windows:

```bash
python -m venv venv
```

Activate it:

```bash
venv\Scripts\activate
```

For macOS/Linux:

```bash
python3 -m venv venv
source venv/bin/activate
```

### 5. Install Required Libraries

Run:

```bash
python -m pip install --upgrade pip
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

## ▶️ How to Run the Project

### Option 1: Using Jupyter Notebook

1. Make sure your virtual environment is activated.
2. Start Jupyter Notebook:

```bash
jupyter notebook
```

3. Open `task1_ml_linear_regression.ipynb`.
4. Select **Run → Run All Cells**.
5. Wait for the cells to execute and review the outputs, graphs, and evaluation results.

### Option 2: Using Visual Studio Code

1. Open the cloned project folder in VS Code.
2. Install the Python and Jupyter extensions if they are not already installed.
3. Open `task1_ml_linear_regression.ipynb`.
4. Select the Python interpreter from your virtual environment.
5. Select or install the required Jupyter kernel.
6. Click **Run All** to execute the notebook.

**Note:** The California Housing dataset is fetched through Scikit-learn. An internet connection may be required the first time it is downloaded.

## 🔄 Machine Learning Workflow

1. **Data Loading:** Load the California Housing dataset.
2. **Data Exploration:** Inspect records, columns, data types, and statistical summaries.
3. **EDA:** Analyze distributions and correlations using visualizations.
4. **Preprocessing:** Separate input features (`X`) and target (`y`).
5. **Data Splitting:** Divide the dataset into 80% training and 20% testing data.
6. **Model Training:** Train a Linear Regression model using the training dataset.
7. **Prediction:** Generate predictions on unseen test data.
8. **Evaluation:** Measure model performance using MAE, RMSE, and R².

## 📈 Model Evaluation Results

The model was evaluated using the test dataset.

| Evaluation Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | 0.5332 |
| Root Mean Squared Error (RMSE) | 0.7456 |
| R² Score | 0.5758 |

### Understanding the Results

- **MAE:** The average absolute prediction error is approximately 0.5332 in the dataset's target units.
- **RMSE:** The root mean squared prediction error is approximately 0.7456 in the dataset's target units.
- **R² Score:** The model explains approximately 57.58% of the variation in the test-set house values.

These results provide a baseline for further model improvement. The R² score should not be interpreted as prediction accuracy.

## 🔍 Future Improvements

- Experiment with other regression algorithms.
- Perform feature engineering.
- Compare model performance.
- Apply hyperparameter tuning.
- Explore techniques to improve prediction performance.

## 📄 Project Report

The project report is available in the repository as `Project Report.pdf`.

It provides additional details about the methodology, implementation, evaluation, and conclusion.

## 👩‍💻 Author

**Bhagyashri Ganesh Wani**

GitHub: [BhagyashriWani124](https://github.com/BhagyashriWani124)

---

⭐ If you find this project useful for learning basic Machine Learning, feel free to explore the notebook and experiment with the model.

## License

This project is licensed under the MIT License.
See the LICENSE file for details.

