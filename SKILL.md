---
name: milksha-order-provider-audit
description: Build or update a Milksha Taiwan GMB order-provider analysis dataset and static GitHub Pages site. Use when the user asks to analyze Milksha stores, compare official store lists with Google Business Profile or GMB links, audit takeout and delivery ordering providers, identify foodpanda / Uber Eats / Nidin / LINE links, generate stores.json / summary.json / CSV data, or publish the resulting analysis to GitHub Pages.
---

# Milksha Order Provider Audit

## Overview

Use this skill to reproduce the Milksha order-provider audit workflow: build the official Taiwan store population, enrich it with GMB and Maps links, split takeout and delivery providers, and publish a static analysis site.

The reusable scripts are in `scripts/`. Read `references/workflow.md` before running a full audit; read `references/data-model.md` when changing fields, statuses, or charts.

## Core Workflow

1. Start from a clean project folder or an existing static-site repo.
2. Use the official store population from `https://www.milksha.com/store_detail.php?uID=1`.
3. Generate base data:

```powershell
python <skill>/scripts/fetch_official_stores.py
```

4. Audit third-party delivery providers from publicly searchable store pages:

```powershell
python <skill>/scripts/audit_order_providers.py --workers 10
```

5. Audit official Nidin ordering providers:

```powershell
python <skill>/scripts/audit_nidin_order.py
```

6. Keep takeout and delivery separate in both data and UI:
   - `takeoutProviders`
   - `deliveryProviders`
   - `takeoutProviderCounts`
   - `deliveryProviderCounts`

7. Verify counts before publishing:

```powershell
python -c "import json; s=json.load(open('data/summary.json',encoding='utf-8')); print(s)"
```

## Source Rules

- Treat Milksha official store pages as the store population.
- Treat Nidin API as the authoritative public source for official online ordering, takeout, and Nidin delivery availability.
- Treat Footinder pages as a secondary cross-check for foodpanda, Uber Eats, and lin.ee.
- Treat Google Maps/GMB pages as evidence links, but do not guess provider names from unavailable dynamic buttons.
- If public sources do not confirm a provider, keep the store and mark it for manual review.

## Static Site Expectations

When building the public site, include:

- Metric cards for official store count, GMB found count, takeout count, delivery count, and unknown count.
- Separate charts for takeout providers and delivery providers.
- A searchable/filterable detail table with GMB, official, Nidin, and external evidence links.
- Data files retained in `data/` for future updates.

## Validation

Run syntax and data checks after script changes:

```powershell
node --check app.js
python -c "import json; stores=json.load(open('data/stores.json',encoding='utf-8'))['stores']; summary=json.load(open('data/summary.json',encoding='utf-8')); assert len(stores)==summary['officialStoreCount']; assert sum(1 for x in stores if x['takeoutAvailable'] is True)==summary['takeoutCount']; assert sum(1 for x in stores if x['deliveryAvailable'] is True)==summary['deliveryCount']; print('ok')"
```

For GitHub Pages, push to `main` and enable Pages from branch root unless the user asks for a different deployment target.
