# Demand-Planning-and-Forecasting-using-Statistical-Methods-in-Excel

This project uses historical sales from (Dataset source: https://github.com/Anshuman-1106/Coffee-Sales) to answer a purchasing question: 

**How much stock should we plan for to meet demand while keeping shortages low?** 

I use sales from March to December 2024 to develop four methods for forecasting total daily drink sales. I test them on the same recorded sales dates from January to March 2025.

| **Forecasting method** | **How it works** |
|---|---|
| **7-day moving average** | Averages sales from the seven most recent recorded sales days. |
| **Simple exponential smoothing** | Gives more weight to recent sales. |
| **Weekday-adjusted moving average** | Adjusts the moving average for weekday patterns, such as higher sales on Fridays. |
| **Regression** | Uses the day of the week and recent sales to predict demand. |
