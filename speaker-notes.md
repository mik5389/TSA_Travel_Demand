# Speaker Notes: TSA Travel Demand

Use this as a prompt sheet, not a script. The deck is visual on purpose, so say the main sentence for each slide and add detail only when it helps.

## TSA Travel Demand

- “I am forecasting daily U.S. air travel demand using the total number of people TSA screened at airport checkpoints.”
- “The goal is to see how closely a forecast can match the actual daily passenger total.”

## The Data

- “This is 2,880 daily observations from January 2019 through November 2026.”
- “The average across the full data is about 2.08 million people per day.”
- “Because there are no missing dates, it works well as a daily time series.”

## Busiest and Quietest Airport Days

- “The busiest observed day was November 30, 2025: the Sunday after Thanksgiving, with about 3.13 million people screened.”
- “The quietest days were during the COVID shutdown. April 14, 2020 had only about 113,000 people.”
- “The high days cluster around Thanksgiving, summer, and early December, which makes logical sense for travel.”

## COVID Impact

- “COVID caused a structural break, not just a normal seasonal dip.”
- “The daily average fell from 2.32 million in 2019 to 0.93 million in 2020, about a 60 percent drop.”
- “I use 2022 onward for the models because that better represents the current travel environment.”

## Weekday and Time of Year Comparison

- “Friday and Sunday are usually busiest, while Tuesday is usually quieter.”
- “June and July are the heaviest months. January is the quietest.”
- “A Tuesday in January is not really comparable to a Sunday in July, so both patterns matter for forecasting.”

## Repeating Patterns in Data

- “This series is not strictly stationary because its typical level changes by weekday and time of year.”
- “The ACF asks how related today is to earlier days. The spike at lag 7 shows that the same weekday last week matters.”
- “The PACF checks which lags still matter after accounting for the days between. It also supports testing a seven-day lag.”
- “These plots did not select the winner; they helped decide which models made sense to try.”

## How to talk about the model statistics

- “MAE and RMSE tell me forecast accuracy, so lower is better.”
- “The small row below each graph describes that model’s forecast series: its mean, its variance, and its lag-1 covariance.”
- “Mean is the average forecast level. Variance shows how much the forecasts spread out. Lag-1 covariance shows how closely one forecast moves with the next day’s forecast.”
- “I do not use those three numbers alone to choose the model. I use them to connect the forecasts back to the time-series concepts we covered in class.”

## Random Walk

- “This baseline says tomorrow will be the same as today.”
- “Its RMSE is 379,679, the worst result, because it ignores both weekday and seasonal patterns.”
- “Its forecast mean is 2.467 million, with variance 0.104 million squared and lag-1 covariance 0.032 million squared.”

## Seven Day Seasonal Naive

- “This uses the actual total from the same weekday one week earlier.”
- “It is much better than the random walk because it picks up the weekly rhythm, but it misses the time-of-year pattern.”
- “Its RMSE is 242,966. Forecast mean is 2.466 million, variance is 0.104, and lag-1 covariance is 0.032.”

## MA One and MA Two

- “These models adjust using recent forecast errors rather than directly matching a calendar date.”
- “Their RMSE values are about 299,000 and 297,000, so a second error term made only a small difference.”
- “Their forecast variances are low, around 0.05 million squared. That tells us the forecasts are smoother, but smoother did not mean more accurate.”

## AR One

- “AR(1) uses yesterday’s passenger count.”
- “Yesterday is related to today, but it may be a different type of travel day, like a Saturday versus a Sunday.”
- “Its RMSE is 321,728, so one day of memory is not enough.”

## AR Seven

- “AR(7) can use the previous week, including the same weekday last week.”
- “Its RMSE drops to 207,001, which is a major improvement and matches what the ACF and PACF suggested.”
- “That shows the seven-day pattern is real and useful.”

## ARMA One One

- “ARMA(1,1) uses yesterday plus one recent forecast error.”
- “Its RMSE is 293,802, so it is still missing the important weekly calendar pattern.”

## ARMA Seven One and Seven Two

- “These models combine the weekly lag with recent forecast errors.”
- “ARMA(7,2) is the best ARMA model at 188,883 RMSE, but it only improves on ARMA(7,1) by 623.”
- “Their forecast means are both about 2.460 million, with variances around 0.074 million squared.”

## Annual Seasonal Naive

- “This model uses the passenger volume from 364 days ago, or exactly 52 weeks ago.”
- “That compares the same weekday at roughly the same time of year, like a Friday near Christmas with last year’s Friday near Christmas.”
- “It has the lowest MAE, 90,052, and the lowest RMSE, 144,634, so this is my selected model.”
- “Its forecast mean is 2.483 million, variance is 0.111 million squared, and lag-1 covariance is 0.037 million squared.”

## Selected Model

- “The annual seasonal-naive model was both the simplest and the most accurate model I tested.”
- “Its RMSE is about 44,000 lower than the best ARMA model, which is about 23 percent better.”
- “The reason it wins is calendar alignment: 364 days is 52 weeks, so it preserves weekday and season.”

## Residual Diagnostics

- “Residuals are actual passengers minus predicted passengers.”
- “They are centered around zero, so there is not a strong overall high or low bias.”
- “The Forecast-Error ACF still has some short-term pattern, meaning the model does not explain every day-to-day change.”
- “That is expected because it has no weather, cancellation, or disruption data.”

## 45 Day Forecast

- “The line is the 45-day forecast. The blue band is a 95 percent prediction interval based on past errors.”
- “The range is not a guarantee; it gives a realistic idea of uncertainty around an individual day.”
- “When new TSA data is released, I can enter the actual number and see how close the forecast was.”

## Conclusion

- “The selected model is the 364-day annual seasonal-naive forecast.”
- “Its typical percentage error was 3.85 percent, or about 90,052 people per day.”
- “For a typical post-COVID day of about 2.37 million passengers, that is a useful forecast using only previous TSA totals.”
- “The clearest future improvement would be adding weather, official holidays, school breaks, and major disruptions.”

## Quick answers for likely questions

- **Why 364 instead of 365 days?** 364 is exactly 52 weeks, so the day of the week stays the same.
- **Why did a simple model beat ARMA?** Calendar timing was the strongest signal in this data, and the simple model matched it directly.
- **Does 3.85 percent mean the forecast is perfect?** No. It is the typical percentage miss over the held-out year; unusual days can still be farther off.
- **Why exclude 2020 and 2021 from model training?** COVID changed the level of travel suddenly, so those years are not representative of normal current travel patterns.

## Added report-figure slides

### Modeling Period

- “This figure starts in 2022, which is the post-COVID period used for modeling.”
- “The 2020–21 disruption is intentionally excluded so that the models reflect the current demand pattern.”

### Training and Test Periods

- “I trained each model through November 19, 2025, then held out the next 365 days.”
- “That gives every model the same full year of unseen data for a fair comparison.”

### Forecast Check

- “I also compared the annual seasonal-naive forecast with the first observed week after the forecast began.”
- “Most dates were very close. Thanksgiving was the important exception, which makes sense because holiday travel can be unusually variable.”
