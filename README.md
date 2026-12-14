# Iris Flower Classification Using Machine Learning

## Project Overview

This project focuses on classifying Iris flowers into three different species using supervised Machine Learning algorithms.

The classification is performed using physical measurements of Iris flowers with Python and Scikit-learn.

## Objective

To develop and evaluate Machine Learning models that can accurately predict the species of an Iris flower based on its measurements.

## Dataset

The Iris dataset contains 150 samples belonging to three species:

- Setosa
- Versicolor
- Virginica

**Features:**
- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

**Target:** Species

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Machine Learning Algorithms

Two supervised Machine Learning algorithms were implemented:

1. Logistic Regression
2. Decision Tree Classifier

## Project Workflow

1. Importing required libraries
2. Loading the dataset
3. Exploratory Data Analysis (EDA)
4. Data preprocessing
5. Data visualization
6. Correlation analysis
7. Splitting data into training and testing sets
8. Model training
9. Model prediction
10. Model evaluation
11. Model comparison

## Model Performance

Both models achieved the following results on the test dataset:

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 93.33% | 93.33% | 93.33% | 93.33% |
| Decision Tree | 93.33% | 93.33% | 93.33% | 93.33% |

## Project Structure

```text
Datheon-ML-Data-Science-Internship/
│
├── DATA/
│   └── iris.csv
│
├── notebooks/
│   └── Iris_Classification.ipynb
│
├── .gitignore
└── README.md
```

## How to Run the Project

1. Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

2. Navigate to the project directory:

```bash
cd Datheon-ML-Data-Science-Internship
```

3. Install the required libraries:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

4. Open Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `notebooks/Iris_Classification.ipynb` and run the cells.

## Conclusion

This project demonstrates how supervised Machine Learning algorithms can be used to solve a multi-class classification problem.

Both Logistic Regression and Decision Tree achieved 93.33% accuracy, demonstrating effective classification of Iris flower species.

The project provided practical experience in data analysis, visualization, model training, prediction, and performance evaluation.