# Seth Pearson

1.1 
<img width="1129" height="975" alt="Screenshot 2026-12-06 235445" src="https://github.com/user-attachments/assets/80b0ef58-bf83-4255-9676-f1a633dbe2e4" />
1.2 
The 30-day plot shows a repeating weekly pattern where order volume goes up and down depending on the day. The yearly plot hides this because the longer time period makes the weekly changes look smaller compared to the overall upward trend.
2.3 - Best Baseline

The seasonal naive prediction won with an MAE of 8.99. It had an advantage because it used the same weekday from the previous week, allowing it to account for the repeating weekly pattern that the average prediction and regular naive prediction missed.

 3.2 - Why Regression Lost

My linear regression scored 14.58, while the naive prediction scored 14.25. Regression lost because it only looks at time and the overall upward trend. It cannot recognize the repeating weekly pattern because it was not given information about the days of the week. The 30-day graph shows these repeating changes, which explains why the simple naive prediction performed slightly better.

 4.2 - Finding the Ceiling

My weekday regression scored 6.59, which is only 0.59 above the expected 6.0. This means the model is already close to the limit of what it can predict. Most of the remaining error comes from random noise that cannot be predicted.

## Week 7 Forecasting Results

| Prediction Method | Mean Absolute Error (MAE) |
|---|---:|
| Average | 28.59 |
| Naive | 14.25 |
| Seasonal Naive | 8.99 |
| Linear Regression | 14.58 |
| Weekday Regression | 6.59 |

The weekday regression had the lowest error at 6.59.
