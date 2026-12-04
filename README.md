# Traffic Volume Prediction

A group project for ENGR 1330 at Texas Tech University. We analyzed hourly vehicle counts at three junctions (November 2015 to June 2017, 43,776 rows) and built a separate prediction model for each junction.

## What's in the notebook

- Literature review on predictive traffic modeling
- Exploratory data analysis: summary statistics, outlier flags, correlations and plots
- Polynomial regression (degree 3) for Junctions 1 and 2
- Trend and daily-cycle (harmonic) regression for Junction 3
- A Tkinter desktop window that predicts traffic with an uncertainty range, and can add new observations and retrain

## Results (random 70/30 split)

| Junction | Model | Test RMSE | Test R² |
|---|---|---|---|
| 1 | Hour only | 20.31 | 0.207 |
| 1 | Year, month, hour, date | 12.63 | 0.693 |
| 2 | Hour only | 6.80 | 0.131 |
| 2 | Year, month, hour | 4.68 | 0.589 |

## How to run

1. Install the libraries: `pip install pandas numpy matplotlib seaborn scikit-learn ipython jupyter`
2. Put `Traffic data.csv` in the same folder as the notebook.
3. Open `Traffic_Project.ipynb` in Jupyter and run the cells in order.

The app opens in a desktop window, so it needs to run on your own computer rather than a hosted notebook. Adding an observation in the app changes `Traffic data.csv`.

## Limitations

The models rely on time patterns, so they can't anticipate accidents, severe weather or construction.

## Team

- Cesar Villarruel
- Vance Waldron
- Jasper Carpenter
