# Alphabet (GOOG): DCF Valuation Built on a 3-Statement History

**Individual project** · Khang Tran

A five-year unlevered DCF of Alphabet Inc. built on top of five years of 10-K financial statements, with Bear, Base and Bull cases and a trading comparables cross-check against Microsoft, Meta, Amazon and Apple. Every forecast assumption is a formula on the company's own reported numbers, so the same method works for any company.

## How the model works

1. **Three statements from the 10-K (FY2021-FY2025, $ millions).** Income statement, balance sheet (2020-2025) and cash flow statement, taken from SEC EDGAR. Built-in checks: assets = liabilities + equity, cash flow ending cash = balance sheet cash, and calculated operating income and net income = reported. All checks are 0.
2. **Historical drivers.** Revenue growth, EBITDA margin, effective tax rate, CapEx % of revenue, D&A vs. past CapEx, and net working capital % of revenue, all calculated from the statements.
3. **Scenarios by rule.** Base = the 5-year median. Bear and Bull = the weaker and stronger quartile of each driver. Quartiles keep one unusual year, like 2021's 41% rebound, from driving a whole case. 2026E revenue growth uses actual Q1-Q3 2026 results, 2026E CapEx uses company guidance, and terminal growth comes from the Federal Reserve's long-run inflation and real GDP projections.
4. **Free cash flow.** EBIT = EBITDA − D&A, and D&A follows the prior two years of CapEx. Net working capital = total current assets − total current liabilities, and the change in NWC comes from that. Alphabet's NWC has been 21%-48% of revenue (Base case: the 29% median), so revenue growth uses cash.
5. **Valuation.** WACC by CAPM, mid-year discounting, Gordon Growth terminal value, and a bridge that adds cash, marketable securities and non-marketable investments and subtracts debt. Three 5×5 sensitivity tables re-run the full DCF in every cell.

Every hardcoded input is blue and carries a source comment.

## Key results

| Case | Value per share | vs. $264.80 price (Dec 11, 2026) |
|---|---|---|
| Bear | about $44 | -83% |
| Base | about $96 | -64% |
| Bull | about $148 | -44% |

- The main driver is CapEx. Alphabet guides to $195B-$205B of 2026 CapEx, more than double 2025, so free cash flow is negative in 2026-2027 even with revenue up about 24% in 2026.
- WACC is 11.0%, driven by a 4.92% 10-year Treasury yield and a 1.25 beta.
- The terminal value is most of the enterprise value, because near-term cash flow is negative. The implied exit multiple is about 6.8x 2030E EBITDA in the Base case, vs. a peer median of about 17.7x today. Trading comparables imply about $229 (EV/EBITDA) to $314 (EV/Revenue) per share.
- Takeaway: if Alphabet repeats its 2021-2025 track record, the DCF cannot reach today's price. The market is pricing a payoff from AI spending that is stronger than anything in Alphabet's reported history.

## Files

| File | What it is |
|---|---|
| `GOOG_DCF_Model.xlsx` | The full model with live formulas: Assumptions, WACC, Income Statement, Balance Sheet, Cash Flow, FCF Projection, DCF Valuation, Comparable Companies |

Sources: Alphabet Form 10-K filings FY2021-FY2025 (SEC EDGAR XBRL); Alphabet quarterly earnings releases (2025-2026) and Q3 2026 earnings call; Federal Reserve Summary of Economic Projections (Dec 9, 2026); Microsoft, Meta, Amazon and Apple Form 10-K filings; market prices as of December 2026.
