# Eternal Spring Automation Templates (n8n + Apify)

Ready-to-import n8n workflow templates powered by Eternal Spring's public-data Apify Actors.

## Included n8n Workflows

1. **n8n-workflows/daily-remote-ats-jobs.json**
   - Pulls normalized remote and startup job listings from Greenhouse, Lever, Ashby, Remotive, and Arbeitnow.
   - Actor: eternalspring/eternal-spring-remote-ats-jobs (pay-per-event on Apify Store; see the Actor listing for current pricing).
2. **n8n-workflows/daily-shopify-price-monitor.json**
   - Tracks product catalogs, variant price ranges, compare-at discounts, SKUs, and stock status across public Shopify storefronts.
   - Actor: eternalspring/eternal-spring-shopify-products (pay-per-event on Apify Store; see the Actor listing for current pricing).
3. **n8n-workflows/daily-sec-form-d-tracker.json**
   - Monitors official public SEC EDGAR Form D fundraising filings, 8-K, 10-K, 10-Q, and S-1 filings.
   - Actor: eternalspring/eternal-spring-sec-edgar-filings (pay-per-event on Apify Store; see the Actor listing for current pricing).

## Quick Setup in n8n

1. Download any JSON file from n8n-workflows/.
2. In n8n, open **Workflows -> Import from File**.
3. Set APIFY_TOKEN in your n8n environment variables (from https://console.apify.com/settings/integrations).
4. Connect your preferred destination node (Google Sheets, Slack, Notion, HubSpot, or Webhook) and activate.

## Support

Built by Eternal Spring, local help for service businesses.
Website: https://eternalspringai.com
Email: sales@eternalspringai.com
