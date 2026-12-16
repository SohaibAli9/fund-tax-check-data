# Fund Tax Check: 2025 US Mutual Fund & ETF State Tax Dataset (CC0 1.0)

Machine-readable CSV export of **3,227 verified US mutual funds and ETFs across 16 major issuers** (Fidelity, Vanguard, Schwab, iShares, State Street SPDR, J.P. Morgan, PIMCO, Dimensional, T. Rowe Price, Federated Hermes, Goldman Sachs, Dodge & Cox, Northern Funds, Janus Henderson, DoubleLine, and Columbia Threadneedle) parsed deterministically from official 2025 issuer tax supplement PDFs, HTML tables, and ICI spreadsheets.

- **Interactive Web Lookup & Zero-Upload 1099-DIV Workpaper:** [https://fundtaxcheck.com](https://fundtaxcheck.com) | [1099 Workpaper](https://fundtaxcheck.com/1099-workpaper)
- **All 16 Verified Issuer Directories:** [https://fundtaxcheck.com/issuers](https://fundtaxcheck.com/issuers) ([Fidelity](https://fundtaxcheck.com/issuers/fidelity), [Vanguard](https://fundtaxcheck.com/issuers/vanguard), [Schwab](https://fundtaxcheck.com/issuers/schwab), [iShares](https://fundtaxcheck.com/issuers/ishares), [SPDR](https://fundtaxcheck.com/issuers/spdr), [PIMCO](https://fundtaxcheck.com/issuers/pimco), [Dimensional](https://fundtaxcheck.com/issuers/dimensional), [T. Rowe Price](https://fundtaxcheck.com/issuers/t-rowe-price), and 8 more)
- **2026 Issuer Release Tracker & 50% Rule Trap Report:** [2026 Tracker](https://fundtaxcheck.com/2026-tracker) | [50% Rule Tax Trap Report](https://fundtaxcheck.com/2026-tax-trap-report) | [MFPco Alternative](https://fundtaxcheck.com/compare/mfpco-alternative)
- **Commercial 2026 Live Data Feed & API:** [https://fundtaxcheck.com/data-api](https://fundtaxcheck.com/data-api)
- **Stateless Remote MCP Server (Claude, ChatGPT, Cursor, Gemini CLI):** `https://fundtaxcheck.com/mcp` ([Setup Guide](https://fundtaxcheck.com/mcp-guide))
- **Official MCP Registry:** `com.fundtaxcheck/fund-tax-check`
- **License:** CC0 1.0 Universal (Public Domain Dedication)

## Verified 2025 Flagship Funds Quick Reference

| Ticker | Issuer | Verified CUSIP | 2025 USGO % | CA / NY / CT 50% Asset Test | Interactive State Calculator |
| --- | --- | --- | ---: | --- | --- |
| **SPAXX** | Fidelity | `31617H102` | 50.90% | **Failed (0% CA/NY/CT exempt)** | [SPAXX California Calculator](https://fundtaxcheck.com/fund/spaxx/california) |
| **FDLXX** | Fidelity | `31617H300` | 98.67% | Passed | [FDLXX California Calculator](https://fundtaxcheck.com/fund/fdlxx/california) |
| **VUSXX** | Vanguard | `921932109` | 100.00% | Passed | [VUSXX California Calculator](https://fundtaxcheck.com/fund/vusxx/california) |
| **VMFXX** | Vanguard | `922906300` | 66.61% | Passed | [VMFXX California Calculator](https://fundtaxcheck.com/fund/vmfxx/california) |
| **SNSXX** | Schwab | `808515548` | 99.99% | Passed | [SNSXX California Calculator](https://fundtaxcheck.com/fund/snsxx/california) |
| **SGOV** | iShares | `46436E718` | 95.14% | Passed | [SGOV California Calculator](https://fundtaxcheck.com/fund/sgov/california) |
| **BIL** | SPDR | `78468R663` | 97.26% | Passed | [BIL New York Calculator](https://fundtaxcheck.com/fund/bil/new-york) |
| **VBIL** | Vanguard | `922040845` | 100.00% | Passed | [VBIL California Calculator](https://fundtaxcheck.com/fund/vbil/california) |
| **BLV** | Vanguard | `921937793` | 45.90% | **Passed (under 50% income, passed assets)** | [BLV California Calculator](https://fundtaxcheck.com/fund/blv/california) |
| **VTEB** | Vanguard | `922907746` | Muni Box 12 | Failed CA 50% muni floor (15.89% CA) | [VTEB California Calculator](https://fundtaxcheck.com/fund/vteb/california) |

Side-by-side comparisons: [SPAXX vs. FDLXX](https://fundtaxcheck.com/compare/spaxx-vs-fdlxx) | [SPAXX vs. VUSXX](https://fundtaxcheck.com/compare/spaxx-vs-vusxx) | [SGOV vs. BIL](https://fundtaxcheck.com/compare/sgov-vs-bil) | [Best Treasury Funds for California](https://fundtaxcheck.com/best-treasury-funds/california) | [Best Treasury Funds for New York](https://fundtaxcheck.com/best-treasury-funds/new-york)

## Files Included (SHA-256 Verified in `MANIFEST.json`)

| File | Rows | Description |
| --- | ---: | --- |
| `usgo_2025.csv` | 2,758 | 2025 US Government Obligations income % (`usgo_pct`), explicit CA/NY/CT 50% quarterly asset test pass/fail (`meets_ca_ny_ct_50pct`, blank when issuer supplement does not state qualification), verified Mod-10 CUSIPs (776 funds), and primary issuer PDF URLs + SHA-256 hashes. |
| `muni_state_2025.csv` | 5,957 | 2025 municipal bond state-by-state and US territory income allocations across 152 municipal funds (including Vanguard official 2025 Utah reciprocal insert `mbit-012026.pdf`). |
| `amt_2025.csv` | 104 | 2025 Federal Alternative Minimum Tax (AMT) private-activity bond percentages. |
| `foreign_2025.csv` | 451 | 2025 Form 1116 Foreign Tax Credit foreign source income and qualified dividend percentages (with date-varying flags). |
| `sources_2025.csv` | 26 | Primary source manifest with exact issuer document titles, URLs, SHA-256 checksums, and verification dates. |

## Methodology Highlights
- **Zero LLM extraction:** Every percentage is parsed deterministically in Python from primary issuer supplements.
- **CA/NY/CT 50% Asset Floor:** Derived strictly from explicit issuer footnotes and ICI threshold flags, never guessed from income share (for example, 2025 `SPAXX` earned 50.90% USGO income yet failed the 50% asset test; 2025 `BLV` earned 45.90% USGO income yet passed).
- **Verified CUSIPs Only:** Every non-null CUSIP is Mod-10 check-digit valid and verified against official issuer documents, SEC 13F filings, or OpenFIGI; unverified CUSIPs are left blank rather than guessed.

## Disclaimer
Informational dataset compiled from public issuer tax supplements, not tax or legal advice. Verify all figures against official issuer documents and consult a qualified tax professional.
