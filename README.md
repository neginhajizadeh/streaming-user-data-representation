# Streaming User Data Representation

A Python-based data analysis project exploring how different feature representations and distance measures affect user similarity in a streaming platform dataset.

## Overview

This project investigates the impact of data representation, feature scaling, and distance metrics on user similarity analysis.

The analysis focuses on numerical attributes, weekly viewing profiles, and genre preferences.

## Key Objectives

- Data inspection, cleaning, and preprocessing.
- Comparing raw and standardized Euclidean distances.
- Investigating Euclidean and Mahalanobis distances.
- Comparing Euclidean and cosine distances for weekly viewing profiles.
- Evaluating Jaccard and Hamming distances for genre preferences.
- Measuring nearest-neighbor segment agreement.

## Methods and Technologies

**Languages and Libraries**
- Python
- NumPy
- Pandas
- SciPy
- Matplotlib
- Jupyter Notebook

**Distance Measures**
- Euclidean Distance
- Mahalanobis Distance
- Cosine Distance
- Jaccard Distance
- Hamming Distance

## Repository Structure

```text
streaming-user-data-representation/
├── notebooks/
│   └── Part_B_Analysis.ipynb
├── report/
│   ├── Data_Representation_Report.docx
│   └── Data_Representation_Report.pdf
├── README.md
├── requirements.txt
└── .gitignore
```

## How to Run

1. Clone this repository.
2. Install the required Python packages:

```bash
pip install -r requirements.txt
```

3. Obtain the dataset separately and place it in the appropriate local data directory.
4. Open the Jupyter Notebook and run the cells from top to bottom.

**Note:** The dataset is not included in this repository.

## Academic Context

This project was completed as part of the Statistical Data Analysis course at Shiraz University.

**Topic:** Data Representation  
**Program:** M.Sc. in Computer Engineering – Data Science

## Disclaimer

This repository presents an academic coursework project for educational and portfolio purposes.