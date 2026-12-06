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

### 1. Moving Average

The moving average forecasts the next sales count by taking the mean/average of the \(n\) most recent sales observations. Each observation receives equal weight. This provides a simple baseline for assessing whether the other methods improve the forecast.

$$
\hat{y}_{t+1} = \frac{1}{n}\sum_{i=0}^{n-1} y_{t-i}
$$

Here, $n$ is the window size.

### 2. Exponential Smoothing

This method updates the forecast by combining the latest actual sales with the forecast for that same period. The smoothing factor $\alpha$ determines how much weight goes to the latest actual sales.

$$
\hat{y}_{t+1} = \alpha y_t + (1-\alpha)\hat{y}_t,
\qquad 0 < \alpha \leq 1
$$

Here, $`y_t`$ is the actual sales count for period $`t`$, and $`\hat{y}_t`$ is the forecast for that period, and $`\hat{y}_{t+1}`$ is the updated forecast for the next period.

- $\alpha$ close to $0$ makes the forecast change slowly because the previous forecast gets most of the weight.
- $\alpha = 0.5$ gives equal weight to the latest actual sales and the previous forecast.
- $\alpha$ close to $1$ makes the forecast respond quickly because the latest actual sales get most of the weight.
- $\alpha = 1$ makes the next forecast equal the latest actual sales count.

I exclude $\alpha = 0$ because it would keep the forecast constant.

### 3. Seasonal Index

This method checks whether sales tend to be higher or lower on particular weekdays. I calculate a factor for each weekday from the **2024 sales data** and apply it to the moving-average forecast.

$$
S_d = \frac{\text{Average sales on weekday } d}{\text{Average sales across all recorded days}}
$$

$$
\hat{y}_{t+1} = B_{t+1} \times S_{d(t+1)}
$$

Here, $B_{t+1}$ is the moving-average forecast and $S_{d(t+1)}$ is the index for the weekday being forecast. 

$S_{d(t+1)}$ is non-negative, can only be zero or positive. 
- $S_{d(t+1)} > 1$ raises the forecast.
- $S_{d(t+1)} < 1$ lowers the forecast.
- $S_{d(t+1)} = 1$ leaves the forecast unchanged.

### 4. Regression

This method checks whether the latest recorded sales count and the weekday help predict sales. I use the **2024 sales data** to estimate how much each input contributes to the forecast.

$$
\hat{y}_{t+1} = \beta_0 + \beta_1 y_t + \gamma_{d(t+1)},
\qquad \gamma_{\mathrm{Monday}} = 0
$$

Here, $y_t$ is the latest recorded sales count, $\beta_0$ is the forecast for Monday when the latest sales count is zero, and $\gamma_{d(t+1)}$ is the adjustment for the weekday being forecast.

$\beta_1$ shows how the forecast changes for each additional drink sold in the previous recorded period, holding the weekday fixed.

- $\beta_1 > 0$ means higher previous sales raise the forecast.
- $\beta_1 < 0$ means higher previous sales lower the forecast.
- $\beta_1 = 0$ means previous sales have no effect on the forecast.

$\gamma_{d(t+1)}$ compares the forecast for that weekday with Monday, holding the previous sales count fixed.

- $\gamma_{d(t+1)} > 0$ gives a higher forecast than Monday.
- $\gamma_{d(t+1)} < 0$ gives a lower forecast than Monday.
- $\gamma_{d(t+1)} = 0$ gives the same forecast as Monday.
