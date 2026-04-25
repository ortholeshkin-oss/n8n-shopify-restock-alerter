# Setup Guide — Shopify Restock Alerter

## Prerequisites

- n8n + DeepSeek API key
- (Production) Shopify Admin API token / WooCommerce API key / source platform credentials

## Step 1 — DeepSeek credential
Standard `Header Auth` credential `DeepSeek API` with `Authorization: Bearer sk-...`

## Step 2 — Import workflow & test
- Import `workflow.json`
- Set DeepSeek credential
- Activate

Test with sample data:
```bash
curl -X POST http://localhost:5678/webhook/restock-alert \
  -H "Content-Type: application/json" \
  -d @examples/sample_inventory.json
```

Or open `test.html`.

## Step 3 — Connect Shopify (most common path)

### 3a. Get a Shopify Admin API token
1. Shopify Admin → Apps → Develop apps → Create app
2. Configure scopes: `read_products`, `read_inventory`, `read_orders`
3. Install app on your store → copy Admin API access token

### 3b. Add Shopify credentials in n8n
n8n → Credentials → New → **Shopify Access Token API**
- Shop subdomain: `your-store.myshopify.com`
- Access token: paste

### 3c. Build the cron workflow

Create a SECOND workflow ("Restock Cron"):

**Trigger**: Schedule node, daily at 8am

**Step 1 — Fetch all variants with inventory**:
- Shopify node → operation `Get All Products` → include inventory
- Or use REST API directly: `GET /admin/api/2025-01/inventory_levels.json` for current stock

**Step 2 — Compute daily velocity**:
- Shopify node → operation `Get All Orders` → filter last 30 days
- Group by `variant_id`, count units sold per variant, divide by 30 for velocity

**Step 3 — Map to this workflow's input shape**:
Code node:
```javascript
const variants = $('Get Products').all();
const orders = $('Get Orders').all();
const velocityBySku = {};

// Aggregate sales last 30 days
orders.forEach(o => {
  (o.json.line_items || []).forEach(li => {
    const sku = li.sku || li.variant_id;
    velocityBySku[sku] = (velocityBySku[sku] || 0) + li.quantity;
  });
});

const products = variants.map(v => ({
  sku: v.json.sku || v.json.id,
  name: v.json.title || v.json.product_title,
  current_stock: v.json.inventory_quantity || 0,
  daily_velocity: (velocityBySku[v.json.sku] || 0) / 30,
  lead_time_days: 14,  // pull from your supplier table or constant
  price: parseFloat(v.json.price || 0),
  unit_cost: null,  // populate from your COGS table if available
  min_order_qty: 50,  // from supplier table or default
  supplier: 'Unknown',  // from supplier mapping
})).filter(p => p.daily_velocity > 0);  // skip dead inventory

return products.map(p => ({ json: p }));
```

**Step 4 — Call this workflow**:
HTTP Request to `http://localhost:5678/webhook/restock-alert` with `{products: [...]}`

**Step 5 — Process the alerts**:
- Filter to `urgency: critical | stockout_now`
- For each: post to Slack `#inventory-alerts`
- For each with `supplier_email_draft`: create Gmail Draft to the supplier email

## Step 4 — Connect WooCommerce / BigCommerce / Amazon Seller Central

### WooCommerce
- WooCommerce node in n8n: list products + orders, same pattern as Shopify
- API key from WooCommerce → Settings → Advanced → REST API

### BigCommerce
- HTTP Request to BigCommerce API: `GET /v3/catalog/products` for products, `/v2/orders` for sales
- Auth: `X-Auth-Token` header

### Amazon Seller Central
- Use Amazon Selling Partner API (more complex, requires LWA app)
- Or upload daily inventory reports as CSV → File Trigger workflow → call this

## Step 5 — Slack daily digest

After the cron workflow processes all SKUs, build a digest:

```javascript
// Aggregate from the workflow's response
const summary = $json.summary;
const top3 = (summary.top_3_to_act_on_today || []).map(sku => `• ${sku}`).join('\n');

const message = `🗓 Daily Inventory Health — ${new Date().toLocaleDateString()}

📊 ${$json.flagged_count} of ${$json.total_skus_evaluated} SKUs flagged
🔴 ${summary.critical_count} critical
🟡 ${summary.high_count} high

💰 Revenue at risk: $${summary.total_revenue_at_risk_usd}
📦 Recommended PO total: $${summary.recommended_total_order_value_usd}

Top 3 to act on today:
${top3}

${summary.narrative}`;
```

Post to `#inventory-alerts` Slack channel.

## Step 6 — Auto-create Gmail drafts for suppliers

For each `critical | stockout_now` SKU:

1. Add Gmail node → operation `Create Draft`
2. To: `={{ $json.supplier_email }}`
3. Subject: extract from `supplier_email_draft` (split by "Subject:")
4. Body: rest of `supplier_email_draft`

Drafts wait in your inbox. Buyer reviews, fills in PO number / shipping details, hits Send.

## Step 7 (advanced) — Forecast accuracy logging

Add a second workflow that runs weekly:
1. For each historical SKU: did it actually stock out as predicted? (compare predicted_stockout_date vs actual_stockout_date from Shopify history)
2. Log to a "forecast_accuracy" Notion DB
3. Use the data to refine your `lead_time_days` defaults per supplier — historically reliable suppliers get shorter buffer; unreliable get longer.

## Troubleshooting

### `daily_velocity` is 0 for many SKUs
You haven't sold those in 30 days. Either dead inventory (consider clearance) or the velocity calculation isn't pulling all orders. Double-check your Get Orders date filter.

### Wrong urgency for a SKU
Check `current_stock` is the right number (not "incoming" stock that hasn't arrived). Check `lead_time_days` matches the actual supplier (some have 7d, some 60d — defaulting to 14 hides issues).

### `supplier_email_draft` is empty for critical SKUs
The LLM only drafts emails when both `urgency` is critical/stockout AND `supplier_email` is provided. Add the email to your input.

### Costs scaling beyond expected
Each batch of products is ONE LLM call (token-batched). 100 SKUs at once is ~3,500 tokens (~$0.001). 1,000 SKUs in one batch is ~30k tokens (~$0.009) but you may hit token limits. For >500 SKUs, split into batches of 200.

## Going further

- **Multi-warehouse logic**: input has `warehouse_id`, output groups alerts by warehouse, routes to different ops managers
- **Seasonality forecasting**: pre-multiply velocity by seasonal factor (e.g. December = velocity × 1.8 for retail)
- **Promo overlay**: cross-reference scheduled marketing campaigns, raise velocity expectation for SKUs in upcoming promos
- **Substitution mapper**: when SKU A is critical, suggest cross-sell to SKU B (substitutability matrix in a Notion DB)
- **PO automation**: when urgency=critical, auto-create a draft PO in your ERP (NetSuite, Brightpearl) waiting for human approval
- **Stockout retention impact**: track which customers churned after a stockout, model lifetime cost per stockout event

Custom builds on Fiverr: $150–600 depending on platforms and integrations.
