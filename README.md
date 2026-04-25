# Shopify Restock Alerter (n8n + DeepSeek)

Daily inventory health check for e-commerce stores. Send your SKUs with current stock + sales velocity + supplier lead times. Get back **prioritized restock alerts** with: urgency level, days until stockout, recommended order quantity, revenue at risk in dollars, **pre-written supplier emails**, and an executive summary.

Cost: **~$0.0007 per inventory check** (DeepSeek). Daily monitoring of 1,000 SKUs = **~$21/month**.

Works with Shopify, WooCommerce, BigCommerce, Amazon Seller Central, or any system that can export SKU data — the workflow doesn't depend on a specific platform.

## What it does

For each SKU you send, the workflow:

1. **Computes hard metrics** locally (no AI cost): days until stockout, buffer vs lead time, recommended order quantity (rounded to MOQ), recommended order value, revenue at risk during the stockout gap
2. **Tags urgency**: `stockout_now / critical / high / medium / low / safe`
3. **AI-generates per-SKU alerts**: one-line headline, "do this today" action, dollar-framed risk explanation, alternative suggestions (price up, swap promo, cross-sell substitute)
4. **AI-drafts supplier email** for stockout/critical SKUs — ready to send
5. **Executive summary**: critical/high counts, total revenue at risk, recommended total PO value, top 3 SKUs to act on today, 2-3 sentence narrative

## Live example — 6 SKUs, mixed urgency

Input:
```bash
curl -X POST http://localhost:5678/webhook/restock-alert \
  -d '{
    "products": [
      {"sku":"CAP-RED-OS","name":"Baseball Cap Red","current_stock":0,"daily_velocity":5,"lead_time_days":30,"price":24.99,"unit_cost":7,"min_order_qty":100,"supplier":"CapMakers","supplier_email":"orders@capmakers.com"},
      {"sku":"TS-BLK-L","name":"T-Shirt Black L","current_stock":12,"daily_velocity":4,"lead_time_days":14,"price":29.99,"unit_cost":8.5,"min_order_qty":50,"supplier":"TopGarments"},
      {"sku":"HOOD-NVY-XL","name":"Hoodie Navy XL","current_stock":3,"daily_velocity":2,"lead_time_days":21,"price":59.99,"unit_cost":18,"min_order_qty":50,"supplier":"TopGarments"},
      {"sku":"MUG-WHT-12","name":"Ceramic Mug","current_stock":85,"daily_velocity":3,"lead_time_days":21,"price":14.99,"unit_cost":3.20,"min_order_qty":100},
      {"sku":"STKR-PCK-1","name":"Sticker Pack","current_stock":450,"daily_velocity":12,"lead_time_days":7,"price":4.99,"unit_cost":0.80,"min_order_qty":500},
      {"sku":"BAG-CNV-LG","name":"Canvas Tote","current_stock":250,"daily_velocity":2,"lead_time_days":14,"price":19.99,"unit_cost":5,"min_order_qty":100}
    ]
  }'
```

Real output (excerpted, $0.000707, 14 seconds):

```json
{
  "summary": {
    "critical_count": 2,
    "high_count": 0,
    "total_revenue_at_risk_usd": 7467.66,
    "recommended_total_order_value_usd": 5600,
    "top_3_to_act_on_today": ["CAP-RED-OS", "TS-BLK-L", "HOOD-NVY-XL"],
    "narrative": "We have 1 SKU currently out of stock (CAP-RED-OS) and 2 critical SKUs (TS-BLK-L, HOOD-NVY-XL) that will stock out within 3 days. Total revenue at risk is $7,467.66. Immediate orders totaling $5,600 are recommended to replenish these top 3 items."
  },
  "products": [
    {
      "sku": "CAP-RED-OS",
      "urgency": "stockout_now",
      "days_until_stockout": 0,
      "buffer_days": -30,
      "headline": "STOCKOUT NOW: CAP-RED-OS is out of stock!",
      "action_today": "Place urgent order for 300 units with CapMakers immediately.",
      "risk_explanation": "With 0 stock and 30-day lead time, we are losing $124.95 per day in revenue, totaling $3,748.50 over the stockout period.",
      "supplier_email_draft": "Subject: URGENT: Restock Order for CAP-RED-OS\n\nHi CapMakers team,\nWe are currently out of stock on SKU CAP-RED-OS (Baseball Cap Red One Size). Please place an urgent order for 300 units...",
      "recommended_order_qty": 300,
      "recommended_order_value": 2100,
      "estimated_revenue_at_risk": 3748.50
    },
    {
      "sku": "TS-BLK-L",
      "urgency": "critical",
      "days_until_stockout": 3,
      "headline": "CRITICAL: TS-BLK-L will stock out in 3 days!",
      "action_today": "Place order for 200 units with TopGarments today.",
      "risk_explanation": "Stockout in 3 days with 14-day lead time means 11 days without stock, risking $1,319.56 in revenue.",
      "recommended_order_qty": 200,
      "recommended_order_value": 1700,
      "estimated_revenue_at_risk": 1319.56
    },
    "...4 more SKUs..."
  ]
}
```

The math is honest: out-of-stock cap loses $125/day → $3,748 over 30-day rebuild. Critical hoodie loses $2,400 over 20-day gap. Recommended action and pre-drafted supplier email — copy, send, done.

## What's inside (5 nodes)

```
Webhook (POST /restock-alert)
   ↓
Compute Risk Metrics (deterministic JS — days until stockout, buffer, recommended qty, $ at risk)
   ↓
DeepSeek Prioritize (per-batch, generates headlines, actions, supplier email drafts)
   ↓
Format Output (merge AI alerts back into product objects, fallback on parse error)
   ↓
Respond to Webhook
```

The deterministic compute step is critical — it ensures math is always correct (LLMs are bad at arithmetic). The LLM only handles language and prioritisation, not numbers.

## Input fields per SKU

| Field | Required | Description |
|---|---|---|
| `sku` | yes | Unique SKU identifier |
| `name` | yes | Human-readable name |
| `current_stock` | yes | Units currently on hand |
| `daily_velocity` | yes | Average units sold per day (last 30 days is fine) |
| `lead_time_days` | yes | Days from order to receipt at warehouse |
| `price` | yes | Retail price per unit (for revenue-at-risk math) |
| `unit_cost` | optional | Cost to buy (defaults to 40% of price) |
| `min_order_qty` | optional | Supplier MOQ (default 50) |
| `supplier` | optional | Supplier name (used in alerts) |
| `supplier_email` | optional | Supplier email (used in supplier_email_draft) |
| `category` | optional | For grouping (apparel, electronics, etc.) |

Max 200 SKUs per request.

## Output fields per SKU

Compute layer (always present):
- `days_until_stockout`, `buffer_days` — math from velocity + lead time
- `urgency` — `stockout_now / critical / high / medium / low / safe`
- `recommended_order_qty`, `recommended_order_value` — rounded to MOQ
- `estimated_revenue_at_risk` — dollar value of stockout gap

AI layer (for flagged SKUs):
- `headline` — one-line urgent message
- `action_today` — concrete action ("Place 300-unit order with CapMakers today")
- `risk_explanation` — dollar-framed why-it-matters
- `supplier_email_draft` — full email ready to send (only for critical/stockout)
- `alternative_suggestions[]` — price up, promo swap, cross-sell substitute
- `confidence_score` — 0.0–1.0

Workflow-level summary:
- `critical_count`, `high_count`
- `total_revenue_at_risk_usd`, `recommended_total_order_value_usd`
- `top_3_to_act_on_today` — SKUs sorted by urgency
- `narrative` — 2-3 sentence executive briefing

## Web tester

Open `test.html` for an inventory dashboard: paste SKUs (or click "Load 12 sample SKUs"), see them sort into urgency columns with revenue-at-risk badges, click any SKU to expand the supplier email draft, copy individual alerts to clipboard.

## How to wire to Shopify

Three production paths:

### Path A — Shopify Admin API (recommended)
Build a SECOND workflow ("Restock Cron") that:
1. Cron trigger: daily at 8am
2. **Shopify** node: list products + current inventory levels
3. Calculate `daily_velocity` from order history (last 30 days, divide by 30)
4. Calculate `lead_time_days` from your supplier records (or default to 14)
5. Pass to this workflow's webhook
6. For each `urgency: critical | stockout_now`: send Slack alert + auto-draft supplier email
7. Daily 8am summary email to ops manager

### Path B — Shopify CSV export
Daily export from Shopify Admin → drop in a watched folder → n8n picks up → enrich with your supplier data → call this workflow.

### Path C — WooCommerce / BigCommerce / Amazon
Each has its own n8n node or REST API. Same pattern — fetch inventory + velocity → call this workflow.

See [docs/setup.md](docs/setup.md) for code samples per platform.

## Setup (10 minutes)

See [docs/setup.md](docs/setup.md). For demo: just n8n + DeepSeek (~$2 covers many months of monitoring).

## Costs to run

| Item | Cost |
|---|---|
| n8n self-hosted | $0 |
| DeepSeek API | ~$0.0007 per inventory check |
| Daily check of 100 SKUs | ~$2/month |
| Daily check of 1,000 SKUs | ~$21/month |
| Daily check of 10,000 SKUs | ~$210/month |

## Why this is suspiciously cheap

This workflow does what these tools charge for monthly:

- **Stocky** (Shopify-owned): $10/mo for basic; $99+/mo for advanced — no AI prioritisation, no supplier email drafts
- **Inventory Planner**: $99–349/mo — ML forecasts but separate per-store fees
- **Cogsy**: $129–449/mo — solid forecasts but no supplier action automation
- **Lokad** (enterprise): $1,000+/mo — heavy enterprise tooling
- **Manual VA / inventory analyst**: $2,000–4,500/mo

I deliver this for $150–500 (one-time) — because:
1. The math is deterministic JS (free), the AI layer adds language polish at $0.0007/SKU
2. DeepSeek is 35× cheaper than GPT-4 for this kind of structured output
3. The workflow is YOURS — no per-store fees, no per-SKU pricing, no contracts

**Your math** (assuming 500 active SKUs daily):
- Stocky Premium: **$99/mo = $1,188/year**
- Inventory Planner: **$199/mo = $2,388/year**
- Cogsy: **$229/mo = $2,748/year**
- This workflow: **$300 one-time + ~$10/mo in DeepSeek = ~$420/year-1**
- Year 1 savings vs Inventory Planner: **$1,968**
- Year 1 savings vs Cogsy: **$2,328**

The real win: **stockouts cost you 5-10× the revenue you'd lose just from missing those sales** — they tank your search rankings, lose recurring customers, and break supplier relationships. One avoided week-long stockout pays for the whole build.

## Limitations (honest)

- **No demand forecasting model.** Uses last-30-day velocity as proxy. For seasonal businesses, layer in a seasonality multiplier (Code node before Compute Risk Metrics).
- **No new-product cold-start.** A SKU with <30 days of history will have unreliable velocity. Flag those separately or use launch-rate assumptions.
- **No multi-warehouse logic.** Assumes single inventory pool. For multi-warehouse, run the workflow per warehouse or aggregate first.
- **Currency is USD-implicit.** Adapt the prompts and dollar references for your reporting currency.
- **No promo-aware velocity.** If you ran a 50% off sale in the analysis window, velocity is inflated. Pre-filter or weight your input data.

## Customisation ideas

- **Auto-create supplier POs** in your ERP when urgency = `stockout_now` (with human approval)
- **Slack daily digest** at 8am: top 5 urgent SKUs + total revenue at risk + click-through to PO drafts
- **Email supplier drafts as actual Gmail drafts** — copy paste, click send
- **Multi-warehouse aware** routing: alert different ops managers based on warehouse_id
- **Promotion impact**: cross-reference upcoming campaigns, increase velocity multiplier proactively
- **Historical accuracy tracking**: log every prediction vs. what happened, refine confidence scoring over time
- **Substitution recommender**: when SKU A stocks out, suggest cross-sell to SKU B based on past customer patterns
- **Forecast bands**: instead of single velocity, project P10/P50/P90 demand bands for safety stock decisions

If you want any of these as a custom build, find me on Fiverr.

## License

MIT — fork it, ship it, sell it.
