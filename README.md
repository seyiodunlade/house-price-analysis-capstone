# House Price Analysis & Prediction — Capstone Project

An end-to-end data science capstone project analysing housing price data to uncover key drivers of property value and build a predictive model for house prices.

---

## Project Overview

This project answers the question:
> *"What factors drive house prices, and how can buyers, sellers, and agents make better pricing decisions?"*

---

## Repository Structure

```
house-price-analysis-capstone/
│
├── README.md                    # Project documentation
├── Housing.csv                  # Raw dataset (545 rows, 13 features)
├── housing_prices.ipynb         # Jupyter Notebook (full analysis)
├── House_Price_Capstone.pptx    # Presentation slides
└── housing_prices.twbx          # Tableau dashboard workbook
```

> ⚠️ **Important:** Keep `Housing.csv` and `housing_prices.ipynb` in the same directory. The notebook loads the dataset using a relative path (`pd.read_csv('Housing.csv')`).

---

## Dataset

| Attribute | Details |
|---|---|
| Source | Housing.csv (included in repo) |
| Rows | 545 |
| Original Features | 13 |
| Engineered Features | 2 (`total_rooms`, `amenity_score`) |
| Target Variable | `price` |

**Features include:** area, bedrooms, bathrooms, stories, parking, mainroad, guestroom, basement, hotwaterheating, airconditioning, prefarea, furnishingstatus

---

## Project Workflow

```
1. Data Loading & Inspection
2. Data Cleaning
   - Missing value check
   - Encoding binary columns (yes/no → 1/0)
   - Ordinal encoding (furnishingstatus)
   - Outlier detection & treatment (IQR method)
3. Exploratory Data Analysis (EDA)
   - Price distribution
   - Correlation matrix
   - Price by amenities
   - Area vs Price scatter
   - Furnishing status analysis
4. Feature Engineering
   - total_rooms = bedrooms + bathrooms
   - amenity_score = sum of 5 binary amenity features
5. Model Building
   - Linear Regression (baseline + optimised)
   - 10-Fold Cross Validation
   - Log transformation of target variable
6. Insights & Recommendations
```

---

## Key Findings

- **Area** is the strongest predictor of price (correlation: 0.54)
- **Bathrooms** outperform bedrooms as a price driver (0.52 vs 0.36)
- **Air conditioning** delivers the highest amenity premium (+43%)
- **87% of high-priced houses** do not have unusually large areas — amenities matter more than size alone
- **Model R²:** 0.725 on test set | CV R²: 0.635 (10-fold)

---

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python (Pandas, NumPy) | Data cleaning & wrangling |
| Matplotlib & Seaborn | Data visualisation |
| Scikit-learn | Machine learning model |
| Tableau | Interactive dashboard |
| Jupyter Notebook | Analysis environment |
| PowerPoint | Presentation |

---

## How to Run

1. Clone the repository
```bash
git clone https://github.com/seyiodunlade/house-price-analysis-capstone.git
cd house-price-analysis-capstone
```

2. Install dependencies
```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

3. Launch the notebook
```bash
jupyter notebook housing_prices.ipynb
```

4. Open the Tableau dashboard
- Open `housing_prices.twbx` in Tableau Desktop or Tableau Public

---

## Deliverables

- ✅ Jupyter Notebook (.ipynb)
- ✅ Cleaned Dataset (.csv)
- ✅ Tableau Dashboard (.twbx)
- ✅ Presentation Slides (.pptx)

---

## Author

**Oluwaseyi Franklyn Odunlade**  
Banking Professional | Data Science Diplomat  
[LinkedIn](https://www.linkedin.com/in/oluwaseyi-oluwaseyi-784a66191) | seyiodunlade1@gmail.com  
[GitHub](https://github.com/seyiodunlade)
