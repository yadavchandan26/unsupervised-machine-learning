# Unsupervised Machine Learning

A practical learning repository focused on **unsupervised learning**, with a customer-segmentation exercise using the Mall Customers dataset and the K-Means clustering algorithm.

## Project: Mall Customer Segmentation

The notebook explores whether customers can be grouped based on characteristics such as annual income and spending score. The goal is to discover groups in the data without using pre-existing target labels.

### Dataset

The project uses the Mall Customers dataset (`Mall_Customers.csv`). The notebook removes the `CustomerID` column, converts the gender category into a numeric value, and scales the features before clustering.

### Workflow

1. Load the Mall Customers dataset with Pandas.
2. Inspect and prepare the customer features.
3. Drop the identifier column (`CustomerID`).
4. Encode `Gender` as numeric values.
5. Standardise the features with `StandardScaler`.
6. Apply `KMeans` clustering.
7. Visualise customer groups using annual income and spending score.

## Project structure

```
.
├── mall_customer/
│   ├── data/
│   │   └── Mall_Customers.csv
│   └── notebook collection/
│       └── Untitled.ipynb
└── notebook_collection/
    ├── Mall_Customers.csv
    └── mall.ipynb
```

The repository contains a main K-Means notebook and a separate customer-data copy for experimentation.

## Requirements

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

## Run

From the repository root:

```bash
git clone https://github.com/yadavchandan26/unsupervised-machine-learning.git
cd unsupervised-machine-learning
jupyter notebook
```

Open `notebook_collection/mall.ipynb` and run the cells in order. Ensure the CSV file is available at the relative path used in the notebook.

## Tech Stack

Python · Jupyter Notebook · Pandas · NumPy · Matplotlib · Seaborn · scikit-learn

## Author

**Yadav Chandan** · [GitHub](https://github.com/yadavchandan26)

This repository is part of my practice with clustering and unsupervised machine-learning techniques.