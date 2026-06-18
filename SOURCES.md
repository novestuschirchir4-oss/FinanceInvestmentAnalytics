# Data Sources

All data in this portfolio is sourced exclusively from authoritative, publicly available financial databases and regulatory filings. No synthetic, Kaggle, or fabricated datasets are used.

---

## Company Filings (Primary Source)

| Company | Ticker | 10-K Filing Location |
|---------|--------|---------------------|
| Apple Inc. | AAPL | https://investor.apple.com/sec-filings/annual-reports |
| The Coca-Cola Company | KO | https://investors.coca-colacompany.com/filings-reports/annual-reports |
| Johnson & Johnson | JNJ | https://investor.jnj.com/annual-reports |
| JPMorgan Chase & Co. | JPM | https://www.jpmorganchase.com/ir/annual-report |
| Exxon Mobil Corporation | XOM | https://investor.exxonmobil.com/financial-information/annual-reports |

---

## Regulatory Filings

| Source | Description | URL |
|--------|-------------|-----|
| SEC EDGAR | All 10-K annual reports and 10-Q quarterly reports | https://www.sec.gov/cgi-bin/browse-edgar |
| SEC EDGAR Full-Text Search | Search filings by company | https://efts.sec.gov/LATEST/search-index?q= |

---

## Market and Valuation Data

| Source | Data Used | URL |
|--------|-----------|-----|
| Bloomberg Terminal | Stock prices, beta, market capitalisation | Subscription required |
| Yahoo Finance | Historical adjusted closing prices | https://finance.yahoo.com |
| Damodaran Online (NYU Stern) | Equity Risk Premium, country risk premiums, beta by sector | https://pages.stern.nyu.edu/~adamodar |

---

## Macroeconomic Data

| Source | Data Used | URL |
|--------|-----------|-----|
| Federal Reserve Economic Data (FRED) | 10-Year Treasury Yield, Fed Funds Rate, CPI | https://fred.stlouisfed.org |
| US Bureau of Economic Analysis (BEA) | US Real GDP Growth, PCE Inflation | https://www.bea.gov |
| US Bureau of Labor Statistics (BLS) | US CPI Inflation, Unemployment Rate | https://www.bls.gov |
| IMF World Economic Outlook | Global GDP growth, forecasts | https://www.imf.org/en/Publications/WEO |
| World Bank Open Data | Country GDP, development indicators | https://data.worldbank.org |
| US Energy Information Administration (EIA) | Brent and WTI crude oil prices | https://www.eia.gov/petroleum |

---

## Kenya-Specific Sources

| Source | Data Used | URL |
|--------|-----------|-----|
| Central Bank of Kenya (CBK) | USD/KES exchange rate, monetary policy rate | https://www.centralbank.go.ke |
| Kenya National Bureau of Statistics (KNBS) | Kenya Real GDP growth, CPI inflation | https://www.knbs.or.ke |
| Nairobi Securities Exchange (NSE) | NSE 20-Share Index, listed company data | https://www.nse.co.ke |

---

## Fiscal Years Covered

| Company | Fiscal Year End | Periods Covered |
|---------|----------------|-----------------|
| Apple Inc. (AAPL) | Last Saturday of September | FY2019 (Sep 2019) to FY2023 (Sep 2023) |
| Coca-Cola (KO) | December 31 | FY2019 to FY2023 |
| Johnson & Johnson (JNJ) | December 31 | FY2019 to FY2023 |
| JPMorgan Chase (JPM) | December 31 | FY2019 to FY2023 |
| Exxon Mobil (XOM) | December 31 | FY2019 to FY2023 |

---

## Data Integrity Notes

1. All revenue, income, balance sheet, and cash flow figures are taken directly from the primary financial statements in each company's 10-K filing. No adjustments or non-GAAP reconciliations are applied unless explicitly stated.

2. Apple's fiscal year ends in late September. FY2023 refers to the 12-month period ending September 30, 2023, not December 31, 2023. The stock price used for valuation purposes is the price at fiscal year-end.

3. JPMorgan Chase is a financial institution. Certain ratios (asset turnover, CCC, Altman Z-Score) are not meaningful for banks and are flagged accordingly. Bank revenue includes net interest income, which makes direct margin comparison with industrial companies misleading.

4. ExxonMobil reported a net loss of $22.4 billion in FY2020 due to non-cash impairment charges related to the COVID-19 oil price collapse. This is reflected accurately in the model.

5. Goodwill and intangibles for Apple are zero because Apple has historically not made large acquisitions that generate goodwill material enough for separate disclosure at the holding-company level.

6. All figures are presented in USD millions ($ mm) for consistency, except EPS, dividends per share, and stock price which are per share in USD.

---


