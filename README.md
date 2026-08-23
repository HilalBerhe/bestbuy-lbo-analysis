# Best Buy LBO Analysis

## Project Overview

This project presents a full **Leveraged Buyout (LBO) analysis of Best Buy Co., Inc.** using Microsoft Excel for the transaction model and Microsoft Power BI for visualization.

The model evaluates whether Best Buy could support an LBO structure over a **five-year holding period** using a combination of sponsor equity, term debt, senior notes, operating cash flow, and debt paydown. The analysis includes historical financial performance, transaction assumptions, sources and uses, a five-year operating forecast, a detailed debt schedule, sponsor returns, and a two-page Power BI dashboard.

### Key Base-Case Results

| Metric                 |            Result |
| ---------------------- | ----------------: |
| Entry EBITDA           |  $2,220.0 million |
| Total New Debt         | $11,100.0 million |
| Entry Leverage         |              5.0x |
| Initial Sponsor Equity | $11,234.2 million |
| Year 5 EBITDA          |  $2,630.6 million |
| Exit EV / EBITDA       |              9.0x |
| Exit Enterprise Value  | $23,675.6 million |
| Year 5 Ending Debt     |  $7,347.7 million |
| Exit Cash              |    $500.0 million |
| Exit Equity Value      | $16,827.9 million |
| MOIC                   |             1.50x |
| Hold Period            |           5 years |
| IRR                    |              8.4% |

The base case produces a positive sponsor return, but the **8.4% IRR and 1.50x MOIC are relatively modest for a traditional private equity LBO**. The model therefore highlights the importance of stronger operating performance, faster deleveraging, a lower entry price, or a more favorable exit valuation in improving sponsor returns.

---

## Repository Files

The primary project files are:

* [`Best Buy LBO(3).xlsx`](Best%20Buy%20LBO%283%29.xlsx) — complete Excel LBO model
* [`LBO(2).pbix`](LBO%282%29.pbix) — Power BI dashboard

Supporting screenshots used in this README are included in the repository with the exact file names referenced below.

---

# Excel LBO Model

The Excel workbook is presented below in the same order as the workbook tabs:

**Cover Page → Historicals → Assumptions → Sources & Uses → Operating Forecast → Debt Schedule → Returns Analysis Table**

---

## 1. Cover Page

The model begins with a simple project cover page identifying the analysis, author, and date.

![Best Buy LBO Cover Page](Cover%20Page%20-%20LBO.png)

---

## 2. Historicals

The historical analysis establishes the financial base used to construct the LBO forecast.

![Best Buy Historical Financials](Historicals%20-%20LBO.png)

### Historical Income Statement

The model reviews Best Buy's recent revenue, operating income, depreciation and amortization, EBITDA, interest expense, net earnings, and effective tax rate.

| Metric                 | FY2024 | FY2025 | FY2026 |
| ---------------------- | -----: | -----: | -----: |
| Revenue ($mm)          | 43,452 | 41,528 | 41,691 |
| Operating Income ($mm) |  1,574 |  1,262 |  1,389 |
| D&A ($mm)              |    923 |    866 |    831 |
| EBITDA ($mm)           |  2,497 |  2,128 |  2,220 |
| EBITDA Margin          |   5.7% |   5.1% |   5.3% |
| Interest Expense ($mm) |     52 |     51 |     47 |
| Net Earnings ($mm)     |  1,241 |    927 |  1,069 |
| Effective Tax Rate     |  23.5% |  28.7% |  24.0% |

Revenue declined from approximately **$43.5 billion in FY2024 to $41.5 billion in FY2025** before stabilizing near **$41.7 billion in FY2026**. EBITDA followed a similar pattern, falling from approximately **$2.5 billion to $2.1 billion** before recovering to approximately **$2.2 billion**.

### Historical Cash Flow

Best Buy continues to generate meaningful operating cash flow while maintaining relatively stable capital expenditures.

| Metric                     | FY2024 | FY2025 | FY2026 |
| -------------------------- | -----: | -----: | -----: |
| Operating Cash Flow ($mm)  |  1,470 |  2,098 |  1,962 |
| Capital Expenditures ($mm) |    795 |    706 |    704 |
| CapEx as % of Revenue      |   1.8% |   1.7% |   1.7% |

The historical cash flow profile supports the LBO thesis because consistent cash generation can be used to service interest expense and repay acquisition debt.

### Latest Balance Sheet Inputs

| Metric                  | Value ($mm) |
| ----------------------- | ----------: |
| Cash & Cash Equivalents |       1,749 |
| Receivables             |         906 |
| Inventory               |       5,598 |
| Accounts Payable        |       5,118 |
| Long-Term Debt          |       1,169 |
| Net Working Capital     |       1,386 |

Best Buy enters the model with a meaningful cash balance and relatively low existing debt compared with the proposed LBO capital structure.

---

## 3. Assumptions

The assumptions section defines the transaction, operating, debt, and exit assumptions used throughout the model.

### Part 1 — Transaction and Operating Assumptions

![Best Buy LBO Assumptions Part 1](Assumptions%20Part%201%20-%20LBO.png)

### Transaction Assumptions

| Assumption            |             Value |
| --------------------- | ----------------: |
| Share Price           |            $82.80 |
| Market Capitalization | $17,491.4 million |
| Acquisition Premium   |             25.0% |
| Transaction Fees      |              1.5% |
| Financing Fees        |              2.0% |
| Minimum Cash Balance  |      $500 million |
| Hold Period           |           5 years |

The 25% acquisition premium increases the purchase equity value relative to Best Buy's unaffected market capitalization. The model also incorporates transaction and financing fees and maintains a minimum cash balance of $500 million.

### Operating Assumptions

| Assumption            | Year 1 | Year 2 | Year 3 | Year 4 | Year 5 |
| --------------------- | -----: | -----: | -----: | -----: | -----: |
| Revenue Growth        |   1.0% |   1.5% |   2.0% |   2.0% |   2.0% |
| EBITDA Margin         |   5.4% |   5.5% |   5.6% |   5.7% |   5.8% |
| D&A as % of Revenue   |   2.0% |   2.0% |   2.0% |   2.0% |   2.0% |
| CapEx as % of Revenue |   1.7% |   1.7% |   1.7% |   1.7% |   1.7% |
| Cash Tax Rate         |  25.0% |  25.0% |  25.0% |  25.0% |  25.0% |
| NWC as % of Revenue   |   3.3% |   3.3% |   3.3% |   3.3% |   3.3% |

The operating case assumes **modest top-line growth and gradual margin expansion**, rather than relying on aggressive revenue growth.

### Part 2 — Debt and Exit Assumptions

![Best Buy LBO Assumptions Part 2](Assumptions%20Part%202%20-%20LBO.png)

### Debt Assumptions

| Assumption                 |  Value |
| -------------------------- | -----: |
| Term Loan Leverage         |   4.0x |
| Term Loan Interest Rate    |   7.0% |
| Term Loan Amortization     |   1.0% |
| Senior Notes Leverage      |   1.0x |
| Senior Notes Interest Rate |   8.5% |
| Senior Notes Amortization  |   0.0% |
| Cash Sweep                 | 100.0% |

The acquisition is financed with **5.0x total leverage**, consisting of **4.0x EBITDA of term debt and 1.0x EBITDA of senior notes**. The model assumes a 100% cash sweep so excess cash available after required uses is directed toward optional debt repayment.

### Exit Assumptions

| Assumption       |  Value |
| ---------------- | -----: |
| Exit EV / EBITDA |   9.0x |
| Exit Year        | Year 5 |

The base case assumes Best Buy is sold at the end of Year 5 for **9.0x EBITDA**.

---

## 4. Sources & Uses

The Sources & Uses schedule determines the purchase price, financing structure, and sponsor equity requirement.

![Best Buy LBO Sources and Uses](Sources%20and%20Uses%20-%20LBO.png)

### Uses

| Use                        | Value ($mm) |
| -------------------------- | ----------: |
| Purchase Equity Value      |    21,864.3 |
| Existing Debt to Refinance |     1,169.0 |
| Transaction Fees           |       328.0 |
| Financing Fees             |       222.0 |
| Total Uses                 |    23,583.2 |

### Sources

| Source                  | Leverage | Value ($mm) |
| ----------------------- | -------: | ----------: |
| Entry EBITDA            |        — |     2,220.0 |
| Term Loan               |     4.0x |     8,880.0 |
| Senior Notes            |     1.0x |     2,220.0 |
| Total New Debt          |     5.0x |    11,100.0 |
| Cash & Cash Equivalents |        — |     1,749.0 |
| Minimum Cash Balance    |        — |       500.0 |
| Excess Cash Available   |        — |     1,249.0 |
| Sponsor Equity          |        — |    11,234.2 |
| Total Sources           |        — |    23,583.2 |

The financing structure requires approximately **$11.23 billion of sponsor equity** in addition to **$11.10 billion of new debt** and Best Buy's excess cash.

---

## 5. Operating Forecast

The operating forecast projects Best Buy's revenue, profitability, working capital, capital expenditures, taxes, and unlevered free cash flow through Year 5.

### Part 1 — Revenue and Profitability

![Best Buy LBO Operating Forecast Part 1](Operating%20Forecast%20Part%201%20-%20LBO.png)

| Metric        | Base Year |  Year 1 |  Year 2 |  Year 3 |  Year 4 |  Year 5 |
| ------------- | --------: | ------: | ------: | ------: | ------: | ------: |
| Revenue ($mm) |    41,691 |  42,108 |  42,740 |  43,594 |  44,466 |  45,356 |
| EBITDA Margin |      5.3% |    5.4% |    5.5% |    5.6% |    5.7% |    5.8% |
| EBITDA ($mm)  |     2,220 |   2,274 |   2,351 |   2,441 |   2,535 |   2,631 |
| D&A ($mm)     |     831.0 |   842.2 |   854.8 |   871.9 |   889.3 |   907.1 |
| EBIT ($mm)    |   1,389.0 | 1,431.7 | 1,495.9 | 1,569.4 | 1,645.2 | 1,723.5 |

Revenue grows from approximately **$41.7 billion in the base year to $45.4 billion in Year 5**, while EBITDA increases from approximately **$2.22 billion to $2.63 billion**.

The improvement is driven by a combination of modest revenue growth and EBITDA margin expansion from **5.3% to 5.8%**.

### Part 2 — Cash Flow Drivers

![Best Buy LBO Operating Forecast Part 2](Operating%20Forecast%20Part%202%20-%20LBO.png)

| Metric                         | Base Year |  Year 1 |  Year 2 |  Year 3 |  Year 4 |  Year 5 |
| ------------------------------ | --------: | ------: | ------: | ------: | ------: | ------: |
| CapEx ($mm)                    |     704.0 |   715.8 |   726.6 |   741.1 |   755.9 |   771.0 |
| NWC ($mm)                      |   1,386.0 | 1,389.6 | 1,410.4 | 1,438.6 | 1,467.4 | 1,496.7 |
| Cash Tax Rate                  |     24.0% |   25.0% |   25.0% |   25.0% |   25.0% |   25.0% |
| NOPAT ($mm)                    |   1,055.6 | 1,073.8 | 1,121.9 | 1,177.0 | 1,233.9 | 1,292.6 |
| Unlevered Free Cash Flow ($mm) |   1,182.6 | 1,196.5 | 1,229.3 | 1,279.6 | 1,338.6 | 1,399.4 |

The business generates increasing unlevered free cash flow throughout the forecast period, reaching approximately **$1.40 billion in Year 5**. This cash generation is a key component of the model because it supports debt service and deleveraging.

---

## 6. Debt Schedule

The debt schedule models mandatory amortization, optional cash sweep repayments, interest expense, and leverage throughout the five-year holding period.

### Part 1 — Cash Flow Available for Debt Paydown

![Best Buy LBO Debt Schedule Part 1](Debt%20Schedule%20Part%201%20-%20LBO.png)

| Metric ($mm)                          |  Year 1 |  Year 2 |  Year 3 |  Year 4 |  Year 5 |
| ------------------------------------- | ------: | ------: | ------: | ------: | ------: |
| EBITDA                                | 2,273.8 | 2,350.7 | 2,441.3 | 2,534.6 | 2,630.6 |
| Cash Interest                         |   810.3 |   769.1 |   723.4 |   671.8 |   613.4 |
| Cash Taxes                            |   155.3 |   181.7 |   211.5 |   243.4 |   277.5 |
| CapEx                                 |   715.8 |   726.6 |   741.1 |   755.9 |   771.0 |
| Change in NWC                         |     3.6 |    20.8 |    28.2 |    28.8 |    29.3 |
| Cash Flow Available for Debt Paydown  |   588.8 |   652.5 |   737.1 |   834.7 |   939.3 |
| Mandatory Debt Amortization           |    88.8 |    88.8 |    88.8 |    88.8 |    88.8 |
| Cash Available for Optional Repayment |   500.0 |   563.7 |   648.3 |   745.9 |   850.5 |

As EBITDA increases and interest expense declines, cash available for debt repayment grows from approximately **$588.8 million in Year 1 to $939.3 million in Year 5**.

### Part 2 — Debt Balances and Interest

![Best Buy LBO Debt Schedule Part 2](Debt%20Schedule%20Part%202%20-%20LBO.png)

The term loan receives both mandatory amortization and optional repayment through the cash sweep. The senior notes remain outstanding at $2.22 billion throughout the forecast because the base case assumes no mandatory or optional repayment on that tranche.

### Deleveraging

| Metric                     |   Year 1 |   Year 2 |  Year 3 |  Year 4 |  Year 5 |
| -------------------------- | -------: | -------: | ------: | ------: | ------: |
| Total Beginning Debt ($mm) | 11,100.0 | 10,511.2 | 9,858.7 | 9,121.7 | 8,287.0 |
| Total Debt Repayment ($mm) |    588.8 |    652.5 |   737.1 |   834.7 |   939.3 |
| Total Ending Debt ($mm)    | 10,511.2 |  9,858.7 | 9,121.7 | 8,287.0 | 7,347.7 |
| Total Cash Interest ($mm)  |    810.3 |    769.1 |   723.4 |   671.8 |   613.4 |
| Debt / EBITDA              |    4.62x |    4.19x |   3.74x |   3.27x |   2.79x |
| Net Debt / EBITDA          |    4.40x |    3.98x |   3.53x |   3.07x |   2.60x |

By Year 5, total debt declines from **$11.10 billion at entry to approximately $7.35 billion**, meaning the company repays roughly **$3.75 billion of debt** during the holding period.

At the same time:

* Debt / EBITDA declines from approximately **4.62x to 2.79x**
* Net Debt / EBITDA declines from approximately **4.40x to 2.60x**
* Annual cash interest declines from approximately **$810 million to $613 million**

This deleveraging increases the equity value available to the sponsor at exit.

---

## 7. Returns Analysis Table

The returns analysis converts the Year 5 operating performance and remaining debt balance into the sponsor's exit proceeds.

![Best Buy LBO Returns Analysis](Returns%20LBO.png)

| Metric                 |             Value |
| ---------------------- | ----------------: |
| Exit EBITDA            |  $2,630.6 million |
| Exit EV / EBITDA       |              9.0x |
| Exit Enterprise Value  | $23,675.6 million |
| Less: Ending Debt      |  $7,347.7 million |
| Add: Cash              |    $500.0 million |
| Exit Equity Value      | $16,827.9 million |
| Initial Sponsor Equity | $11,234.2 million |
| MOIC                   |             1.50x |
| Hold Period            |           5 years |
| IRR                    |              8.4% |

### Return Calculation

The exit enterprise value is calculated as:

**Exit EBITDA × Exit EV / EBITDA**

**$2,630.6 million × 9.0x = approximately $23,675.6 million**

The exit equity value is then calculated as:

**Exit Enterprise Value − Ending Debt + Cash**

**$23,675.6 million − $7,347.7 million + $500.0 million = approximately $16,827.9 million**

Relative to the sponsor's initial equity investment of approximately **$11,234.2 million**, the investment generates:

* **1.50x MOIC**
* **8.4% IRR**
* **5-year holding period**

The model therefore produces a profitable but relatively modest base-case LBO return.

---

# Power BI Dashboard

The Power BI portion of the project converts the core model outputs into a concise two-page dashboard.

The dashboard file is:

[`LBO(2).pbix`](LBO%282%29.pbix)

---

## Power BI Page 1 — Operating & Debt Performance

![Best Buy LBO Power BI Page 1](Power%20Bi%20Part%201%20-%20LBO.png)

This page summarizes the operating and deleveraging trends that drive the LBO.

### EBITDA Growth

EBITDA increases from approximately **$2.27 billion in Year 1 to $2.63 billion in Year 5**.

### Annual Debt Repayment

Annual debt repayment increases from approximately **$588.8 million to $939.3 million** as the company's cash generation improves.

### Debt Paydown

Ending debt declines from approximately **$10.51 billion in Year 1 to $7.35 billion in Year 5**.

### Cash Interest Expense

Cash interest expense declines from approximately **$810 million in Year 1 to $613 million in Year 5** as debt is repaid.

Together, these visuals show the core LBO operating story:

**Higher EBITDA → stronger cash flow → greater debt repayment → lower interest expense.**

---

## Power BI Page 2 — LBO Returns & Leverage

![Best Buy LBO Power BI Page 2](Power%20Bi%20Part%202%20-%20LBO.png)

This page focuses on leverage reduction and sponsor value creation.

### Leverage Reduction

Debt / EBITDA declines from **4.62x to 2.79x**, while Net Debt / EBITDA declines from **4.40x to 2.60x**.

### Sponsor Return Growth

Initial sponsor equity of approximately **$11.23 billion** grows to an exit equity value of approximately **$16.83 billion**.

### Exit Value Components

| Component             | Value ($mm) |
| --------------------- | ----------: |
| Exit Enterprise Value |    23,675.6 |
| Ending Debt           |     7,347.7 |
| Cash                  |       500.0 |
| Exit Equity Value     |    16,827.9 |

The relationship is:

**Exit Enterprise Value − Ending Debt + Cash = Exit Equity Value**

---

# LBO Investment Takeaway

The model demonstrates that Best Buy has several characteristics that can support an LBO:

* Meaningful and relatively stable EBITDA
* Strong operating cash generation
* Moderate capital expenditure requirements
* Capacity to carry acquisition leverage
* Significant debt paydown through a 100% cash sweep
* Declining leverage and interest expense during the holding period

However, the base-case transaction also requires a large **$11.23 billion sponsor equity contribution**. Despite approximately **$3.75 billion of debt reduction** over five years, the sponsor reaches only **1.50x MOIC and an 8.4% IRR**.

This suggests that, under the modeled assumptions, Best Buy is capable of supporting an LBO structure but the transaction would likely require improved economics to generate a more compelling private equity return.

Potential return improvements could come from:

* Lower acquisition price or acquisition premium
* Higher operating growth
* Greater EBITDA margin expansion
* Faster debt repayment
* Lower financing costs
* Lower initial sponsor equity requirement
* Higher exit valuation

---

# Skills Demonstrated

This project demonstrates practical experience in:

* Leveraged Buyout (LBO) modeling
* Historical financial statement analysis
* Transaction assumptions
* Sources & Uses analysis
* Debt financing and leverage analysis
* Five-year operating forecasting
* EBITDA and margin forecasting
* Working capital forecasting
* Free cash flow analysis
* Debt amortization and cash sweep modeling
* Interest expense modeling
* Sponsor equity analysis
* MOIC and IRR calculations
* Excel financial modeling
* Power BI dashboard development
* Financial data visualization
* Investment analysis and written financial commentary

---

# Tools Used

* **Microsoft Excel** — LBO model, forecasts, debt schedule, and sponsor returns
* **Microsoft Power BI** — dashboard and visualization
* **Financial Modeling** — transaction structure, operating forecast, leverage, debt paydown, and return analysis

---

# Project Files

| File                                                   | Description                                        |
| ------------------------------------------------------ | -------------------------------------------------- |
| [`Best Buy LBO(3).xlsx`](Best%20Buy%20LBO%283%29.xlsx) | Full Best Buy LBO Excel model                      |
| [`LBO(2).pbix`](LBO%282%29.pbix)                       | Two-page Power BI dashboard                        |
| `Cover Page - LBO.png`                                 | Excel cover page screenshot                        |
| `Historicals - LBO.png`                                | Historical financial analysis screenshot           |
| `Assumptions Part 1 - LBO.png`                         | Transaction and operating assumptions screenshot   |
| `Assumptions Part 2 - LBO.png`                         | Debt and exit assumptions screenshot               |
| `Sources and Uses - LBO.png`                           | Sources & Uses screenshot                          |
| `Operating Forecast Part 1 - LBO.png`                  | Revenue and profitability forecast screenshot      |
| `Operating Forecast Part 2 - LBO.png`                  | Cash flow drivers screenshot                       |
| `Debt Schedule Part 1 - LBO.png`                       | Cash flow and debt paydown screenshot              |
| `Debt Schedule Part 2 - LBO.png`                       | Debt balances and interest schedule screenshot     |
| `Returns LBO.png`                                      | Returns analysis screenshot                        |
| `Power Bi Part 1 - LBO.png`                            | Power BI operating and debt dashboard screenshot   |
| `Power Bi Part 2 - LBO.png`                            | Power BI returns and leverage dashboard screenshot |

---

## Author

**Hilal S. Berhe**

August 2026

---

## Disclaimer

This project was created for **educational, portfolio, and financial modeling purposes**. It is not investment advice, a recommendation to buy or sell securities, or an indication of an actual proposed transaction involving Best Buy Co., Inc. Model outputs depend on the assumptions used and are intended to demonstrate LBO modeling and analytical skills.
::: 
