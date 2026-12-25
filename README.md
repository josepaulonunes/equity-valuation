# Equity valuation

Valuation models of listed companies in Excel. One folder per company, with the model and a one-page summary.

| Company | Price | Bear | Base | Bull | Similar companies | Files |
|---|---:|---:|---:|---:|---|---|
| ASML | €1,254 | 588 | **1,049** | 1,423 | Lam Research, Applied Materials* | [Excel](asml/ASML_valuation.xlsx) · [PDF](asml/ASML_model.pdf) · [Summary](asml/ASML_one_pager.pdf) |
| Microsoft | $459 | 196 | **328** | 448 | Alphabet, Oracle | [Excel](microsoft/MSFT_valuation.xlsx) · [PDF](microsoft/MSFT_model.pdf) · [Summary](microsoft/MSFT_one_pager.pdf) |
| JPMorgan | $308 | 194 | **281** | 333 | Bank of America, Citigroup | [Excel](jpmorgan/JPM_valuation.xlsx) · [PDF](jpmorgan/JPM_model.pdf) · [Summary](jpmorgan/JPM_one_pager.pdf) |
| Eli Lilly | $1,322 | 341 | **769** | 1,314 | Novo Nordisk, AstraZeneca | [Excel](lilly/LLY_valuation.xlsx) · [PDF](lilly/LLY_model.pdf) · [Summary](lilly/LLY_one_pager.pdf) |
| GE Vernova | $799 | 199 | **442** | 775 | Siemens Energy, Mitsubishi Heavy | [Excel](gevernova/GEV_valuation.xlsx) · [PDF](gevernova/GEV_model.pdf) · [Summary](gevernova/GEV_one_pager.pdf) |
| Safran | €324 | 109 | **170** | 215 | GE Aerospace, MTU | [Excel](safran/SAF_valuation.xlsx) · [PDF](safran/SAF_model.pdf) · [Summary](safran/SAF_one_pager.pdf) |
| Cameco | $67 | 18 | **33** | 48 | Kazatomprom, NexGen | [Excel](cameco/CCJ_valuation.xlsx) · [PDF](cameco/CCJ_model.pdf) · [Summary](cameco/CCJ_one_pager.pdf) |

Values per share. Prices at 22 December 2026. Similar companies are others that the same model can value, with their own numbers.

\* They do not report units and prices, so their equipment sales have to come from market share. The rest of the model is the same.

## Methods

- **ASML:** DCF with sales built from units and prices
- **Microsoft:** DCF by segment, with capex, leases and depreciation modelled apart
- **JPMorgan:** excess return on tangible equity, checked with the dividends that CET1 rules allow and with P/TBV against ROTCE. No DCF, because debt is the raw material of a bank
- **Eli Lilly:** DCF by medicine, with patients, net price, probability of approval and patent expiry. Future R&D is valued on a separate line
- **GE Vernova:** DCF by segment, from orders, backlog and turbine deliveries, with the end of the gas turbine cycle and customer advances shown apart
- **Safran:** DCF by segment, with the engine fleet by age, shop visits, contracts paid per flying hour, dollar hedges and forward exchange rates after them
- **Cameco:** sum of the parts. Each mine is valued until its reserves end, with signed contracts on a separate line. Westinghouse has its own DCF, with a probability for each reactor programme

All models have linked financial statements, a CAPM discount rate, three cases, sensitivity tables, trading multiples and a check of what the share price already assumes.

## Notes

Inputs are in blue, with the source next to each one. The cells on an orange background are the ones I update after each set of results. Accounts come from company filings. Forecasts are my own.

José Sá Nunes. For learning purposes, not investment advice.
