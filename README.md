# House Price Prediction

This project explores a housing dataset and builds regression models to predict house prices from property characteristics. The analysis is implemented in `analysis.ipynb`, with generated charts stored in `charts/` and a PDF summary in `summary.pdf`.

## Project Objective

The main goals of this project were to:

- Understand the structure and characteristics of the housing dataset.
- Identify the property features most strongly associated with house prices.
- Prepare categorical and numerical features for machine learning.
- Train and compare Linear Regression and Random Forest regression models.
- Select the best-performing model and summarize the business implications.

## Dataset

The project uses `Housing.csv`, a housing prices dataset containing 545 records and 13 columns.

### Target Variable

- `price`: House price

### Input Features

| Feature | Description |
|---|---|
| `area` | Property area |
| `bedrooms` | Number of bedrooms |
| `bathrooms` | Number of bathrooms |
| `stories` | Number of stories |
| `mainroad` | Whether the property connects to the main road |
| `guestroom` | Whether the property has a guest room |
| `basement` | Whether the property has a basement |
| `hotwaterheating` | Whether the property has hot-water heating |
| `airconditioning` | Whether the property has air conditioning |
| `parking` | Number of parking spaces |
| `prefarea` | Whether the property is in a preferred area |
| `furnishingstatus` | Furnished, semi-furnished, or unfurnished |

### Dataset Quality

- 545 rows and 13 columns
- No missing values
- No duplicate rows
- 6 integer columns and 7 categorical/object columns
- Price range: 1,750,000 to 13,300,000
- Average price: approximately 4,766,729

## Analysis Workflow

### 1. Data Loading and Exploration

The dataset was loaded with Pandas and inspected using:

- `head()` for sample records
- `info()` for schema and data types
- `describe()` for numerical statistics
- `shape` for dataset dimensions
- `isnull().sum()` for missing-value checks

The target variable (`price`) was separated from the input features.

### 2. Data Cleaning

The cleaning process included:

- Checking for missing values
- Removing duplicate rows
- Filling numerical missing values with the median, if any
- Filling categorical missing values with the mode, if any
- Applying one-hot encoding to categorical variables with `drop_first=True`

The dataset contained no missing values or duplicates, so the median/mode fallback steps did not change any records.

### 3. Feature Preparation

The cleaned dataset was divided into:

- `X`: All property features
- `y`: The `price` target

Categorical variables were converted into binary columns. The resulting encoded features included:

- `mainroad_yes`
- `guestroom_yes`
- `basement_yes`
- `hotwaterheating_yes`
- `airconditioning_yes`
- `prefarea_yes`
- `furnishingstatus_semi-furnished`
- `furnishingstatus_unfurnished`

### 4. Train-Test Split

The data was split with:

- 80% training data
- 20% testing data
- `random_state=42`

### 5. Model Training

Two regression models were trained:

1. **Linear Regression**
2. **Random Forest Regressor**
   - 200 estimators
   - `random_state=42`

## Model Results

The models were evaluated on the test set using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² score

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 970,043.40 | 1,324,506.96 | 0.6529 |
| Random Forest | 1,013,968.58 | 1,398,115.67 | 0.6133 |

### Best Model

**Linear Regression was selected as the final model** because it had:

- Lower MAE
- Lower RMSE
- Higher R² score

The selected model explains approximately **65% of the variation in house prices** on the test set.

## Key Findings

### Most Influential Features

Random Forest feature importance identified the following top features:

| Rank | Feature | Importance |
|---:|---|---:|
| 1 | `area` | 0.468535 |
| 2 | `bathrooms` | 0.152554 |
| 3 | `airconditioning_yes` | 0.060238 |
| 4 | `parking` | 0.057273 |
| 5 | `stories` | 0.057064 |
| 6 | `bedrooms` | 0.047370 |
| 7 | `furnishingstatus_unfurnished` | 0.036972 |
| 8 | `basement_yes` | 0.032176 |
| 9 | `prefarea_yes` | 0.028432 |
| 10 | `hotwaterheating_yes` | 0.018305 |

The strongest numeric correlations with price were:

- `area`: 0.536
- `bathrooms`: 0.518
- `stories`: 0.421
- `parking`: 0.384
- `bedrooms`: 0.366

The analysis shows that property size and bathroom count have the greatest influence, while amenities and location-related features also contribute meaningfully to price.

## Visualizations

The project generated three chart assets:

### Price Distribution

![Distribution of house prices](charts/price_distribution.png)

The price distribution is right-skewed: most properties are in the lower-to-middle price range, with fewer high-priced properties.

### Correlation Heatmap

![Correlation heatmap](charts/correlation_heatmap.png)

The heatmap shows the relationships among numerical and encoded features. `area`, `bathrooms`, `stories`, and `parking` are visibly associated with price.

### Actual vs Predicted Prices

![Actual versus predicted house prices](charts/actual_vs_predicted.png)

This chart compares test-set actual prices with Random Forest predictions. The points generally follow an upward trend, although prediction error increases for higher-priced homes.

> The notebook creates this chart using Random Forest predictions, while Linear Regression was selected as the final model based on the comparison metrics.

## Business Interpretation

The results suggest that real estate businesses should emphasize:

- Property area and usable size
- Number of bathrooms
- Parking availability
- Air conditioning
- Preferred-area status
- Additional amenities and stories

These factors can support more consistent pricing strategies and help marketing teams highlight the features that have the strongest effect on market value.

## Project Files

```text
Project-1/
├── Housing.csv
├── analysis.ipynb
├── summary.pdf
├── README.md
└── charts/
    ├── actual_vs_predicted.png
    ├── correlation_heatmap.png
    └── price_distribution.png
```

## Running the Analysis

The notebook requires Python and the following libraries:

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- Jupyter Notebook or JupyterLab

Example setup:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

Start Jupyter from the project directory:

```bash
jupyter notebook
```

Open `analysis.ipynb` and run the cells in order. The notebook expects `Housing.csv` to be in the same directory and writes generated charts to `charts/`.

## Limitations

- The dataset contains only 545 records.
- The analysis uses a single random train-test split.
- No cross-validation or hyperparameter tuning was performed.
- The selected Linear Regression model explains about 65% of the test-set variation, so there is still substantial unexplained price variation.
- The dataset does not include some potentially important real-world factors such as exact location coordinates, neighborhood quality, property age, and market timing.

## Conclusion

This project demonstrates a complete regression analysis workflow: loading and validating the dataset, cleaning and encoding features, training two models, evaluating them with standard metrics, visualizing relationships, and interpreting the results. Linear Regression provided the strongest test-set performance and was selected as the final model.
