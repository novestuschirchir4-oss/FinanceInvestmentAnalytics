# Data Dictionary

## Overview

This document defines every sheet, variable, and formula convention used in `finance_portfolio.xlsx`.

---

## Conventions

| Convention | Meaning |
|------------|---------|
| Blue font | Hardcoded 10-K input — found only in Raw Data sheet |
| Black font | Excel formula — computed from inputs |
| (value) | Negative number shown in parentheses per accounting convention |
| N/M | Not Meaningful — ratio not applicable for this company/industry |
| USD mm | All monetary figures in USD millions unless stated |
| % | Stored as decimal in workbook (0.441 displays as 44.1%) |

---

## Raw Data Sheet — Variables

| Variable Key | Full Name | Unit | Source |
|-------------|-----------|------|--------|
| Rev | Revenue / Net Sales | USD mm | 10-K Income Statement |
| Cogs | Cost of Revenue / Cost of Goods Sold | USD mm | 10-K Income Statement |
| Rnd | Research & Development Expenses | USD mm | 10-K Income Statement |
| Sga | Selling, General & Administrative Expenses | USD mm | 10-K Income Statement |
| Ie | Interest Expense | USD mm | 10-K Income Statement |
| Oi | Other Income / (Expense), net | USD mm | 10-K Income Statement |
| Tax | Income Tax Expense | USD mm | 10-K Income Statement |
| Ni | Net Income attributable to common shareholders | USD mm | 10-K Income Statement |
| Shb | Basic Shares Outstanding | mm shares | 10-K EPS Note |
| Shd | Diluted Shares Outstanding | mm shares | 10-K EPS Note |
| Dps | Dividends Per Share | USD / share | 10-K or Dividend History |
| Csh | Cash and Cash Equivalents | USD mm | 10-K Balance Sheet |
| Si | Short-Term Investments / Marketable Securities | USD mm | 10-K Balance Sheet |
| Ar | Accounts Receivable, net | USD mm | 10-K Balance Sheet |
| Inv | Inventories | USD mm | 10-K Balance Sheet |
| Oca | Other Current Assets | USD mm | 10-K Balance Sheet |
| Ppe | Property, Plant & Equipment, net | USD mm | 10-K Balance Sheet |
| Gwi | Goodwill and Intangible Assets | USD mm | 10-K Balance Sheet |
| Olt | Other Long-Term Assets | USD mm | 10-K Balance Sheet |
| Tot | Total Assets | USD mm | 10-K Balance Sheet |
| Ap | Accounts Payable | USD mm | 10-K Balance Sheet |
| Acl | Accrued Liabilities | USD mm | 10-K Balance Sheet |
| Dr | Deferred Revenue | USD mm | 10-K Balance Sheet |
| Ocl | Other Current Liabilities | USD mm | 10-K Balance Sheet |
| Ltd | Long-Term Debt | USD mm | 10-K Balance Sheet |
| Oll | Other Long-Term Liabilities | USD mm | 10-K Balance Sheet |
| Eq | Total Shareholders Equity | USD mm | 10-K Balance Sheet |
| Cx | Capital Expenditures | USD mm | 10-K Cash Flow Statement |
| Dna | Depreciation & Amortisation | USD mm | 10-K Cash Flow Statement |
| Ocf | Operating Cash Flow | USD mm | 10-K Cash Flow Statement |
| Px | Stock Price at fiscal year-end | USD / share | Bloomberg / Yahoo Finance |

---

## Derived Metrics (Computed by Formula)

### Income Statement Derived

| Metric | Formula |
|--------|---------|
| Gross Profit | = Revenue - Cost of Revenue |
| Gross Margin % | = Gross Profit / Revenue |
| EBIT | = Gross Profit - R&D - SG&A |
| EBIT Margin % | = EBIT / Revenue |
| EBITDA | = EBIT + D&A |
| EBITDA Margin % | = EBITDA / Revenue |
| Pre-Tax Income | = EBIT - Interest Expense + Other Income |
| Net Margin % | = Net Income / Revenue |
| EPS Basic | = Net Income / Shares Basic |
| EPS Diluted | = Net Income / Shares Diluted |

### Balance Sheet Derived

| Metric | Formula |
|--------|---------|
| Total Current Assets | = Cash + SI + AR + Inv + OCA |
| Total LT Assets | = PPE + Goodwill + Other LT Assets |
| Total Current Liabilities | = AP + Accrued Liab + Deferred Rev + Other CL |
| Total Liabilities | = TCL + LT Debt + Other LT Liab |
| Total Liab + Equity (check) | = Total Liabilities + Equity |
| Book Value Per Share | = Equity / Diluted Shares |
| Net Debt | = Long-Term Debt - Cash |
| Working Capital | = Total Current Assets - Total Current Liabilities |
| Equity Ratio % | = Equity / Total Assets |

### Cash Flow Derived

| Metric | Formula |
|--------|---------|
| Working Capital Change | = OCF - Net Income - D&A |
| Free Cash Flow (FCF) | = Operating Cash Flow - Capex |
| OCF Margin % | = OCF / Revenue |
| FCF Margin % | = FCF / Revenue |
| OCF / NI Ratio | = OCF / Net Income |
| FCF / NI Ratio | = FCF / Net Income |
| Dividends Paid | = Dividends Per Share x Diluted Shares |
| Net Cash After Dividends | = FCF - Dividends Paid |
| Capex / Revenue % | = Capex / Revenue |
| D&A / Revenue % | = D&A / Revenue |
| OCF / Capex | = OCF / Capex |

---

## Ratio Dashboard — Formula Definitions

### Profitability

| Ratio | Formula | Interpretation |
|-------|---------|----------------|
| Gross Margin % | = Gross Profit / Revenue | Higher = better pricing power |
| EBITDA Margin % | = EBITDA / Revenue | Operating efficiency before non-cash items |
| EBIT Margin % | = EBIT / Revenue | Core operating profitability |
| Net Margin % | = Net Income / Revenue | Bottom-line profitability |
| ROA | = Net Income / Total Assets | Asset efficiency |
| ROE | = Net Income / Equity | Return to shareholders |
| ROIC | = EBIT / (Debt + Equity) | Return on invested capital |
| ROCE | = EBIT / (Assets - Current Liabilities) | Capital employed efficiency |
| OCF Margin % | = OCF / Revenue | Cash generation quality |
| FCF Margin % | = FCF / Revenue | True free cash generation |

### Liquidity

| Ratio | Formula | Benchmark |
|-------|---------|-----------|
| Current Ratio | = Current Assets / Current Liabilities | > 1.5x |
| Quick Ratio | = (Current Assets - Inventories) / CL | > 1.0x |
| Cash Ratio | = Cash / Current Liabilities | > 0.5x |
| OCF Ratio | = OCF / Current Liabilities | > 1.0x |

### Leverage

| Ratio | Formula | Benchmark |
|-------|---------|-----------|
| Debt / Equity | = LT Debt / Equity | < 2.0x |
| Debt / Assets | = LT Debt / Total Assets | < 0.5 |
| Net Debt / EBITDA | = (Debt - Cash) / EBITDA | < 3.0x |
| Interest Coverage | = EBIT / Interest Expense | > 3.0x |
| Debt Service Coverage | = OCF / (Debt x 8%) | > 1.25x |

### Efficiency

| Ratio | Formula | Unit |
|-------|---------|------|
| Asset Turnover | = Revenue / Total Assets | x |
| Inventory Turnover | = COGS / Inventories | x |
| Receivables Turnover | = Revenue / AR | x |
| Payables Turnover | = COGS / AP | x |
| DSO | = 365 / (Revenue / AR) | days |
| DIO | = 365 / (COGS / Inventories) | days |
| DPO | = 365 / (COGS / AP) | days |
| CCC | = DSO + DIO - DPO | days |

### Market Valuation

| Ratio | Formula | Note |
|-------|---------|------|
| P/E Ratio | = Stock Price / EPS Diluted | |
| EV/EBITDA | = (MktCap + Debt - Cash) / EBITDA | |
| EV/Sales | = (MktCap + Debt - Cash) / Revenue | |
| Price / Book | = MktCap / Equity | |
| Dividend Yield % | = DPS / Stock Price | |
| FCF Yield % | = FCF / Market Cap | |
| Earnings Yield % | = EPS Diluted / Stock Price | = 1/PE |

---

## DCF Model — Assumptions and Formulas

| Input | Cell | Type |
|-------|------|------|
| Risk-Free Rate | D6 | Input (FRED 10Y UST) |
| Equity Risk Premium | D7 | Input (Damodaran) |
| Levered Beta | D8 | Input (Bloomberg) |
| Cost of Equity | D9 | Formula: =D6+D8*D7 |
| Pre-Tax Cost of Debt | D10 | Input (10-K) |
| Effective Tax Rate | D11 | Input (10-K) |
| After-Tax Cost of Debt | D12 | Formula: =D10*(1-D11) |
| Market Capitalisation | D13 | Input |
| Total Debt | D14 | Formula: =Balance Sheet |
| Cash | D15 | Formula: =Balance Sheet |
| Enterprise Value | D16 | Formula: =D13+D14-D15 |
| Equity Weight | D17 | Formula: =D13/D16 |
| Debt Weight | D18 | Formula: =D14/D16 |
| **WACC** | **D19** | **Formula: =D9*D17+D12*D18** |
| Terminal Growth Rate | D36 | Input |
| Terminal Value | D38 | Formula: =FY2028FCFF*(1+g)/(WACC-g) |
| Intrinsic Value / Share | D47 | Formula: =(PV_FCFFs+PV_TV+Cash-Debt)/Shares |

---

## Beneish M-Score — Variable Definitions

| Variable | Full Name | Formula |
|----------|-----------|---------|
| DSRI | Days Sales Receivable Index | =(AR_t/Rev_t) / (AR_t1/Rev_t1) |
| GMI | Gross Margin Index | =GrossMargin_t1 / GrossMargin_t |
| AQI | Asset Quality Index | =(1-(CA+PPE)/TA)_t / (1-(CA+PPE)/TA)_t1 |
| SGI | Sales Growth Index | =Revenue_t / Revenue_t1 |
| DEPI | Depreciation Index | =(Dep/(Dep+PPE))_t1 / (Dep/(Dep+PPE))_t |
| SGAI | SG&A Index | =(SGA/Rev)_t / (SGA/Rev)_t1 |
| TATA | Total Accruals to Total Assets | =(NI-OCF) / Total Assets |
| LVGI | Leverage Index | =(Debt/TA)_t / (Debt/TA)_t1 |
| **M-Score** | **Composite** | **=-4.84+0.92*DSRI+0.528*GMI+0.404*AQI+0.892*SGI+0.115*DEPI-0.172*SGAI+4.679*TATA-0.327*LVGI** |

**Threshold:** M-Score > -2.22 indicates possible earnings manipulation (Beneish, 1999).

---

## Altman Z-Score — Variable Definitions

| Variable | Definition | Weight |
|----------|-----------|--------|
| X1 | Working Capital / Total Assets | 1.2 |
| X2 | Retained Earnings / Total Assets | 1.4 |
| X3 | EBIT / Total Assets | 3.3 |
| X4 | Market Cap / Total Liabilities | 0.6 |
| X5 | Revenue / Total Assets | 1.0 |
| **Z-Score** | **= 1.2*X1 + 1.4*X2 + 3.3*X3 + 0.6*X4 + 1.0*X5** | |

**Classification:** Z > 2.99 = Safe Zone | 1.81 < Z < 2.99 = Grey Zone | Z < 1.81 = Distress Zone

---

*Reference: Altman, E.I. (1968). Financial Ratios, Discriminant Analysis and the Prediction of Corporate Bankruptcy. Journal of Finance, 23(4), 589-609.*

*Reference: Beneish, M.D. (1999). The Detection of Earnings Manipulation. Financial Analysts Journal, 55(5), 24-36.*
