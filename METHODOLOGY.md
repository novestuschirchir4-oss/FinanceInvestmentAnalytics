# Methodology and Analytical Framework

## Overview

This document explains the analytical methodologies, financial theories, and modelling frameworks applied across each sheet of the portfolio workbook. It is intended to serve as a companion reference for recruiters, hiring managers, and finance professionals reviewing the portfolio.

---

## 1. Financial Statement Analysis

### Approach
Historical financial statements (FY2019-FY2023) are extracted verbatim from SEC EDGAR 10-K filings. Three statements are modelled: Income Statement, Balance Sheet, and Cash Flow Statement. All three are linked — changes in the Income Statement flow into the Balance Sheet and Cash Flow statement automatically through Excel formula chains.

### Common Size Analysis
Every margin (Gross, EBIT, EBITDA, Net, FCF) is expressed as a percentage of revenue, enabling direct cross-company and cross-period comparability regardless of absolute size differences between companies (e.g. Apple at $383bn revenue vs Coca-Cola at $46bn).

### Horizontal Analysis
Year-over-year growth rates are computed by formula: =(Current Year - Prior Year) / Prior Year. This identifies acceleration or deceleration in revenue, profitability, and cash generation.

### Vertical Analysis
Each balance sheet line item is expressed as a percentage of Total Assets, and each income statement line as a percentage of Revenue, enabling structural comparison across companies of different sizes.

---

## 2. Ratio Analysis

### Profitability Ratios
- **Gross Margin:** Measures pricing power and cost of production efficiency. Higher is better. Apple's 44% gross margin reflects premium pricing and high-margin services revenue.
- **EBITDA Margin:** Removes D&A and non-cash charges to measure underlying operational cash generation. Used widely for inter-company comparison.
- **ROE (DuPont):** Return on Equity = Net Margin x Asset Turnover x Financial Leverage. High ROE can reflect genuine profitability or financial leverage.
- **ROIC:** Measures how efficiently a company deploys all invested capital (debt + equity), removing the distortion of leverage from ROE.

### Liquidity Ratios
- **Current Ratio:** Current Assets / Current Liabilities. Apple's ratio below 1.0 does not signal distress — Apple's negative CCC and $30bn cash position mean it can fund obligations easily.
- **Quick Ratio:** Removes inventories (least liquid current asset) from the numerator. More conservative liquidity measure.

### Leverage Ratios
- **Interest Coverage:** EBIT / Interest Expense. Apple's 29x coverage vs JPMorgan's 0.76x reflects fundamentally different business models — bank interest expense includes funding costs on customer deposits, not financial distress.
- **Net Debt / EBITDA:** Widely used by credit analysts and private equity as the primary leverage metric. Sub-3.0x generally considered investment grade.

### Efficiency Ratios
- **Cash Conversion Cycle (CCC):** DSO + DIO - DPO. Measures the number of days a company's cash is tied up in the operating cycle. Apple's negative CCC (-68 days) means Apple collects from customers and holds their cash for nearly 70 days before paying its own suppliers — an extraordinary competitive advantage.
- **Asset Turnover:** Revenue / Total Assets. Higher values indicate more revenue generated per dollar of assets deployed.

### Market Valuation Ratios
- **EV/EBITDA:** Enterprise Value (market cap + debt - cash) divided by EBITDA. Preferred over P/E for cross-border and cross-leverage comparisons as it is capital-structure neutral.
- **FCF Yield:** FCF / Market Cap. Equivalent to the earnings yield but using cash rather than accounting earnings — arguably a more reliable valuation anchor.

---

## 3. DCF Valuation Model

### Framework: Free Cash Flow to Firm (FCFF)
FCFF is the cash flow available to all capital providers (both debt and equity holders) after reinvestment. It is computed as:

```
FCFF = Operating Cash Flow - Capital Expenditures
```

This is then discounted at the Weighted Average Cost of Capital (WACC).

### WACC Calculation
```
WACC = Ke x We + Kd x (1 - t) x Wd
```

Where:
- Ke = Cost of Equity via CAPM: Rf + Beta x ERP
- Kd = Pre-tax cost of debt from 10-K notes
- t  = Effective corporate tax rate from 10-K
- We, Wd = Market-value weights

### Discounting Convention
Mid-year discounting is applied (discount periods of 0.5, 1.5, 2.5, 3.5, 4.5) to reflect the assumption that cash flows arrive throughout the year rather than entirely at year-end. This produces a more conservative and accurate valuation.

### Terminal Value
Gordon Growth Model (perpetuity growth):
```
Terminal Value = FCFF_final x (1 + g) / (WACC - g)
```

The terminal growth rate (g) is set at 3.0% as the base case, consistent with long-run nominal GDP growth for developed market companies.

### Sensitivity Analysis
A 7x5 sensitivity table is constructed showing intrinsic value at every combination of WACC (8.0% to 11.0%) and terminal growth rate (2.0% to 4.0%). All cells in the sensitivity table are Excel formulas — changing any input (e.g. updating the FCFF projection) causes the entire table to recalculate.

---

## 4. Credit Risk Analytics

### Altman Z-Score Model (1968)
Developed by Professor Edward Altman, the Z-Score combines five financial ratios using discriminant analysis to classify companies into Safe, Grey, or Distress zones:

```
Z = 1.2*X1 + 1.4*X2 + 3.3*X3 + 0.6*X4 + 1.0*X5
```

Note: The model was originally designed for manufacturing companies. For financial institutions (JPMorgan), the score is flagged as not meaningful (N/M) as the balance sheet structure of a bank differs fundamentally from an industrial company.

### Piotroski F-Score
A 9-point scoring system evaluating profitability, leverage/liquidity, and operating efficiency signals. Scores of 7-9 indicate a financially strong company; 0-2 indicate weakness.

### Coverage Ratios
Multiple coverage ratios are computed to simulate the credit assessment a commercial bank lending officer or bond rating analyst would perform before extending credit:
- Interest Coverage: Can earnings service interest payments?
- Debt Service Coverage: Can operating cash flows service total debt obligations?
- FCF to Total Debt: Is the company generating enough free cash to retire debt?

---

## 5. Forensic Accounting — Beneish M-Score

### Background
The Beneish M-Score (1999) uses eight financial ratios to estimate the probability that a company has manipulated its reported earnings. An M-Score above -2.22 indicates a company is more likely to be a manipulator.

### Eight Variables
1. **DSRI (Days Sales Receivable Index):** Rising AR relative to sales signals potential revenue inflation.
2. **GMI (Gross Margin Index):** Deteriorating gross margins create incentives to manipulate.
3. **AQI (Asset Quality Index):** Increasing off-balance-sheet assets relative to total assets.
4. **SGI (Sales Growth Index):** High-growth companies face pressure to maintain trajectories.
5. **DEPI (Depreciation Index):** Slowing depreciation rate inflates earnings.
6. **SGAI (SG&A Index):** Disproportionate SG&A growth signals efficiency deterioration.
7. **TATA (Total Accruals to Total Assets):** High accruals relative to assets signal earnings management. This is the most powerful predictor.
8. **LVGI (Leverage Index):** Rising leverage creates debt-covenant incentives to manipulate.

### Earnings Quality
Three supplementary metrics are computed:
- **OCF / Net Income:** Ratio above 1.0 indicates earnings are backed by real cash flows (high quality).
- **FCF / Net Income:** Similar measure using free cash flow.
- **Accruals Ratio:** (NI - OCF) / Total Assets. Lower accruals indicate higher earnings quality.

---

## 6. FP&A Methodology

### Budget Construction
The budget is constructed bottom-up:
1. Prior year (FY2022) actuals serve as the base
2. Analyst-defined growth assumptions are applied as Excel input cells
3. Budget figures are then computed by formula: =Prior Year x (1 + Growth Rate)
4. This means changing any growth assumption updates the entire budget automatically

### Variance Analysis
All variance calculations are formula-driven:
- Dollar Variance: = Actual - Budget
- Percentage Variance: = (Actual - Budget) / ABS(Budget)
- Year-to-date figures: = Annual x 0.75 (representing Q1-Q3)

### KPI Dashboard
Six key performance indicators are surfaced with formula-driven status flags. The status cell uses an IF formula: if variance is within 5% of budget, the cell displays "ON TRACK", otherwise "OFF TARGET". This is a simplified version of the traffic-light KPI dashboards used in CFO offices.

---

## 7. Treasury and Working Capital Management

### Cash Conversion Cycle
The CCC measures the days between a company paying for inputs and receiving cash from customers:

```
CCC = DSO + DIO - DPO
```

Where:
- DSO = 365 / (Revenue / Accounts Receivable) — days to collect from customers
- DIO = 365 / (COGS / Inventories) — days inventory sits before sale
- DPO = 365 / (COGS / Accounts Payable) — days to pay suppliers

A negative CCC (as Apple achieves) means the company is funded by its suppliers — a powerful competitive advantage.

### Net Debt
```
Net Debt = Long-Term Debt - Cash & Equivalents
```

A negative net debt position (net cash) means the company has more cash than debt — the company could theoretically repay all its debt immediately.

---

## 8. Portfolio Analytics

### Return Calculation
Annual returns are computed as price appreciation:
```
Annual Return = (Price_end - Price_start) / Price_start
```

Dividends are excluded for simplicity (price return only). Total return would add dividend yield.

### Risk Metrics
- **Sharpe Ratio:** (Portfolio Return - Risk-Free Rate) / Portfolio Standard Deviation. Measures risk-adjusted return. Above 0.5 is generally considered acceptable; above 1.0 is strong.
- **Sortino Ratio:** Similar to Sharpe but penalises only downside volatility. More appropriate for asymmetric return distributions.
- **Beta:** Measures portfolio sensitivity to market movements. Beta of 0.88 means the portfolio moves 88% as much as the market on average.
- **Value at Risk (VaR, 95%):** The maximum expected loss over one month with 95% confidence, assuming normally distributed returns. VaR = -1.645 x Monthly Standard Deviation.
- **Maximum Drawdown:** The largest peak-to-trough decline over the measurement period.

### Correlation Matrix
The 5x5 correlation matrix shows return correlations between all company pairs. Lower correlation between holdings is beneficial for diversification — two assets that move independently reduce portfolio-level volatility without sacrificing expected return.

---

## 9. Macroeconomic Framework

### Context Integration
Macroeconomic indicators are tracked alongside company financial data to provide analytical context:
- Rising interest rates (2022-2023) compress equity multiples and raise WACC — directly impacting the DCF intrinsic value
- USD strength vs KES affects East African investors' returns on US-denominated assets
- Oil prices directly drive ExxonMobil's revenue and profitability

### Derived Indicators
The following are computed by Excel formula from the macro inputs:
- **Real Interest Rate:** = Federal Funds Rate - CPI Inflation. Negative real rates (2020-2022) created inflationary pressures and drove equity market gains.
- **Yield Curve Spread:** = 10-Year Treasury Yield - Federal Funds Rate. Negative spread (inverted yield curve in 2022-2023) has historically preceded recessions.
- **KES Depreciation:** Year-over-year change in USD/KES rate. The Kenyan shilling depreciated 25.7% in 2023, significantly eroding USD-denominated returns for Kenyan investors.

---

## References

Altman, E.I. (1968). Financial Ratios, Discriminant Analysis and the Prediction of Corporate Bankruptcy. *Journal of Finance*, 23(4), 589-609.

Beneish, M.D. (1999). The Detection of Earnings Manipulation. *Financial Analysts Journal*, 55(5), 24-36.

Damodaran, A. (2024). Equity Risk Premiums: Determinants, Estimation and Implications. *NYU Stern Working Paper*. Retrieved from pages.stern.nyu.edu/~adamodar

Fama, E.F. & French, K.R. (1992). The Cross-Section of Expected Stock Returns. *Journal of Finance*, 47(2), 427-465.

Piotroski, J.D. (2000). Value Investing: The Use of Historical Financial Statement Information to Separate Winners from Losers. *Journal of Accounting Research*, 38, 1-41.

Ross, S.A., Westerfield, R.W. & Jordan, B.D. (2022). *Fundamentals of Corporate Finance* (13th ed.). McGraw-Hill.

Koller, T., Goedhart, M. & Wessels, D. (2020). *Valuation: Measuring and Managing the Value of Companies* (7th ed.). McKinsey & Company / Wiley.
