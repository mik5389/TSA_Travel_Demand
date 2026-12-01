# Speaker Notes: Forecasting U.S. Air Travel Demand

These are prompts, not a script. The presentation itself stays visual and short.

## Title

- “I am forecasting daily U.S. airport travel using TSA checkpoint totals.”
- “The question is: how close can a forecast get to the actual number screened?”

## The data

- “There are 2,880 daily observations from January 2019 through November 2026.”
- “The series has no gaps, which is useful for a time-series forecast.”
- “The yearly chart immediately shows that COVID needs separate treatment.”

## Interesting days

- “The largest day is Sunday after Thanksgiving 2025: about 3.13 million people.”
- “That makes sense because people are returning from Thanksgiving trips.”
- “The other top days cluster around summer, Thanksgiving, and early December.”
- “The lowest days are during the COVID shutdown.”
- “Click through a couple of years if time allows.”

## Patterns

- “Friday and Sunday are usually busiest. Tuesday is quieter.”
- “Summer is busier than January.”
- “A Sunday in July is not comparable to a Tuesday in January.”
- “Those calendar patterns are the central feature of this data.”

## Why 2022 onward?

- “COVID created a structural break. The usual travel level and variation changed suddenly.”
- “That was not normal seasonality, so I did not train a normal-travel forecast on it.”
- “I used 2022 onward because it better represents current travel behavior.”

## Stationarity, ACF, and PACF

- “Stationary roughly means the data stays around one level with similar spread and no repeating calendar pattern.”
- “Our data is not strictly stationary because weekday, month, and holiday patterns repeat.”
- “ACF asks how similar today is to earlier days. The repeating spikes at 7 days show the same weekday last week matters.”
- “PACF asks whether a lag still adds information after the days in between are considered. Lag 7 still did.”
- “These plots did not choose the winner. They told me which models were reasonable to test.”

## Error scores

- “MAE is the average number of passengers by which a forecast misses.”
- “RMSE gives more weight to a very bad miss.”
- “Lower is better, and every model faced the same held-out year.”

## Each model

Use the slide’s three bullets: what it does, why it was tried, and whether it fit.

- Random walk: “It is the basic baseline. It ignores the calendar and had the worst RMSE.”
- 7-day seasonal-naive: “It sees the weekly pattern but not the yearly pattern.”
- MA(1) and MA(2): “They use recent mistakes, but short-term errors are not the main story here.”
- AR(1): “Yesterday is not always comparable because the weekday can be different.”
- AR(7): “This was a large improvement because it includes last week’s same weekday.”
- ARMA(1,1): “It still misses the key weekly structure.”
- ARMA(7,1): “Weekly information plus a recent surprise worked well.”
- ARMA(7,2): “It was the best ARMA model, but only a tiny improvement over ARMA(7,1).”
- Annual seasonal-naive: “It uses 364 days ago, or 52 weeks ago. It matches weekday and time of year, and it wins.”

## Comparison

- “The final RMSE is 144,634 versus 188,883 for the best ARMA model.”
- “That is about 44,000 fewer RMSE points, or about 23% lower.”
- “More complicated did not automatically mean more accurate.”

## Diagnostics

- “The errors center around zero, so there is no obvious overall high or low bias.”
- “Lag 1 is still noticeable, so some short-term information remains unexplained.”
- “Weather, cancellations, and one-off events are not in this model.”

## Forecast

- “The line is the 45-day forecast.”
- “The blue band is a 95% prediction interval based on past errors.”
- “Before presenting, I can add newly released TSA actuals to the checker.”

## Conclusion

- “The winning model was simple but calendar-aware.”
- “It worked because U.S. travel repeats strong weekly and yearly patterns.”
- “Its average percentage error was 3.85% on a held-out year.”
