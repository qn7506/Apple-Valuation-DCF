# Apple Valuation — DCF & Comparable Companies

Personal finance project valuing Apple Inc. from its FY25–FY26 consolidated financial statements.

## What's inside

- `FY26_Consolidated_Statements-caf44ee5.xlsx` — the valuation workbook:
  - **BS / P&L** — consolidated balance sheet and income statement, FY25–FY26
  - **Ratios** — liquidity, leverage, profitability, and efficiency ratios
  - **DCF** — 5-year segment-level revenue forecast (iPhone, Mac, iPad, Wearables, Services), free cash flow, WACC build-up, and a live WACC / terminal-growth sensitivity table
  - **Comps** — trading multiples vs. Microsoft and Alphabet
- `FY26_Q4_Consolidated_Financial_Statements.pdf` — Apple's original FY26 Q4 consolidated statements used as the source.

## Key assumptions

- WACC: 10.51% (risk-free rate 4.88%, beta 1.15, equity risk premium 5%, after-tax cost of debt 3.32%)
- Terminal growth: 2.5%
- Operating margin held around 32.5% after FY27

## Conclusion

The DCF values Apple at about **$143.88/share**, and peer multiples imply roughly **$161–$193/share**, both well below the $332.47 market price (Dec 14, 2026). The gap mainly reflects the discount rate: the market price implies a required return closer to ~6.5%, versus the 10.51% WACC used here. Conclusion: hold for existing holders, not a buy at that price.

## Limitations

- Terminal value is about 70% of enterprise value, so the result is sensitive to WACC and terminal growth (see the sensitivity table).
- Only two comps peers (Microsoft, Alphabet).
- Free cash flow does not deduct share-based compensation.
