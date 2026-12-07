# Cinema Audience Forecasting

I worked on this for my Machine Learning Practice project. The goal was to predict daily audience counts for each theatre in the Kaggle challenge.

I started by looking at how attendance changes by weekday and from one theatre to another. The notebook explores eight CSVs, including BookNow visits and bookings, CinePOS sales, theatre details, and calendar data. The final model uses BookNow visits, calendar features, and theatre type and area.

## What I tried

I started with average-attendance baselines, then tried linear regression, LightGBM, Random Forest, and Gradient Boosting. My last Gradient Boosting model used 16 features, including weekend flags, theatre-level attendance summaries, and rolling averages over the last 7, 14, and 30 observations during training.

The notebook records a validation RMSLE of **0.620** and a submission score of **0.36** for that run. I used a random 80/20 split and computed some attendance summaries before splitting. To get a better estimate for future dates, I’d hold out a later date range and build those summaries using only the training period.

## Run the notebook

Open [`cinema_audience_forecasting_ml.ipynb`](cinema_audience_forecasting_ml.ipynb) in a Kaggle notebook with the competition data attached. The CSV paths point to `/kaggle/input/`. If you run it elsewhere, update the paths to point to your copy of the data.

The model experiments are switched off in the saved notebook. Set `RUN_MODEL_8 = True` to run the last Gradient Boosting experiment and write `submission.csv` with `ID` and `audience_count` columns.
