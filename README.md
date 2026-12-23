# Equity valuation

Bank-style valuations of listed companies, built in Excel. Each company gets a full model, a one-page summary and the method that fits its sector.

| Company | Sector | Price | Base case | Bear to bull | Files |
|---|---|---:|---:|---:|---|
| **ASML** | Chip equipment | €1,254 | **€1,039** | 573 to 1,417 | [Summary](asml/ASML_one_pager.pdf) · [Model (PDF)](asml/ASML_model.pdf) · [Model (Excel)](asml/ASML_valuation.xlsx) |

Prices at 22 December 2026. Next: Microsoft, then Eli Lilly, Safran and GE Vernova.

## ASML

**The price is demanding, not absurd.** ASML is the only maker of EUV lithography systems. To justify EUR 1,254, sales would have to grow 11.8% a year until 2036. My base case has 9.3%. If I use an exit multiple of 15x EBITDA for the terminal value instead of Gordon growth, the base case goes from EUR 1,039 to EUR 1,302.

![Value per share by method](images/asml_football_field.png)

| | Bear | Base | Bull |
|---|---:|---:|---:|
| DCF value per share (EUR) | 573 | **1,039** | 1,417 |
| Against the share price | -54% | -17% | +13% |
| Sales growth per year, 2026-36 | 4.0% | 9.3% | 12.2% |
| EBIT margin in 2036 | 38.0% | 43.0% | 47.0% |

### Sales are built from units and prices

EUV and immersion systems are units x price. The result is checked against the forecast for the whole wafer fab equipment market.

![ASML net sales by source](images/asml_sales.png)

### From sales to free cash flow

Base case, EUR millions. The model runs to 2036.

![Base case free cash flow](images/asml_dcf.png)

### Sensitivity of the base case (EUR per share)

| WACC / growth | 1.5% | 2.0% | 2.5% | 3.0% | 3.5% |
|---|---:|---:|---:|---:|---:|
| **9.0%** | 1,125 | 1,156 | 1,191 | 1,232 | 1,281 |
| **9.5%** | 1,056 | 1,081 | 1,109 | 1,142 | 1,181 |
| **10.0%** | 994 | 1,015 | **1,039** | 1,065 | 1,096 |
| **10.5%** | 940 | 957 | 977 | 998 | 1,023 |
| **11.0%** | 891 | 906 | 922 | 940 | 960 |

## What is in the model

| Sheet | Content |
|---|---|
| Summary | Result, reverse DCF and football field |
| Assumptions | Every input, with its source or reason. Cell `C5` switches between bear, base and bull |
| Revenue | Sales by technology, three cases |
| Financials | Income statement, balance sheet and cash flow, linked, 2021 to 2036 |
| WACC | Beta measured four ways, country risk weighted by sales |
| DCF | Three cases, three sensitivity tables, reverse DCF |
| Comps | Five peers and ASML's own history |
| Precedents | Past deals in the sector, for reference |
| Sources and Checks | 34 sources with links, and tests against the reported accounts |

Blue numbers are inputs, black numbers are formulas.

## Each sector needs its own method

| Company | Main method | Why |
|---|---|---|
| ASML | DCF with sales by technology | Close to a monopoly, but customers invest in cycles |
| Microsoft | DCF by segment, with capex apart | Data centre spending distorts EBITDA |
| Eli Lilly | DCF by drug, with patent dates | Value depends on a few products that expire |
| Safran | DCF, with sum of the parts as a check | Engines sell at low margins and profit comes from decades of service |
| GE Vernova | Sum of the parts and DCF | Three businesses with very different margins |

## Limits

* The result depends a lot on beta and on the terminal value. The DCF sheet shows how much each choice is worth.
* Sales after 2028 are my own estimates. SEMI forecasts stop in 2028 and ASML's 2030 target (EUR 44bn to 60bn) is already out of date.
* Peer multiples come from a free data provider and the price dates differ by a few days.

José Sá Nunes · [josepaulonunes.github.io](https://josepaulonunes.github.io) · Educational project, not investment advice.
