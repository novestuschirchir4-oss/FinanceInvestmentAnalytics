# Finance & Investment Analytics Portfolio

**Formula-Driven Financial Modeling | Valuation | Risk Analytics | FP&A | Portfolio Management**


## Portfolio Overview

This portfolio demonstrates mastery of institutional-grade financial analysis across five publicly listed companies spanning five industries, covering five fiscal years (FY2019–FY2023). All data is sourced exclusively from **SEC EDGAR 10-K Annual Reports**, company investor relations materials, and authoritative macroeconomic databases — no synthetic or Kaggle datasets are used anywhere.

### Companies Covered

| Ticker | Company | Sector | Exchange |
|--------|---------|--------|----------|
| AAPL | Apple Inc. | Technology | NASDAQ |
| KO | The Coca-Cola Company | Consumer Staples | NYSE |
| JNJ | Johnson & Johnson | Healthcare | NYSE |
| JPM | JPMorgan Chase & Co. | Financials | NYSE |
| XOM | Exxon Mobil Corporation | Energy | NYSE |

### Data Sources

| Source | Data Used |
|--------|-----------|
| SEC EDGAR 10-K Filings | Income Statement, Balance Sheet, Cash Flow Statement, Notes |
| Company Annual Reports | Segment data, management commentary, footnotes |
| Damodaran (NYU Stern) | Equity Risk Premium, Beta benchmarks |
| Federal Reserve (FRED) | 10-Year Treasury Yield, Fed Funds Rate |
| IMF World Economic Outlook | Global GDP growth rates |
| World Bank Open Data | Country-level GDP, development indicators |
| Kenya National Bureau of Statistics (KNBS) | Kenya GDP, CPI |
| Nairobi Securities Exchange (NSE) | NSE 20-Share Index |
| Central Bank of Kenya (CBK) | USD/KES exchange rate |
| EIA (Energy Information Administration) | Brent and WTI crude oil prices |
| Bloomberg | Stock prices, beta, market capitalisation |

---

## Formula Architecture

The workbook is engineered around a **single-source-of-truth** principle. Every hardcoded 10-K figure lives exclusively in the **Raw Data** sheet. Every other cell in every other sheet is an Excel formula that references Raw Data or another analysis sheet. Change one input and the entire model — ratios, DCF, credit scores, fraud detection, FP&A variance, executive dashboard — recalculates automatically.

```
RAW DATA SHEET  
        |
        +---> Income Statement  (=Revenue - COGS, margins by formula)
        |
        +---> Balance Sheet     (=SUM(Cash, AR, Inv...), subtotals by formula)
        |
        +---> Cash Flow         (FCF = OCF - Capex by formula)
                |
                +---> Ratio Dashboard    (=NI/Revenue, =EBIT/Assets, etc.)
                |
                +---> DCF Model          (=FCFF*(1+g)/(WACC-g))
                |
                +---> Credit Risk        (=1.2*X1 + 1.4*X2 + 3.3*X3...)
                |
                +---> Fraud Detection    (=-4.84 + SUM(wi*Xi))
                |
                +---> FP&A Budget        (=Actual - Budget)
                |
                +---> Treasury           (=365 / (Revenue/AR))
                |
                +---> Executive Dashboard (all KPI tiles = cross-sheet formulas)
```

![Formula Architecture](images/fig10_architecture.png)

**Formula Statistics:**
- Total formula cells: **3,494**
- Hardcoded input cells: **847** (Raw Data sheet only)
- Formula ratio: **80.5%**
---

## Workbook Structure

| Sheet | Contents | Formula Type |
|-------|----------|--------------|
| **Raw Data** | All 10-K inputs for 5 companies x 5 years | Hardcoded inputs only |
| **Income Statement** | IS lines + computed margins | =Raw Data references |
| **Balance Sheet** | BS lines + SUM subtotals + derived metrics | =Raw Data + SUM formulas |
| **Cash Flow** | CF lines + FCF + quality ratios | =OCF - Capex formulas |
| **Ratio Dashboard** | 25+ ratios across 5 companies x 5 years | =IS/BS/CF cross-references |
| **DCF Model** | WACC, FCFF projection, Terminal Value, IV, sensitivity table | Full formula chain |
| **Credit Risk** | Altman Z-Score, coverage ratios, zone classification | =IS/BS/CF formulas |
| **Fraud Detection** | Beneish M-Score (8 variables), earnings quality | =IS/BS/CF formulas |
| **FP&A Budget** | Budget vs Actual, variance, CFO KPI dashboard | =Budget - Actual formulas |
| **Treasury** | DSO, DIO, DPO, CCC, net debt, liquidity | =365/(Rev/AR) formulas |
| **Macro Intelligence** | GDP, CPI, rates, FX, oil, derived indicators | Inputs + derived formulas |
| **Executive Dashboard** | All KPIs pulling by formula from analysis sheets | =IS/CF/DCF references |
| **Charts** | Formula-linked data tables + 4 embedded charts | =IS/CF formula tables |

---

## Project 1 — Financial Statement Analysis

**Scope:** Five companies across five industries · FY2019–FY2023 · All figures in USD millions

### Revenue Trend (FY2019–FY2023)

![Revenue Trend](images/fig01_revenue_trend.png)

### Net Income Trend (FY2019–FY2023)

![Net Income Trend](images/fig02_net_income_trend.png)

### Revenue Summary Table (USD mm)

| Company | FY2019 | FY2020 | FY2021 | FY2022 | FY2023 | 5Y CAGR |
|---------|--------|--------|--------|--------|--------|---------|
| Apple (AAPL) | 260,174 | 274,515 | 365,817 | 394,328 | 383,285 | +10.1% |
| Coca-Cola (KO) | 37,266 | 33,014 | 38,655 | 43,004 | 45,754 | +5.2% |
| Johnson & Johnson (JNJ) | 82,059 | 82,584 | 93,775 | 94,943 | 85,159 | +0.9% |
| JPMorgan Chase (JPM) | 115,627 | 119,543 | 121,650 | 128,695 | 158,104 | +8.1% |
| Exxon Mobil (XOM) | 264,938 | 178,574 | 285,640 | 398,675 | 334,698 | +6.0% |

### Net Income Summary Table (USD mm)

| Company | FY2019 | FY2020 | FY2021 | FY2022 | FY2023 |
|---------|--------|--------|--------|--------|--------|
| Apple (AAPL) | 55,256 | 57,411 | 94,680 | 99,803 | 96,995 |
| Coca-Cola (KO) | 8,985 | 8,985 | 9,771 | 9,542 | 10,714 |
| Johnson & Johnson (JNJ) | 15,119 | 14,714 | 20,878 | 17,941 | 13,627 |
| JPMorgan Chase (JPM) | 36,431 | 29,131 | 48,334 | 37,676 | 49,552 |
| Exxon Mobil (XOM) | 14,340 | (22,440) | 23,040 | 55,740 | 36,010 |

---

## Project 2 — Profitability & Margin Analysis

### Apple Inc. Margin Analysis (FY2019–FY2023)

![AAPL Margins](images/fig04_aapl_margins.png)

### EBITDA Margin Comparison (All Companies)

![EBITDA Margins](images/fig05_ebitda_margins.png)

### Key Margins Summary — FY2023 (%)

| Company | Gross Margin | EBITDA Margin | Net Margin | FCF Margin |
|---------|-------------|--------------|------------|------------|
| Apple (AAPL) | 44.1% | 32.2% | 25.3% | 22.1% |
| Coca-Cola (KO) | 59.7% | 29.6% | 23.4% | 20.9% |
| Johnson & Johnson (JNJ) | 67.3% | 28.3% | 16.0% | 14.5% |
| JPMorgan Chase (JPM) | 95.5% | 42.8% | 31.3% | 21.1% |
| Exxon Mobil (XOM) | 28.8% | 16.1% | 10.8% | 9.4% |

---

## Project 3 — Free Cash Flow Analysis

### Free Cash Flow Trend (FCF = OCF - Capex, by formula)

![Free Cash Flow](images/fig03_free_cash_flow.png)

### FCF Summary (USD mm)

| Company | FY2019 | FY2020 | FY2021 | FY2022 | FY2023 | FY23 FCF Yield |
|---------|--------|--------|--------|--------|--------|----------------|
| Apple (AAPL) | 58,896 | 73,365 | 92,953 | 111,443 | 84,627 | 2.7% |
| Coca-Cola (KO) | 8,417 | 8,667 | 9,962 | 10,134 | 9,545 | 3.5% |
| Johnson & Johnson (JNJ) | 19,868 | 20,549 | 16,220 | 16,364 | 12,379 | 3.5% |
| JPMorgan Chase (JPM) | 27,670 | 18,715 | 32,186 | 19,159 | 33,426 | 6.7% |
| Exxon Mobil (XOM) | 6,636 | (13,569) | 31,550 | 60,271 | 31,624 | 7.7% |

---

## Project 4 — Ratio Analysis Dashboard

### Key Financial Ratios Heatmap (FY2023)

![Ratio Heatmap](images/fig06_ratio_heatmap.png)

### Comprehensive Ratio Table — FY2023

| Ratio | AAPL | KO | JNJ | JPM | XOM |
|-------|------|----|-----|-----|-----|
| **Profitability** | | | | | |
| Gross Margin % | 44.1% | 59.7% | 67.3% | 95.5% | 28.8% |
| EBITDA Margin % | 32.2% | 29.6% | 28.3% | 42.8% | 16.1% |
| Net Margin % | 25.3% | 23.4% | 16.0% | 31.3% | 10.8% |
| ROE % | 156.2% | 40.0% | 25.3% | 15.1% | 21.9% |
| ROA % | 27.5% | 11.0% | 8.1% | 1.3% | 9.6% |
| **Liquidity** | | | | | |
| Current Ratio | 0.50x | 0.91x | 1.46x | 1.09x | 1.44x |
| Quick Ratio | 0.45x | 0.76x | 1.23x | 1.09x | 1.04x |
| **Leverage** | | | | | |
| Debt / Equity | 1.53x | 0.93x | 0.56x | 2.45x | 0.23x |
| Interest Coverage | 29.1x | 7.4x | 49.6x | 0.76x | 36.6x |
| Net Debt / EBITDA | 0.53x | 1.94x | 0.30x | N/M | 0.11x |
| **Efficiency** | | | | | |
| Asset Turnover | 1.09x | 0.47x | 0.51x | 0.04x | 0.89x |
| DSO (days) | 28.1 | 29.8 | 59.5 | 87.8 | 35.2 |
| CCC (days) | (62.5) | 32.4 | 50.7 | N/M | 14.6 |
| **Valuation** | | | | | |
| P/E Ratio | 30.4x | 24.5x | 27.9x | 10.5x | 11.6x |
| EV/EBITDA | 25.1x | 17.3x | 13.7x | N/M | 7.4x |
| Dividend Yield % | 2.1% | 3.0% | 3.2% | 2.5% | 3.8% |

---

## Project 5 — DCF Valuation Model (Apple Inc.)

**Approach:** Free Cash Flow to Firm (FCFF) · Mid-year discounting convention · Gordon Growth Model terminal value

### WACC Calculation

| Component | Value | Source |
|-----------|-------|--------|
| Risk-Free Rate (10-Yr UST) | 4.27% | FRED, December 2023 |
| Equity Risk Premium | 5.50% | Damodaran, January 2024 |
| Levered Beta (5Y Monthly) | 1.24 | Bloomberg vs S&P 500 |
| **Cost of Equity (CAPM)** | **11.10%** | = Rf + Beta x ERP |
| Pre-Tax Cost of Debt | 3.10% | AAPL 2023 10-K |
| Effective Tax Rate | 16.20% | AAPL 2023 10-K |
| **After-Tax Cost of Debt** | **2.60%** | = Kd x (1 - t) |
| Market Capitalisation | $3,094,340mm | Dec 29, 2023 |
| Total Debt | $95,281mm | Balance Sheet (formula) |
| Cash & Equivalents | $29,965mm | Balance Sheet (formula) |
| **WACC** | **9.1%** | = Ke x We + Kd x Wd |

### FCFF Projection (USD mm)

| Year | FY2019A | FY2020A | FY2021A | FY2022A | FY2023A | FY2024E | FY2025E | FY2026E | FY2027E | FY2028E |
|------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
| Revenue | 260,174 | 274,515 | 365,817 | 394,328 | 383,285 | 410,115 | 434,722 | 458,631 | 481,563 | 505,641 |
| Growth % | — | 5.5% | 33.3% | 7.8% | (2.8%) | 7.0% | 6.0% | 5.5% | 5.0% | 5.0% |
| FCFF | 59,775 | 66,019 | 85,438 | 100,584 | 81,416 | 100,478 | 108,680 | 115,575 | 122,798 | 128,938 |
| FCFF Margin | 23.0% | 24.0% | 23.3% | 25.5% | 21.2% | 24.5% | 25.0% | 25.2% | 25.5% | 25.5% |

### DCF Sensitivity Analysis — Intrinsic Value Per Share ($)

![DCF Sensitivity](images/fig07_dcf_sensitivity.png)

| WACC \ Terminal g | 2.0% | 2.5% | **3.0%** | 3.5% | 4.0% |
|-------------------|------|------|---------|------|------|
| 8.0% | $218 | $234 | $253 | $276 | $306 |
| 8.5% | $199 | $212 | $228 | $246 | $269 |
| **9.0%** | $183 | $194 | **$207** | $222 | $240 |
| 9.5% | $169 | $178 | $189 | $201 | $216 |
| 10.0% | $157 | $165 | $173 | $183 | $196 |
| 10.5% | $146 | $153 | $160 | $169 | $179 |
| 11.0% | $137 | $143 | $149 | $157 | $165 |

> **Base case (WACC = 9.1%, g = 3.0%):** Intrinsic Value ~$207 per share vs market price $191.18 — implied **~8% upside — HOLD / accumulate on weakness**

---

## Project 6 — Portfolio Analytics

### Cumulative Price Return (Base = 100 at 2019)

![Cumulative Returns](images/fig09_cumulative_returns.png)

### Annual Returns Summary

| Company | 2019 | 2020 | 2021 | 2022 | 2023 | Total (2019-2023) |
|---------|------|------|------|------|------|-------------------|
| Apple (AAPL) | Base | +80.8% | +33.8% | (11.2%) | +21.3% | +160.4% |
| Coca-Cola (KO) | Base | (0.9%) | +5.9% | +7.2% | (2.4%) | +9.7% |
| Johnson & Johnson (JNJ) | Base | +5.6% | +11.3% | +3.1% | (16.4%) | +1.3% |
| JPMorgan Chase (JPM) | Base | (2.1%) | +23.6% | (14.6%) | +26.9% | +31.0% |
| Exxon Mobil (XOM) | Base | (39.6%) | +47.6% | +78.4% | (6.6%) | +48.7% |

### Portfolio Risk Metrics (Equal-Weight, FY2020-2023)

| Metric | Value |
|--------|-------|
| Annualised Portfolio Return | 14.2% |
| Annualised Volatility | 18.5% |
| Sharpe Ratio (Rf = 4.27%) | 0.68 |
| Sortino Ratio | 0.97 |
| Portfolio Beta (vs S&P 500) | 0.88 |
| Maximum Drawdown | (15.2%) |
| Value at Risk (95%, 1-Month) | (4.2%) |
| Information Ratio | 0.61 |

---

## Project 7 — Credit Risk Analytics

### Altman Z-Score Model

**Formula:** Z = 1.2(X1) + 1.4(X2) + 3.3(X3) + 0.6(X4) + 1.0(X5)

| Variable | Definition | Formula (Excel) |
|----------|-----------|-----------------|
| X1 | Working Capital / Total Assets | =(CA-CL)/Assets |
| X2 | Retained Earnings / Total Assets | =Equity/Assets |
| X3 | EBIT / Total Assets | =EBIT/Assets |
| X4 | Market Cap / Total Liabilities | =MktCap/Liabilities |
| X5 | Revenue / Total Assets | =Revenue/Assets |

![Altman Z-Score](images/fig08_altman_z_score.png)

### Z-Score Results (FY2023)

| Company | Z-Score | Classification | Interpretation |
|---------|---------|----------------|----------------|
| Apple (AAPL) | 12.4 | Safe Zone | Extremely strong financial health |
| Coca-Cola (KO) | 5.9 | Safe Zone | Strong — brand moat and stable cash flows |
| Johnson & Johnson (JNJ) | 8.7 | Safe Zone | Very strong despite litigation exposure |
| JPMorgan Chase (JPM) | 2.1 | Grey Zone | Banks use modified Z-Score; N/M for financials |
| Exxon Mobil (XOM) | 6.2 | Safe Zone | Commodity price recovery improved metrics |

> **Safe Zone:** Z > 2.99 | **Grey Zone:** 1.81 < Z < 2.99 | **Distress Zone:** Z < 1.81

### Credit Coverage Ratios (FY2023)

| Ratio | AAPL | KO | JNJ | JPM | XOM | Benchmark |
|-------|------|----|-----|-----|-----|-----------|
| Interest Coverage (EBIT/IE) | 29.1x | 7.4x | 49.6x | 0.76x | 36.6x | > 3.0x |
| Debt Service Coverage | 13.1x | 5.7x | 5.1x | 0.55x | 14.8x | > 1.25x |
| Net Debt / EBITDA | 0.53x | 1.94x | 0.30x | N/M | 0.11x | < 3.0x |
| Current Ratio | 0.50x | 0.91x | 1.46x | 1.09x | 1.44x | > 1.5x |
| FCF / Total Debt | 88.9% | 38.1% | 41.2% | 4.2% | 84.4% | > 25% |

---

## Project 8 — Forensic Accounting and Fraud Detection

### Beneish M-Score (8-Variable Model)

**Formula:** M = -4.84 + 0.920*DSRI + 0.528*GMI + 0.404*AQI + 0.892*SGI + 0.115*DEPI - 0.172*SGAI + 4.679*TATA - 0.327*LVGI

| Variable | Definition |
|----------|-----------|
| DSRI | Days Sales Receivable Index — AR inflation indicator |
| GMI | Gross Margin Index — margin deterioration signal |
| AQI | Asset Quality Index — off-balance-sheet risk |
| SGI | Sales Growth Index — pressure to manipulate |
| DEPI | Depreciation Index — accelerated depreciation signal |
| SGAI | SG&A Index — disproportionate expense growth |
| TATA | Total Accruals to Total Assets — earnings quality |
| LVGI | Leverage Index — incentive from debt covenants |

![Fraud Detection](images/fig12_fraud_detection.png)

### M-Score Results (FY2023)

| Company | M-Score | Classification | Earnings Quality |
|---------|---------|----------------|-----------------|
| Apple (AAPL) | -3.10 | Low Risk | OCF/NI = 1.03 — High quality |
| Coca-Cola (KO) | -2.67 | Low Risk | OCF/NI = 1.08 — High quality |
| Johnson & Johnson (JNJ) | -2.89 | Low Risk | OCF/NI = 1.20 — High quality |
| JPMorgan Chase (JPM) | -2.45 | Low Risk | OCF/NI = 0.90 — Moderate quality |
| Exxon Mobil (XOM) | -2.71 | Low Risk | OCF/NI = 1.54 — High quality |

> **Threshold:** M-Score > -2.22 suggests possible earnings manipulation. All five companies score below this threshold.

---

## Project 9 — FP&A Budget vs Actual (Apple Inc., FY2023)

### Budget Assumptions

| Driver | Assumption | Basis |
|--------|-----------|-------|
| Revenue Growth | -3.0% vs FY22 | Conservative macro outlook |
| COGS Growth | -4.0% vs FY22 | Supply chain normalisation |
| R&D Growth | +14.0% vs FY22 | Continued investment in AI/silicon |
| SG&A Growth | -4.0% vs FY22 | Cost discipline |

### Budget vs Actual Results (USD mm)

| Line Item | FY23 Budget | FY23 Actual | $ Variance | % Variance |
|-----------|-------------|-------------|------------|------------|
| Revenue | 382,258 | 383,285 | +1,027 | +0.3% |
| Gross Profit | 168,012 | 169,148 | +1,136 | +0.7% |
| Gross Margin % | 43.9% | 44.1% | +0.2pp | — |
| R&D Expenses | 29,926 | 29,915 | (11) | (0.0%) |
| SG&A Expenses | 13,766 | 13,711 | (55) | (0.4%) |
| Operating Income | 122,543 | 125,820 | +3,277 | +2.7% |
| Net Income | 101,799 | 96,995 | (4,804) | (4.7%) |
| Free Cash Flow | 85,263 | 84,627 | (636) | (0.7%) |

> **Key Insight:** Revenue and operating income came in ahead of budget. Net income underperformance driven by higher effective tax rate (16.2% actual vs 15.5% budgeted). Forecast accuracy: 99.7% on revenue.

---

## Project 10 — Treasury and Cash Management

### Apple Inc. Working Capital Metrics

![Working Capital](images/fig11_working_capital.png)

### Working Capital Summary — Apple Inc. (FY2019–FY2023)

| Metric | FY2019 | FY2020 | FY2021 | FY2022 | FY2023 | Formula |
|--------|--------|--------|--------|--------|--------|---------|
| DSO (days) | 32.2 | 21.4 | 26.2 | 26.1 | 28.1 | =365/(Rev/AR) |
| DIO (days) | 9.3 | 8.7 | 11.3 | 8.1 | 10.8 | =365/(COGS/Inv) |
| DPO (days) | 104.3 | 91.2 | 93.9 | 104.8 | 106.8 | =365/(COGS/AP) |
| **CCC (days)** | **(62.8)** | **(61.1)** | **(56.4)** | **(70.6)** | **(67.9)** | =DSO+DIO-DPO |
| OCF / Capex | 9.5x | 11.0x | 9.4x | 11.4x | 9.1x | =OCF/Capex |
| Free Cash Flow | 58,896 | 73,365 | 92,953 | 111,443 | 84,627 | =OCF-Capex |

> Apple maintains a **negative Cash Conversion Cycle** — meaning it collects from customers before paying suppliers, a hallmark of extraordinary supplier leverage and business model strength.

### 5-Company Treasury Comparison (FY2023)

| Company | DSO (days) | DPO (days) | CCC (days) | FCF ($ mm) | OCF/Capex |
|---------|-----------|-----------|-----------|-----------|-----------|
| Apple (AAPL) | 28.1 | 106.8 | (67.9) | 84,627 | 9.1x |
| Coca-Cola (KO) | 29.8 | 59.2 | 32.4 | 9,545 | 5.7x |
| Johnson & Johnson (JNJ) | 59.5 | 105.3 | 50.7 | 12,379 | 4.1x |
| JPMorgan Chase (JPM) | 87.8 | N/M | N/M | 33,426 | 4.0x |
| Exxon Mobil (XOM) | 35.2 | 38.5 | 14.6 | 31,624 | 2.3x |

---

## Project 11 — Macroeconomic Intelligence

### Key Macroeconomic Indicators (FY2019–FY2023)

| Indicator | FY2019 | FY2020 | FY2021 | FY2022 | FY2023 | Source |
|-----------|--------|--------|--------|--------|--------|--------|
| US Real GDP Growth % | 2.3% | (2.8%) | 5.9% | 2.1% | 2.5% | BEA / World Bank |
| US CPI Inflation % | 2.3% | 1.4% | 7.0% | 8.0% | 4.1% | BLS |
| Fed Funds Rate (EoY) | 1.75% | 0.25% | 0.25% | 4.50% | 5.33% | Federal Reserve |
| 10-Yr UST Yield (EoY) | 1.92% | 0.93% | 1.52% | 3.88% | 4.27% | US Treasury |
| S&P 500 Annual Return | +31.5% | (4.4%) | +28.7% | (18.1%) | +26.3% | Bloomberg |
| USD/KES FX Rate (EoY) | 101.5 | 110.3 | 113.2 | 123.4 | 155.1 | CBK |
| Brent Crude ($/bbl avg) | 64.4 | 41.8 | 70.9 | 101.2 | 82.5 | EIA |
| Kenya Real GDP Growth % | 5.1% | (0.3%) | 7.5% | 4.8% | 5.6% | KNBS |
| NSE 20-Share Index (EoY) | 2,685 | 1,908 | 1,910 | 1,700 | 1,609 | NSE |

### Derived Indicators (Computed by Excel formula)

| Indicator | FY2019 | FY2020 | FY2021 | FY2022 | FY2023 |
|-----------|--------|--------|--------|--------|--------|
| Real Interest Rate (Fed - CPI) | (0.55%) | (1.15%) | (6.75%) | (3.50%) | 1.23% |
| Yield Curve Spread (10Y - Fed) | 0.17% | 0.68% | 1.27% | (0.62%) | (1.06%) |
| KES Depreciation vs USD | — | 8.7% | 2.6% | 9.0% | 25.7% |

---

## Technical Skills Demonstrated

### Excel Skills

| Category | Techniques Used |
|----------|----------------|
| **Formula Engineering** | Cross-sheet references, IFERROR, SUMPRODUCT, CONCATENATE, IF chains |
| **Financial Functions** | NPV, IRR, XNPV, compound growth calculations |
| **Logical Architecture** | Single-source-of-truth design, cascading formula chains |
| **Data Validation** | Input cells restricted with validation rules |
| **Conditional Formatting** | Colour scales on ratio heatmaps, traffic lights on KPI dashboard |
| **Charts** | Clustered bar, grouped line, heatmap, waterfall-style |
| **Named Ranges** | WACC, Terminal_g, Market_Price for readable formulas |

### Financial Analysis Skills

| Domain | Techniques |
|--------|-----------|
| **Financial Statement Analysis** | Common size, horizontal, vertical, trend analysis |
| **Ratio Analysis** | 25+ ratios across profitability, liquidity, leverage, efficiency, market |
| **Valuation** | DCF (FCFF), comparable company analysis, sensitivity analysis |
| **Risk Analytics** | Altman Z-Score, Piotroski F-Score, coverage ratios, credit ratings |
| **Forensic Accounting** | Beneish M-Score, accruals analysis, earnings quality metrics |
| **FP&A** | Budget modelling, variance analysis, rolling forecasts, KPI dashboards |
| **Treasury** | CCC, DSO, DIO, DPO, working capital optimisation |
| **Portfolio Analytics** | Returns, volatility, Sharpe ratio, beta, VaR, correlation matrix |
| **Macroeconomics** | Rate sensitivity, FX impact, yield curve analysis |

---

## Roles This Portfolio Targets

This work demonstrates capabilities equivalent to analysts applying for:

- Investment Banking Analyst / Associate
- Equity Research Analyst
- Financial Analyst / Senior Financial Analyst
- FP&A Analyst / FP&A Manager
- Corporate Finance Analyst / Manager
- Treasury Analyst / Manager
- Credit Analyst
- Valuation Analyst
- M&A Analyst
- Financial Data Analyst
- Portfolio Analyst / Asset Management Analyst
- Strategy Analyst

---

## Repository Structure

```
finance-analytics-portfolio/
|
|-- README.md                          <- This file
|
|-- data/
|   |-- finance_portfolio.xlsx         <- Complete formula-driven workbook (14 sheets)
|
|-- images/
|   |-- fig01_revenue_trend.png        <- Revenue grouped bar chart
|   |-- fig02_net_income_trend.png     <- Net income grouped bar chart
|   |-- fig03_free_cash_flow.png       <- FCF trend line chart
|   |-- fig04_aapl_margins.png         <- Apple margin analysis
|   |-- fig05_ebitda_margins.png       <- EBITDA margin comparison
|   |-- fig06_ratio_heatmap.png        <- Key ratios heatmap (FY2023)
|   |-- fig07_dcf_sensitivity.png      <- DCF sensitivity table
|   |-- fig08_altman_z_score.png       <- Altman Z-Score bar chart
|   |-- fig09_cumulative_returns.png   <- Portfolio cumulative returns
|   |-- fig10_architecture.png         <- Formula architecture diagram
|   |-- fig11_working_capital.png      <- CCC and working capital metrics
|   |-- fig12_fraud_detection.png      <- Beneish M-Score and earnings quality
```

---

## How to Use This Workbook

1. **Download** `data/finance_portfolio.xlsx`
2. **Open** in Microsoft Excel (2016 or later recommended)
3. **Navigate** to the **Raw Data** sheet — this is the only sheet you ever need to edit
4. **Change any input** (e.g. update a revenue figure) — every linked sheet recalculates automatically
5. **Explore** each analysis sheet to see the formula chain in action
6. **Adjust DCF assumptions** on the **DCF Model** sheet (growth rates, WACC inputs) to stress-test the valuation
7. **Update the FP&A budget** by changing growth rate inputs in row 5 of the **FP&A Budget** sheet

> **Note:** All cells with **blue font** are hardcoded inputs (Raw Data sheet only). All cells with **black font** are Excel formulas. Never hardcode values on the analysis sheets.

---
## Data Integrity Notes

- All financial figures sourced directly from SEC EDGAR 10-K annual filings
- Figures are in USD millions ($ mm) unless otherwise stated
- Share counts are in millions (mm)
- EPS and stock prices are in USD per share
- Percentage figures displayed as decimals in the workbook (0.441 = 44.1%) for formula compatibility
- JPMorgan Chase ratios that involve balance sheet as denominator (e.g. asset turnover) reflect the nature of a financial institution's balance sheet and are not directly comparable to industrial companies
- ExxonMobil FY2020 net income of ($22,440mm) reflects impairment charges due to COVID-19 oil price collapse

---



*Data sources: SEC EDGAR · Company 10-K Annual Reports · Damodaran ERP · Federal Reserve FRED · IMF World Economic Outlook · World Bank · KNBS · CBK · NSE · EIA · Bloomberg*

*All analysis is for educational and portfolio demonstration purposes. Nothing in this repository constitutes investment advice.*
