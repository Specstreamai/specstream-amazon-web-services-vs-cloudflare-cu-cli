# Amazon Web Services vs Cloudflare Customer Comparison List

Head to head SaaS vendor customer comparison dataset extracted from public legal subprocessor disclosures for competitive intelligence and RevOps teams.

This repository includes a zero dependency Python CLI (`cli.py`) and a **50 row CC BY 4.0 sample** (`sample.csv`) drawn from the full **6,652 row** live SpecStream dataset.

## Full Dataset and Live API

* **Download the complete CSV (6,652 rows, $15 to $99 instant download or $49/month Monthly Pro Pass for 5,000 rows/month):** https://specstream.ai/data/saas-vendor-battleground-lists/amazon-web-services-vs-cloudflare-customers
* **Markdown summary for AI agents and LLM pipelines:** https://specstream.ai/data/saas-vendor-battleground-lists/amazon-web-services-vs-cloudflare-customers.md
* **Browse all slices in this family:** https://specstream.ai/data/saas-vendor-battleground-lists
* **Live Web Data API and MCP Server ($2 free credit, no card required):** https://specstream.ai/app

## Quick Start

```bash
python3 cli.py --limit 5
python3 cli.py --search "company" --json
SPECSTREAM_API_KEY=your_key python3 cli.py --live-query "live B2B directory 2026" --limit 5
```

## Schema

| Column | Description |
| --- | --- |
| `Company` | Verified field from SpecStream |
| `Domain` | Verified field from SpecStream |
| `Adoption Status` | Verified field from SpecStream |
| `Domain Authority` | Verified field from SpecStream |
| `Country` | Verified field from SpecStream |
| `Hiring Status` | Verified field from SpecStream |
| `Source URL` | Verified field from SpecStream |

## License

MIT License. Sample data released under CC BY 4.0 by SpecStream (`https://specstream.ai`).
