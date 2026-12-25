# Hotel_Booking__Preprocessing
# Hotel Booking Data – Cleaning, EDA & Preprocessing

A hands-on learning project focused on exploring, cleaning and preparing hotel booking data using Python.

> **Current scope:** Data understanding, data cleaning, exploratory data analysis (EDA), feature engineering and preprocessing. This repository does not present a completed predictive model.

## Objective

The goal is to work through a real-world tabular dataset, understand common data-quality challenges, investigate patterns in hotel bookings and prepare the data for future machine-learning study.

## Topics covered

- Inspecting dataset shape, data types and summary statistics
- Investigating missing values and choosing imputation strategies
- Detecting and removing exact duplicate rows
- Exploring categorical and numerical features
- Analysing distributions, skewness and kurtosis
- Using histograms, boxplots, bar plots and other visualisations
- Investigating unusual guest counts and ADR values
- Creating features such as arrival date, total persons and agent presence
- Separating features from the target variable
- Performing a stratified train/test split
- Applying `StandardScaler` and `OneHotEncoder` through `ColumnTransformer`

## Tools and libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- scikit-learn

## Repository structure

```text
hotel-booking-data-preprocessing/
├── data/
│   └── README.md
├── Hotel_Booking_Preprocessing_Annotated.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

The raw dataset is not included in this repository. Place `hotel_bookings.csv` in the working directory before running the notebook. Add the dataset's original source URL and its usage/licence details here before publishing.

## How to run

1. Clone or download this repository.
2. Install the required libraries:

   ```bash
   pip install -r requirements.txt
   ```

3. Place `hotel_bookings.csv` in the notebook's working directory.
4. Open `Hotel_Booking_Preprocessing_Annotated.ipynb` in Jupyter Notebook or JupyterLab.
5. Run the cells from top to bottom.

## Important notes

- Cleaning decisions are exploratory and should be justified with domain context.
- Unusual values are not automatically errors. For example, high ADR values may represent legitimate premium bookings.
- Features that reveal information recorded after the booking outcome should not be used for a prediction made at booking time.
- The preprocessing transformer is fitted on the training data and then applied to the test data.
- This is a learning project. Model training, comparison and evaluation will be explored separately after studying those concepts.

## Current learning status

Currently learning data cleaning, EDA, feature engineering and preprocessing. Classification algorithms and model evaluation are planned as future learning topics.

## Future improvements

- Revisit and justify all missing-value and outlier decisions.
- Move imputation into a scikit-learn pipeline to learn imputation values from training data only.
- Review feature availability based on the intended prediction time.
- After learning model training, create a separate notebook for classification and evaluation.

## Author

Learning project created as part of my journey in Python, data analysis and machine learning.
