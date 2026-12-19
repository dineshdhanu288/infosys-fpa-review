# Infosys | Budget variance and rolling forecast

[Excel](https://github.com/dineshdhanu288/infosys-fpa-review/raw/refs/heads/main/portfolio/Infosys_Budget_vs_Actual.xlsx) · [Power BI](https://github.com/dineshdhanu288/infosys-fpa-review/raw/refs/heads/main/portfolio/Infosys_Budget_Review.pbix) · [Portfolio](../README.md)

![Q2 profit review](review.png)

## Why the conclusion changes

The [SIMULATED] budget uses the 23 April 2026 guidance midpoints, 2.5% constant-currency growth with flat exchange rates and a 21% operating margin. The quarter's [SOURCED] profit exceeded this frozen plan. A second comparison asks how much profit the same margin would produce on actual revenue.

| Operating profit walk, ₹ crore | Q1 FY27 | Q2 FY27 |
|---|---:|---:|
| Frozen profit | 9,100.55 | 9,576.47 |
| Sales above budget | +4,875.03 | +3,641.75 |
| Higher allowance for all three costs | −3,851.27 | −2,876.98 |
| **Flexed profit** | **10,124.31** | **10,341.24** |
| Reported profit | 10,163.00 | 10,330.00 |
| **Reported less flexed** | **+38.69** | **−11.24** |

In **FullFlex**, each expense allowance equals budgeted expense divided by budgeted sales, multiplied by actual sales. Q2 cost of sales helped profit by ₹134.75 crore, selling reduced it by ₹9.15 crore and administration reduced it by ₹136.84 crore. Investigate the administration ledger for timing, currency and one-off charges before assigning a cause. The test assumes all costs move with revenue, so it cannot establish productivity.

**Power BI** uses the frozen bridge. Select September 2026 for Q2. The Excel tab **FlexedBudget** isolates cost of sales and **FullFlex** covers all lines. The currency step below is a residual after applying rounded constant-currency growth, not a measured FX gain.

**RollingBuild** projects four quarters. Change Control!B1 to switch the outlook. The original budget stays fixed. At base, published H1 revenue of 97,454 plus H2 of 103,195.51 gives 200,649.51. The quarter sum exceeds published H1 revenue by 1 and falls short of published H1 operating profit by 1 due to rounding. [Compare forecast methods](../P1-Forecast/).

### Infosys | Budget versus actual
FY27 · Simulated April budget compared with sourced quarterly IFRS actuals · INR crore

### Q1 FY27 performance

| Line | Budget | Actual | Profit impact |
|---|---|---|---|
| Revenue | 43,335.97 | 48,211.00 | 4,875.03 |
| Cost of sales | 29,989.29 | 33,033.00 | -3,043.71 |
| Selling and marketing | 2,182.33 | 2,568.00 | -385.67 |
| Administration | 2,063.80 | 2,447.00 | -383.20 |
| Operating profit | 9,100.55 | 10,163.00 | 1,062.45 |

### Q2 FY27 performance

| Line | Budget | Actual | Profit impact |
|---|---|---|---|
| Revenue | 45,602.25 | 49,244.00 | 3,641.75 |
| Cost of sales | 31,557.60 | 33,943.00 | -2,385.40 |
| Selling and marketing | 2,296.45 | 2,489.00 | -192.55 |
| Administration | 2,171.73 | 2,482.00 | -310.27 |
| Operating profit | 9,576.47 | 10,330.00 | 753.53 |

### Q2 operating-profit bridge

| Step | INR crore |
|---|---|
| Budget OP | 9,576.47 |
| CC performance | -444.90 |
| FX and rounding estimate | 4,086.65 |
| Cost of sales | -2,385.40 |
| Selling | -192.55 |
| Administration | -310.27 |
| Reported rounding | 0.00 |
| Actual OP | 10,330.00 |


[Infosys FY26 consolidated IFRS statements](https://www.infosys.com/investors/reports-filings/quarterly-results/2025-2026/q4/documents/consolifrsinr-fy26-q4-and-12m-finstatement.pdf) · [April 2026 guidance](https://www.infosys.com/investors/reports-filings/quarterly-results/2025-2026/q4/documents/ifrs-inr-press-release.pdf) · [H1 FY27 consolidated IFRS statements](https://www.infosys.com/investors/reports-filings/quarterly-results/2026-2027/q2/documents/consolifrsinr-fy27-q2-and-h1-finstatement.pdf)
