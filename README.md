# Equity valuation

Valuation models of listed companies in Excel. One folder per company, with the model and a one-page summary.

| Company | Price | Bear | Base | Bull | Files |
|---|---:|---:|---:|---:|---|
| ASML | €1,254 | 573 | **1,039** | 1,417 | [Excel](asml/ASML_valuation.xlsx) · [PDF](asml/ASML_model.pdf) · [Summary](asml/ASML_one_pager.pdf) |
| Microsoft | $459 | 205 | **344** | 470 | [Excel](microsoft/MSFT_valuation.xlsx) · [PDF](microsoft/MSFT_model.pdf) · [Summary](microsoft/MSFT_one_pager.pdf) |
| JPMorgan | $308 | 201 | **293** | 346 | [Excel](jpmorgan/JPM_valuation.xlsx) · [PDF](jpmorgan/JPM_model.pdf) · [Summary](jpmorgan/JPM_one_pager.pdf) |

Values per share. Prices at 22 December 2026.

## Methods

- **ASML:** DCF with sales built from units and prices
- **Microsoft:** DCF by segment, with capex, leases and depreciation modelled apart
- **JPMorgan:** excess return on tangible equity, checked with the dividends that CET1 rules allow and with P/TBV against ROTCE. No DCF, because debt is the raw material of a bank

All models have linked financial statements, a CAPM discount rate, three cases, sensitivity tables, trading multiples and a check of what the share price already assumes.

## Notes

Inputs are in blue, with the source next to each one. Accounts come from company filings. Forecasts are my own.

Next: Eli Lilly, GE Vernova, Safran.

José Sá Nunes. For learning purposes, not investment advice.
