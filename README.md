<div align="center">

# IPO Terminal — BEI 2026

**An interactive research terminal that converts Indonesian IPO prospectus data into comparable valuation, risk, allocation, and trading scenarios.**

[Open the terminal](https://saham-ipo.vercel.app/)

![Financial analytics](https://img.shields.io/badge/Financial_Analytics-120B0A?style=flat-square&logo=googleanalytics&logoColor=F6C453)
![Decision support](https://img.shields.io/badge/Decision_Support-120B0A?style=flat-square&logo=databricks&logoColor=5EEAD4)
![Static application](https://img.shields.io/badge/Runtime-Static_HTML-120B0A?style=flat-square&logo=html5&logoColor=FF7A59)

</div>

![IPO Terminal preview](docs/preview.png)

## The decision problem

IPO prospectuses contain valuable information, but comparing issuers requires moving between valuation, financial health, offer structure, listing schedules, allocation mechanics, and underwriter history. A headline ranking without those trade-offs can be misleading.

IPO Terminal structures the evidence into a repeatable decision interface for two distinct perspectives: short-term traders and long-term investors.

## Evidence at a glance

| System scope | Current implementation |
|---|---:|
| IPO candidates | 6 issuers |
| Scoring dimensions | 7 |
| Decision personas | Trader · Investor |
| Analytical modules | 9 interactive views |
| Runtime dependencies | None |

The current data snapshot covers preliminary prospectuses and audited financial information available for the June–July 2026 listing cycle.

## Decision architecture

```mermaid
flowchart LR
    A["Prospectus data"] --> D["Normalized issuer model"]
    B["Audited financials"] --> D
    C["Underwriter history"] --> D
    D --> E["Valuation and fundamentals"]
    D --> F["Offer and allocation mechanics"]
    D --> G["ARA scenario engine"]
    D --> H["Risk and liquidity assessment"]
    E --> I["Seven-dimension scorecard"]
    F --> I
    G --> I
    H --> I
    I --> J["Trader ranking"]
    I --> K["Investor ranking"]
```

## What the terminal delivers

- Comparable PER, PBV, ROE, DER, margin, and market-cap views.
- Minimum-order and indicative allocation calculations.
- Optimistic ARA price-path simulations.
- Listing calendar and schedule-collision signals.
- Underwriter track-record context.
- Trader and investor scorecards with different weights.
- Issuer-level strengths, risks, and use-of-funds summaries.
- Light and dark display modes.

## Scoring model

Every issuer is assessed across:

1. Valuation.
2. Fundamentals.
3. Balance-sheet health.
4. Moat and business quality.
5. Potential ARA behavior.
6. Risk protection.
7. Liquidity.

The **trader** view gives more weight to ARA potential and liquidity. The **investor** view emphasizes fundamentals, valuation, balance-sheet strength, and business quality. The score is an explicit comparison framework—not a prediction of future returns.

## Research boundaries

- Prospectus values are normalized into a common issuer model.
- Upper offer prices are used where a conservative valuation comparison is needed.
- Underwriter history is treated as context, not a guarantee.
- Simultaneous listing dates reduce the ARA-potential component because retail attention and capital may be divided.
- Every issuer includes qualitative risk notes alongside numeric scoring.

## Run locally

No package installation or build step is required.

```bash
git clone https://github.com/akbaralqahri/SahamIPO.git
cd SahamIPO
python -m http.server 8000
```

Open `http://localhost:8000`.

## Repository map

```text
index.html                    production IPO Terminal
dashboard-analisis-ipo.html   earlier analytical dashboard
prototype-gallery.html        UI and interaction explorations
ringkasan-keputusan-ipo.md    written decision summary
```

## Data freshness and responsible use

- The terminal is a dated research snapshot; offer prices, allocations, schedules, and market conditions can change.
- ARA scenarios illustrate exchange-limit mechanics and are not expected-price forecasts.
- Small-cap IPOs can have severe liquidity and allocation risk.
- This project is educational analysis, not financial advice or a recommendation to buy or sell securities.
- Users should verify current information through official IDX, e-IPO, and issuer disclosures before making decisions.

---

Built by [Muhammad Ali Akbar Al-Qahri](https://github.com/akbaralqahri) as a financial-analytics and decision-interface case study.
