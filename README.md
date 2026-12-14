# Valuation and M&A Models

**Khang Tran** · M.S. Finance and MBA candidate, Portland State University

Excel valuation and deal models built the way an investment banking analyst would build them: three statements from the 10-K first, then assumptions taken from those numbers, then the valuation.

| Project | What it shows | Key result |
|---|---|---|
| [Alphabet (GOOG) DCF](alphabet-dcf) | 5-year 3-statement history, rule-based Bear/Base/Bull cases, WACC by CAPM, three sensitivity tables and a trading comps check | Base case about $96 per share vs. a $264.80 price (Dec 11, 2026): the market is pricing in more than Alphabet's past results support |
| [Take-Two / Zynga buy-side model](take-two-zynga-buyside) | Deal terms with the collar, comps and precedents, DCF with synergies, accretion/dilution, and a look-back at what happened after closing | $9.86 offer (64% premium); goodwill later impaired by $5.9B |
| [Bank of America IB job simulation](bofa-webflix-nintendo) | Buyer financial summary, Nintendo DCF with sensitivity tables, company profile and SWOT | Implied Nintendo EV of $69.6B ($78.71 per share) |

## Model standards

- Blue = typed inputs with a source comment. Black = formulas. Green = links to other sheets.
- Every forecast assumption is a formula on reported numbers, so the method works for any company.
- Checks (balance sheet, cash tie-out) are built into each model and equal zero.

## Related work

- [Financial statement analysis](https://github.com/trmkhang56/financial-statement-analysis) · [Derivatives and risk models](https://github.com/trmkhang56/derivatives-and-risk-models)
