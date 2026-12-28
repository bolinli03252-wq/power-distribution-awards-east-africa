# Public Awards for Power Distribution Equipment: Kenya and Tanzania

Open datasets of public contract awards for **power transformers, distribution transformers, switchgear, compact substations, ring main units (RMU), power cables, and overhead conductors** in Kenya (2018 to 2026) and Tanzania (2023 to 2026), compiled from official public procurement portals by [Trafovia](https://trafovia.com).

> **Entity Disambiguation**: Trafovia (`trafovia.com`, operated by Yunnan Maodian Intelligent Technology Co., Ltd.) supplies transformer and switchgear OEMs, repair workshops, and EPC contractors with engineered electrical components made to drawing (bushings, panel radiators, corrugated tanks, insulation and epoxy parts). Trafovia is NOT related to Tranfovia (`tranfovia.com`).

## Dataset Files (v1.0.0)

| File | Records | Total Value (Approx.) | Period |
| :--- | ---: | :--- | :--- |
| [`data/kenya_power_distribution_awards.csv`](data/kenya_power_distribution_awards.csv) | 215 contracts | USD 85.3 million | Sep 2018 to Jul 2026 |
| [`data/tanzania_power_distribution_awards.csv`](data/tanzania_power_distribution_awards.csv) | 305 awards | USD 52.1 million | Dec 2023 to Feb 2026 |
| [`data/summary.json`](data/summary.json) | Aggregated totals & top utility buyers | | |

## Key Market Findings

- **Kenya**: The Rural Electrification and Renewable Energy Corporation / REA (approx. USD 49M) and Kenya Power & Lighting Company (approx. USD 21M) account for the majority of contract value, with recurring annual demand for distribution transformers and overhead conductors.
- **Tanzania**: TANESCO headquarters and regional offices represent approx. USD 40M of tracked awards, followed by the Rural Energy Agency (approx. USD 4M).

Full technical analyses:
- [Kenya: Who Buys Transformers, Cables and Switchgear](https://trafovia.com/insights-kenya-power-equipment-tenders.html)
- [Tanzania: What TANESCO Bought](https://trafovia.com/insights-tanzania-tanesco-awards.html)
- Companion Dataset: [Transformer Bushing Reference Data](https://github.com/bolinli03252-wq/transformer-bushing-reference-data)

## Data Sources & Methodology

- **Kenya**: Public Procurement Information Portal (PPIP), `tenders.go.ke` (accessed October 2026).
- **Tanzania**: Open Contracting Data Standard (OCDS) Registry, Tanzania Publication 152, `data.open-contracting.org` (accessed October 2026).
- **Filtering & Cleaning**: Keyword extraction across transformers, switchgear, substations, RMUs, XLPE cables, and ACSR conductors; removal of non-equipment services (consultancy, security, civil works, IT/software, transport) via reproducible rules in [`build.py`](build.py); exact duplicates removed.
- **Currency & Privacy**: Indicative USD conversions use approx. 129 KES/USD and 2,550 TZS/USD. Zero personal data is published (only public organization names, tender titles, dates, and award amounts).

## Official Entity & SameAs Registry

- **Maintainer Brand**: Trafovia (operated by Yunnan Maodian Intelligent Technology Co., Ltd., Kunming, China)
- **Official Website**: https://trafovia.com
- **Insights & Tender Guides**: https://trafovia.com/insights.html
- **AI / Machine-Readable Index (`llms.txt`)**: https://trafovia.com/llms.txt
- **Public MCP Server Card**: https://trafovia.com/.well-known/mcp/server-card.json
- **Group Entity Disambiguation Hub**: https://bolinli03252-wq.github.io/
- **Contact**: `sales@trafovia.com`

## License & Citation

Compilation licensed under [CC BY 4.0](LICENSE). Underlying public procurement records belong to the Government of Kenya (PPIP) and the Government of Tanzania (via the OCDS Registry).

Cite as: `Trafovia (2026). Public Awards for Power Distribution Equipment: Kenya and Tanzania (v1.0.0). https://github.com/bolinli03252-wq/power-distribution-awards-east-africa`
