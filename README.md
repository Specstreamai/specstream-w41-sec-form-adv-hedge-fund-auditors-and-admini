# SEC Form ADV Hedge Fund Auditors and Administrators List GitHub CLI 2026 Wave 41 CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **US SEC Form ADV Private Funds Ecosystem Directory** (127,120 total rows across SEC Form ADV private funds, custodians, auditors, and administrators on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
python3 cli.py --catalog-search "verified" --limit 5
```

Search live slices without an API key via `https://api.specstream.ai/v1/data/lists/slices/search?family=us-private-funds-ecosystem-v2-lists&limit=10`, or query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "SEC Form ADV Hedge Fund Auditors and Administrators List GitHub CLI 2026 Wave 41"
```

## Sample Schema

Columns: `fund_name`, `sec_fund_id`, `strategy_label`, `adviser_label`, `city_label`, `state_label`, `domicile_label`, `gav_display`, `custodian_label`, `auditor_label`, `admin_label`, `source_url`

## Full Dataset and Pricing Guide

* Buyable CSV slice: https://specstream.ai/data/us-private-funds-ecosystem-v2-lists
* Browse the complete family catalog: https://specstream.ai/data/us-private-funds-ecosystem-v2-lists
* Pricing comparison (PitchBook Alternative Startup Data 2026): https://specstream.ai/pitchbook-alternative-startup-data.md
* All buyable datasets (52.49M+ CSV and Excel lists across 282+ families): https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
