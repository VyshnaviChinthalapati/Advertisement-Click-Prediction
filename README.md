# Advertisement Click Prediction

A Machine Learning project that explores user characteristics and predicts whether a user is likely to purchase a product after viewing a social network advertisement.

## About the Project

This project focuses on understanding user behaviour using demographic information such as age, gender, and estimated salary.

The `Social_Network_Ads.csv` dataset is used to explore the relationship between user characteristics and purchase decisions.

## Objectives

- Explore and understand advertisement-related user data.
- Perform data preprocessing and exploratory data analysis.
- Visualize relationships between user attributes.
- Prepare numerical features for machine learning.
- Predict user purchase behaviour using the available dataset.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Dataset

**File:** `Social_Network_Ads.csv`

The dataset contains 400 records and the following columns:

| Column | Description |
|---|---|
| User ID | Unique user identifier |
| Gender | User gender |
| Age | User age |
| EstimatedSalary | Estimated annual salary |
| Purchased | Purchase outcome (0 or 1) |

**Target variable:** `Purchased`

## Project Workflow

1. Import required Python libraries.
2. Load the dataset.
3. Perform exploratory data analysis.
4. Visualize data using Seaborn.
5. Convert categorical data into numerical values.
6. Apply feature scaling.
7. Prepare data for machine learning.

## How to Run

Clone this repository:

```bash
git clone https://github.com/VyshnaviChinthalapati/Advertisement-Click-Prediction.git
```

Open the project folder:

```bash
cd Advertisement-Click-Prediction
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook Advertisement_click_prediction.ipynb
```

Run the notebook cells to explore the project.

## Repository Structure

```text
Advertisement-Click-Prediction/
│
├── Advertisement_click_prediction.ipynb
├── Social_Network_Ads.csv
├── README.md
├── requirements.txt
├── .gitignore
│
├── docs/
│   └── project-report.pdf
│
├── notebooks/
├── screenshots/
└── src/
```

## Author

**Vyshnavi Chinthalapati**

GitHub: [VyshnaviChinthalapati](https://github.com/VyshnaviChinthalapati)

---

*An academic Machine Learning project developed to explore data analysis and predictive modelling using Python.*
