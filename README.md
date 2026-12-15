# Fund Tax Check: 2025 US Mutual Fund & ETF State Tax Dataset (CC0 1.0)

Machine-readable CSV export of **1,641 verified US mutual funds and ETFs across 7 major issuers** (Fidelity, Vanguard, Schwab, iShares, State Street SPDR, J.P. Morgan, and PIMCO) parsed deterministically from official 2025 issuer tax supplement PDFs and ICI spreadsheets.

- **Interactive Web Lookup & Zero-Upload 1099 Workpaper:** [https://fundtaxcheck.com](https://fundtaxcheck.com)
- **Stateless Remote MCP Server (Claude, ChatGPT, Cursor, Gemini CLI):** `https://fundtaxcheck.com/mcp`
- **Official MCP Registry:** `com.fundtaxcheck/fund-tax-check`
- **License:** CC0 1.0 Universal (Public Domain Dedication)

## Files Included (SHA-256 Verified in `MANIFEST.json`)

| File | Rows | Description |
| --- | ---: | --- |
| `usgo_2025.csv` | 1,557 | 2025 US Government Obligations income % (`usgo_pct`), explicit CA/NY/CT 50% quarterly asset test pass/fail (`meets_ca_ny_ct_50pct`), verified Mod-10 CUSIPs (`248` funds), and primary issuer PDF URLs + SHA-256 hashes. |
| `muni_state_2025.csv` | 3,218 | 2025 municipal bond state-by-state and US territory income allocations across 77 municipal funds. |
| `amt_2025.csv` | 46 | 2025 Federal Alternative Minimum Tax (AMT) private-activity bond percentages. |
| `sources_2025.csv` | 12 | Primary source manifest with exact issuer document titles, URLs, SHA-256 checksums, and verification dates. |

## Methodology Highlights
- **Zero LLM extraction:** Every percentage is parsed deterministically in Python from primary issuer supplements.
- **CA/NY/CT 50% Asset Floor:** Derived strictly from explicit issuer footnotes and ICI threshold flags, never guessed from income share (for example, 2025 `SPAXX` earned 50.90% USGO income yet failed the 50% asset test; 2025 `BLV` earned 45.90% USGO income yet passed).
- **Verified CUSIPs Only:** Every non-null CUSIP is Mod-10 check-digit valid and verified against official issuer documents or OpenFIGI; unverified CUSIPs are left blank rather than guessed.

## Citation (BibTeX)
```bibtex
@dataset{ali2026fundtaxcheck,
  author       = {Hafiz Sohaib Ali},
  title        = {Fund Tax Check: 2025 US Mutual Fund and ETF State Tax Dataset},
  year         = {2026},
  version      = {2026.12.15},
  publisher    = {Fund Tax Check},
  url          = {https://fundtaxcheck.com}
}
```

## Disclaimer
Informational dataset compiled from public issuer tax supplements, not tax or legal advice. Verify all figures against official issuer documents and consult a qualified tax professional.
