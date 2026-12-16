# Fund Tax Check: 2025 US Mutual Fund & ETF State Tax Dataset (CC0 1.0)

Machine-readable CSV export of **3,227 verified US mutual funds and ETFs across 16 major issuers** (Fidelity, Vanguard, Schwab, iShares, State Street SPDR, J.P. Morgan, PIMCO, Dimensional, T. Rowe Price, Federated Hermes, Goldman Sachs, Dodge & Cox, Northern Funds, Janus Henderson, DoubleLine, and Columbia Threadneedle) parsed deterministically from official 2025 issuer tax supplement PDFs, HTML tables, and ICI spreadsheets.

- **Interactive Web Lookup & Zero-Upload 1099 Workpaper:** [https://fundtaxcheck.com](https://fundtaxcheck.com)
- **Commercial 2026 Live Data Feed & API:** [https://fundtaxcheck.com/data-api](https://fundtaxcheck.com/data-api)
- **Stateless Remote MCP Server (Claude, ChatGPT, Cursor, Gemini CLI):** `https://fundtaxcheck.com/mcp`
- **Official MCP Registry:** `com.fundtaxcheck/fund-tax-check`
- **License:** CC0 1.0 Universal (Public Domain Dedication)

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
