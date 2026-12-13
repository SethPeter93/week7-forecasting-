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

# Seth Pearson



### Results Table

| Prediction Method | MAE |
|---|---:|
| Big neural network | 6.54 |
| Small neural network | 6.57 |
| Linear regression (weekday) | 6.59 |
| Seasonal naive | 8.99 |
| Naive baseline | 14.25 |
| Linear regression (time) | 14.58 |
| Network without weekday | 14.69 |
| Average baseline | 28.59 |

### 4.1 Did the neural network win?

The big neural network performed the best with an MAE of 6.54. However, it only improved by 0.05 compared to the linear regression model, which had an MAE of 6.59. Since the noise floor is around 6.4, this is a very small improvement. I would say the neural network technically won, but not by enough to make a major difference.

### 4.2 What actually made the difference?

The features given to the model mattered more than the model itself. The neural network with weekday information had an MAE of 6.57, while removing the weekday information increased the MAE to 14.69. The linear regression model also performed well when it had weekday information. This shows that having useful data is more important than simply choosing a more complicated model. In a real project, I would spend more time finding useful features before trying to build a bigger model.

### 4.3 When would you reach for the network?

I would use a neural network when working with complicated data that has patterns simpler models might struggle to recognize. For example, the CNN assignment worked well because images contain complicated visual patterns. However, this forecasting project had a repeating weekly pattern that linear regression could already recognize. This showed me that neural networks are not always necessary. Sometimes a simpler model can produce nearly the same results with less work.
