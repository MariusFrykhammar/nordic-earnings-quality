# Nordic Earnings Quality Scanner

**Which Nordic companies' profits are not backed by cash?**

Live site: **https://nordic-earnings-quality.vercel.app**

A free research tool that reads the official annual reports of every listed company in Sweden, Norway, Denmark and Finland. For each one, it compares reported profit with the cash its operations actually brought in and shows where the two move apart. Every figure links back to the exact line in the company's own filing.

It is a screening tool, not a verdict. It points to where a closer look is worthwhile and explains why.

---

## What it is

Since 2020, every listed company in the EU and EEA must publish its annual report in a machine-readable format called **ESEF** (European Single Electronic Format). The scanner reads these reports for all Nordic issuers from FY2020 onward. It then presents the results as:

- **Findings:** companies ranked by profit–cash gap, red-flag count or receivables growth. You can filter by country, industry, supersector, market (main or growth), size and flag, share the result as a link, or export it as CSV.
- **Sectors:** peer medians for each ICB supersector, so a company can be read against its group.
- **Company pages:** a profit-versus-cash chart, the red flags with a review checklist, six years of financials (in local currency or EUR), and the closest peers by size.
- **Compare:** up to six companies side by side.
- **Methodology:** every formula, source and limitation, plus the academic references.

Current coverage: **1,207 companies** parsed; **556** ranked. Ranked companies are non-financial, have listed shares and revenue of at least €25m, and report a recent fiscal year. In total, about **89,000** figures link directly to the fact in the source filing.

## How it works

```mermaid
flowchart TD
    A["Annual reports<br/>ESEF filings, FY2020 onward"] --> C
    B["Reference data<br/>GLEIF, ESMA, registries, ECB"] --> C
    C["Pipeline in GitHub Actions<br/>map, compute, flag, validate"] --> D
    D["Published data files<br/>data/*.json, one file per company"] --> E
    E["Website on Vercel<br/>rankings, sectors, company pages"]
```

### 1. The raw material: official filings

ESEF reports are HTML documents in which every number is tagged against the standard IFRS accounting vocabulary. Revenue, operating cash flow and net profit each carry a code a computer can read. The pipeline downloads the reports from [filings.xbrl.org](https://filings.xbrl.org) and keeps only consolidated group figures, dropping segment and subsidiary breakdowns.

Companies don't all tag the same item the same way. One reports `Revenue`, another `RevenueFromContractsWithCustomers`, and a third uses its own custom tag. The mapping layer (`pipeline/mapping.py`) handles this with an ordered list of fallbacks per metric. It accepts a company-specific tag only when it matches unambiguously, in any of five languages. **When nothing matches, the value is shown as "not reported", never guessed.**

### 2. The context: several independent reference sources

A financial filing doesn't say whether the shares are listed, where they trade or what industry the company is in. So the pipeline cross-checks other official or well-established sources:

| Source | Used for |
|---|---|
| [GLEIF](https://www.gleif.org) | Legal names, legal form, registration numbers |
| [ESMA FIRDS](https://registers.esma.europa.eu) + ISO 10383 | Listed shares and trading venue (main market or growth market) |
| Brønnøysundregistrene (NO), PRH/YTJ (FI) | Industry codes (NACE) |
| Euronext | ICB classification for Oslo listings |
| [ECB](https://data.ecb.europa.eu) | Exchange rates for EUR comparisons |
| [Wikidata](https://www.wikidata.org) | Fallback for industry and tickers |

Companies are grouped by **ICB**, the standard used by index providers: 11 industries and 20 supersectors (`pipeline/icb.py`). No single source covers every company, so each one fills the gaps of the others.

### 3. The analysis: metrics and seven red flags

For each company and year, the pipeline computes the standard analyst ratios: growth, margins, ROE, ROCE and net debt to EBITDA. It also computes the ones that measure earnings quality:

- **Cash conversion:** operating cash flow ÷ net profit. Over time, healthy businesses turn most of their profit into cash.
- **Accruals ratio:** the part of profit that comes from accounting entries rather than cash, scaled by total assets.
- **Profit–cash gap:** (Δ net profit − Δ operating cash flow) ÷ prior-year revenue. This drives the main ranking. Dividing by revenue keeps companies that went from a tiny profit to a normal one from topping the list on percentage growth alone.

Each company is then tested against seven red flags (`pipeline/flags.py`):

| Flag | What it looks for |
|---|---|
| Profit without cash | Profit rising while operating cash flow falls |
| High accruals | An unusually large share of profit not backed by cash |
| Receivables outpace sales | Customer receivables growing faster than revenue |
| Inventory build-up | Inventory growing faster than revenue |
| Heavy capitalisation | More costs capitalised on the balance sheet instead of expensed |
| Acquisition-driven | Goodwill large and rising relative to equity |
| Leverage creep | Net debt / EBITDA rising while cash conversion falls |

Thresholds are **relative to peers**. A company is compared with its supersector, or with its industry or the whole universe if the group has fewer than 10 companies. What's normal for a shipowner isn't held against a software firm. Property companies are exempt from the flags that don't fit their accounting model.

Every flag on the site shows three things: the rule that triggered it, the innocent explanations (an acquisition, a large contract, seasonal timing), and a checklist of where to look in the annual report.

### 4. Reproducibility

The pipeline runs in GitHub Actions (`.github/workflows/pipeline.yml`) monthly and whenever the code or mappings change. It commits its output to `data/` and its diagnostics to `diagnostics/` in this repository. Anyone can download the data, read the code and reproduce every number.

Each run also validates the data. Balance sheets must balance and signs must be plausible. Twelve large companies are also spot-checked against their published figures (see [`docs/day1-gate.md`](docs/day1-gate.md)).

### 5. The website

The site lives in `web/`. It is a static Next.js export with hand-built SVG charts, deployed on Vercel and rebuilt on every push to `main`.

## Why it matters

**Profit involves judgement; cash is harder to shape.** Reported earnings include many accounting choices: when to recognise revenue, what to capitalise, how to value inventory and receivables. Operating cash flow is much harder to influence. When the two diverge persistently, the reason is worth understanding. Sometimes it's harmless, such as growth that ties up working capital. Sometimes it's an early sign of aggressive accounting or a business weakening under the surface.

**The research supports it.** Sloan (1996) showed that companies whose earnings rely heavily on accruals tend to see those earnings fall back, and that the market is slow to price this in. Later work by Beneish, Dechow, Richardson and others built on that finding. Accrual and cash-conversion screens are now standard tools in equity research, credit analysis and forensic accounting.

**This kind of screen is usually paywalled.** Similar screens sit behind expensive terminal subscriptions, rarely with a link from each number back to the source. For Nordic small and mid caps, where analyst coverage is thin, a free and transparent screen fills a real gap.

**It is verifiable by design.** Every figure traces to a regulator-mandated filing, every flag shows its rule, and the code is open.

## Limitations

- **Sector coverage:** sector coverage is incomplete for Sweden and Denmark. Many ranked companies there are still unclassified while access to the national business registries (Bolagsverket, CVR) is being arranged.
- **Borrowings:** borrowings are not tagged consistently, so ROCE and leverage show "–" for some large companies.
- **Flags are prompts, not conclusions.** A flag means "look here", not "something is wrong". Always read the annual report before drawing conclusions.
- **Data:** the data comes as filed. Restatements and corrections after filing may not be reflected.

## Further reading

- Sloan, R. (1996). Do stock prices fully reflect information in accruals and cash flows about future earnings? *The Accounting Review*.
- Beneish, M. (1999). The detection of earnings manipulation. *Financial Analysts Journal*.
- Dechow, P. & Dichev, I. (2002). The quality of accruals and earnings. *The Accounting Review*.
- Richardson, S., Sloan, R., Soliman, M. & Tuna, I. (2005). Accrual reliability, earnings persistence and stock prices. *Journal of Accounting and Economics*.
- Dechow, P., Ge, W. & Schrand, C. (2010). Understanding earnings quality. *Journal of Accounting and Economics*.

## Repository layout

```
pipeline/   Python pipeline: fetch, extract, map, metrics, flags, validation
mapping/    Manual overrides, display names and exclusions (YAML)
data/       Pipeline output used by the website
diagnostics/ Coverage, mapping usage and validation reports
docs/       Data-quality gate report
web/        Next.js website
```

## Disclaimer

For research and educational purposes only. Not investment advice. Figures are extracted automatically from company filings and may contain mapping errors. Check the linked source before relying on any number.

## License

MIT. See [LICENSE](LICENSE).
