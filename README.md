# Valuation of Hau Giang Pharmaceutical (HOSE: DHG)

A discounted cash flow (FCFF) valuation of Hau Giang Pharmaceutical JSC (HOSE: DHG), prepared as a group project (team of 4) for the course **Advanced Financial Management** at the University of Economics and Law, VNU-HCM, November 2025.

> Academic project for learning purposes. It is not investment advice.

## Result

| Item | Value |
|---|---|
| WACC | 11.68% |
| Terminal growth rate (g) | 5.0% |
| Enterprise value | VND 12,607.7 billion |
| Net cash (negative net debt) | VND 2,084 billion |
| Equity value | VND 14,691.7 billion |
| Shares outstanding | 130,746,071 |
| **Intrinsic value per share** | **VND 112,368** |
| Reference market price | VND 102,800 (value is ~9.3% above market) |

The terminal value accounts for about 77% of enterprise value, so the result is sensitive to WACC and g.

Value per share (VND) when WACC and terminal growth change, computed from the model's FCFF forecast:

| WACC \ g | 4.0% | 5.0% | 5.5% |
|---|---|---|---|
| 10.68% | 115,658 | 130,007 | 139,259 |
| 11.68% | 102,131 | **112,368** | 118,729 |
| 12.68% | 91,738 | 99,341 | 103,936 |

## Method

1. **Business and industry analysis** – 2020–2024 financials, the pharmaceutical industry and DHG's competitive position (Porter's five forces).
2. **FCFF forecast, 2025–2029** (Excel) – documented assumptions for revenue growth, cost ratios, working capital and capex. Forecast FCFF: 644.6 / 711.4 / 798.8 / 944.3 / 1,068.2 (VND billion).
3. **Cost of capital (WACC)** – CAPM for the cost of equity; cost of debt = risk-free rate + credit spread.
4. **Terminal value** – Gordon growth with g = 5%.
5. **Equity value** – enterprise value + net cash, divided by shares outstanding.

## My contribution

I was responsible for the **cost of capital (WACC)**:

- DHG's own beta was distorted by low trading liquidity, so I used an **industry beta re-levered to DHG's capital structure** instead.
- I estimated the cost of debt as the risk-free rate plus a credit spread, and combined the components using DHG's capital structure to reach a WACC of 11.68%.
- The rest of the team built the operating forecast and the report; we reviewed the model together.

## Repository contents

- Excel valuation model (FCFF forecast, WACC and sensitivity)
- Full report (PDF)

## Notes and limitations

- Inputs come from DHG's published financial statements and public market data; see the report for sources. No licensed or paid datasets are redistributed here.
- The valuation relies on forecast assumptions and a terminal value of about 77% of enterprise value, so small changes in WACC or g move the result noticeably (see the sensitivity table).

## Team

Group of 4 students, University of Economics and Law, VNU-HCM.
