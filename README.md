# CrimeSense – Machine Learning-Based Crime Classification and Pattern Analysis

## Project Overview
CrimeSense is a data science and machine learning project focused on analyzing historical crime records, identifying patterns, and classifying reported offence categories. It uses Python for data preparation, exploratory data analysis, visualization, model training, and evaluation.

## Objectives
- Explore historical crime records.
- Identify crime patterns across time and locations.
- Visualize crime categories and trends.
- Train and compare machine learning classification models.
- Evaluate models using accuracy, precision, recall, and F1-score.

## Dataset
The existing notebook currently uses the Chicago Crimes 2012–2017 dataset. A migration to a newer crime dataset is a separate next step; the notebook's data-loading code and feature names must be updated and tested before describing the new dataset as integrated.

## Technologies
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Jupyter Notebook / Google Colab

## Project Structure
```text
CrimeSense/
├── Code/
│   └── Detective_Intelligence.ipynb
├── Workflow/
│   └── Detective Intelligence Workflow Infographic.png
└── README.md
```

## Workflow
1. Load the crime dataset.
2. Inspect and clean the data.
3. Perform exploratory data analysis.
4. Engineer relevant time and location features.
5. Prepare training and testing datasets.
6. Train classification models.
7. Compare model performance using appropriate evaluation metrics.

## Machine Learning
The notebook explores classification algorithms including:
- Logistic Regression
- Decision Tree
- Random Forest
- Gradient Boosting

Model performance must be measured on held-out data. No accuracy target is guaranteed, and metrics should only be published after the updated dataset and pipeline have been executed.

## Responsible Use
CrimeSense is an educational analysis of reported historical records. It does not identify suspects, predict individual criminal behaviour, or determine that a person or location is dangerous. Historical patterns should not be treated as proof of future criminal activity.

## Author
**Ajay Vasudevan**  
B.Sc. Data Science Student | Aspiring Data Scientist | AI & GenAI Enthusiast
