# Demand Planning and Forecasting using Statistical Methods in Excel

This project has not completed, I will come back to this later

This project uses historical sales from (Dataset source: https://github.com/Anshuman-1106/Coffee-Sales) to answer a purchasing question: 

**How much stock should we plan to meet demand while keeping shortages low?** 

I use sales from March to December 2024 to develop four methods for forecasting total daily drink sales. I test them on the same recorded sales dates from January to March 2025.

| **Forecasting method** | **How it works** |
|---|---|
| **1. Moving average** | Averages sales from the seven most recent recorded sales days. |
| **2. Exponential smoothing** | Gives more weight to recent sales. |
| **3. Seasonal index** | Adjusts the moving average for weekday patterns, such as higher sales on Fridays. |
| **4. Regression** | Uses the day of the week and recent sales to predict demand. |

# Study Note

Let $`y_t`$ be the actual sales in period $`t`$, and let $`\hat{y}_{t+1}`$ be the forecast for the next period.
