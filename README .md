# Task 4 – Unveiling the Android App Market

## Objective
Comprehensive analysis of the Google Play Store ecosystem using app metadata and user reviews.

## Tech Stack
Python, Pandas, NumPy, Matplotlib, Seaborn, VADER, Plotly, Jupyter Notebook

## Required Dataset Files
Download the classic Google Play Store dataset from Kaggle:
- `googleplaystore.csv`
- `googleplaystore_user_reviews.csv`

Place both CSV files in the same folder as the notebook.

## Analysis Included
- Data loading and initial inspection
- Data cleaning and type conversion
- Missing values and duplicate removal
- App distribution by category
- Rating distribution and average rating by category
- Size vs installs analysis
- Free vs paid analysis
- Paid-app price distribution
- Conservative estimated revenue by category
- VADER sentiment analysis
- Sentiment by app category
- Interactive Plotly visualisation
- Developer-focused insights
- Final recommendations

## How to Run
1. Install dependencies:
   `pip install pandas numpy matplotlib seaborn nltk plotly`
2. Download both CSV files from the Kaggle dataset.
3. Put both CSV files beside the notebook.
4. Open the notebook in Jupyter Notebook/JupyterLab.
5. Run **Kernel → Restart & Run All**.

## Important Revenue Note
Estimated revenue uses the minimum displayed install count multiplied by listed price. It is not actual revenue and does not account for platform fees, taxes, refunds, discounts or in-app purchases.

## Dataset Source
The classic Google Play Store Apps dataset is publicly available on Kaggle and includes both app metadata and user-review files.
