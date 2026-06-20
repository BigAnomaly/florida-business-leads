[Florida Business Leads](https://apify.com/great_pistachio/florida-business-leads?fpr=data)

# Florida Business Leads — New LLC & Corporation Filings from Sunbiz

The best **sunbiz API alternative** on Apify. Get **fresh Florida business registration data** daily from official Division of Corporations records. Extract new LLCs, corporations, partnerships, and non-profits with owner names, addresses, registered agents, and more.

## What is This Actor?

Every day, **1,000–1,500 new businesses** register with the **Florida Division of Corporations** (sunbiz.org). This actor gives you programmatic access to that data — essentially a **sunbiz API** that returns clean, structured JSON.

Data comes directly from the **Florida Department of State** official bulk data feed. This is the same authoritative source that powers sunbiz.org. It's 100% public record data, legally accessible under Florida's Sunshine Law.

No more manually searching sunbiz.org one business at a time. Get the full daily filings in a single API call.

## What Data is Included?

Every new **Florida business filing** includes:

| Field | Description |
| --- | --- |
| **Business name** | Official registered name |
| **Corporation number** | Unique sunbiz ID (e.g., L26000073080) |
| **Filing type** | LLC, Corp, Non-Profit, LP, LLLP, etc. |
| **Filing date** | Date of registration |
| **Status** | Active, Inactive, etc. |
| **Principal address** | Street, city, state, ZIP |
| **Mailing address** | If different from principal |
| **Registered agent** | Name, type (person/entity), and full address |
| **Officers** | Up to 6 officers with titles, names, and addresses |
| **Federal EIN** | Employer ID number (when available) |
| **Sunbiz URL** | Direct link to official sunbiz.org record |

This is the most complete **Florida business filings** dataset available on any scraping platform.

## Use Cases

### Insurance Agents

New businesses need **general liability, BOP, workers' comp**, and commercial auto insurance. Reaching them within 48 hours of registration — before competitors — dramatically increases conversion rates. Filter by city or ZIP to focus on your territory.

### B2B Sales & SaaS

New business owners need **everything**: accounting software, payroll, point-of-sale systems, phone systems, payment processing, websites. These are high-intent buyers making purchasing decisions right now.

### Real Estate & Commercial Leasing

New businesses often need **office space, retail locations, or warehouses**. The principal address tells you if they're operating from home (a sign they may need commercial space soon).

### Legal Services

New LLCs need **operating agreements**, corporations need **bylaws**, and all businesses need compliance guidance. Business attorneys can build a pipeline of clients who need formation documents reviewed or amended.

### Accountants & CPAs

Every new business needs **bookkeeping, tax preparation, and payroll**. Reach new business owners when they're setting up their financial infrastructure.

### Marketing Agencies

New businesses need **websites, logos, Google Business profiles, and social media**. These are the easiest leads to close because the need is immediate and obvious.

### Financial Services & Banking

Banks and credit unions can offer **business checking accounts, credit lines, and merchant services** to newly formed entities.

### Market Research

Track **new business formation trends** in Florida by type, location, and volume. Analyze which industries are growing and where.

## How to Use

1. **Set your date range** — Choose "today", "yesterday", "last 3 days", or set a custom range.
2. **Filter by type** (optional) — Narrow to just LLCs, Corps, Non-Profits, etc.
3. **Filter by location** (optional) — Use city name (e.g., "MIAMI") or ZIP prefix (e.g., "331" for Miami-Dade).
4. **Run the actor** — Click "Start" or call via the Apify API.
5. **Export your leads** — Download as JSON, CSV, or Excel. Or integrate directly via API.

### Input Parameters

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `dateRange` | string | `yesterday` | Preset: `today`, `yesterday`, `last3days`, `last7days`, `last30days`, `custom` |
| `startDate` | string | — | Custom start date (YYYY-MM-DD) |
| `endDate` | string | — | Custom end date (YYYY-MM-DD) |
| `filingType` | string | — | Filter: `LLC`, `CORP`, `NONPROFIT`, `LP`, etc. |
| `city` | string | — | Exact city match (e.g., `MIAMI`, `ORLANDO`) |
| `zipPrefix` | string | — | ZIP code prefix (e.g., `331` for Miami-Dade, `328` for Orlando) |
| `maxResults` | integer | — | Limit output count |

### Integration Examples

**Zapier / Make:** Use the Apify integration to trigger a Zap or Make scenario whenever new results are available. Push leads directly into your CRM, email sequences, or spreadsheets.

**Google Sheets:** Export directly to a Google Sheet for easy sharing and collaboration.

**CRM (HubSpot, Salesforce, Pipedrive):** Use the Apify API to push new leads into your CRM automatically every day.

## Output Example

```
{
  "corporationNumber": "L26000073080",
  "businessName": "HUASCAR TITO LLC",
  "filingType": "FLAL",
  "filingTypeDescription": "Florida LLC",
  "status": "Active",
  "fileDate": "2026-02-01",
  "principalAddress": "752 N 63 AVE",
  "principalCity": "HOLLYWOOD",
  "principalState": "",
  "principalZip": "33024",
  "registeredAgent": {
    "name": "HUASCAR TITO",
    "type": "Person",
    "address": "752 N 63 AVE",
    "city": "HOLLYWOOD",
    "state": "FL",
    "zip": "33024"
  },
  "officers": [
    {
      "title": "MGR",
      "name": "HUASCAR TITO",
      "address": "752 N 63 AVE",
      "city": "HOLLYWOOD",
      "state": "FL",
      "zip": "33024"
    }
  ],
  "sunbizUrl": "https://search.sunbiz.org/Inquiry/CorporationSearch/SearchByNumber/L26000073080"
}
```

## Comparison: This Actor vs Alternatives

### vs Manual Sunbiz Search

Searching sunbiz.org manually means entering one business at a time and copying results by hand. There's no bulk export, no date filtering, and no way to get all new filings for a given day. This actor gives you **the entire day's filings** in structured JSON/CSV in minutes.

### vs Targetron & Other Lead Providers

Services like Targetron sell Florida business leads for **$50–200+/month** with limited filtering and often stale data. This actor costs ~$5–8 per day of filings and gives you **raw, unfiltered data** directly from the source — with full addresses, officer details, and registered agent info that many lead providers strip out.

### vs Building Your Own Scraper

The sunbiz.org bulk data feed requires SFTP access and parsing fixed-width text files from the Florida Department of State. This actor handles all the infrastructure, parsing, and data normalization so you don't have to.

### vs Other State Filings Scrapers

This actor is specifically optimized for **Florida's Division of Corporations** data — the most complete and fastest-updating business registry in the US. Florida's volume (1,000–1,500/day) makes it one of the best states for new business lead generation.

## FAQ

**How fresh is the data?**
Filings appear in the state's bulk feed within **24 hours** of registration. Running this actor daily gives you yesterday's filings every morning.

**Why Florida?**
Florida has one of the **highest new business formation rates** in the US — over 300,000 new entities per year. It's also one of the most transparent, with full officer and registered agent data in public records.

**Is this legal?**
Yes. Florida business filings are **public records** under Florida Statutes Chapter 119 (the Sunshine Law). The data is freely available from the Florida Department of State. This actor simply makes it easier to access programmatically.

**Can I get historical data?**
Yes. Set a custom date range to pull filings from any past dates available in the state's feed.

**What filing types are available?**
Florida LLC (FLAL), Florida Profit Corporation (FP), Florida Non-Profit (FNP), Limited Partnership (LP), Limited Liability Limited Partnership (LLLP), Foreign LLC (FLLC), Foreign Corporation (FFC), and more.

**How do I contact these businesses?**
The data includes **principal addresses and officer names**. You can send direct mail, look up phone numbers via skip-tracing services, or find emails using enrichment tools. Many Apify users pair this with email finder actors.

**Can I automate daily lead delivery?**
Yes. Schedule this actor to run daily on Apify and use integrations (Zapier, Make, webhooks) to automatically deliver new leads to your CRM, email, or Google Sheet every morning.

**Do all records include EIN numbers?**
No. The Federal EIN is only available for some filings. Roughly 30–50% of records include it.

## Pricing

- **$5.00 per 1,000 results**
- **$0.01 per actor start**

A typical day's filings (1,000–1,500 records) costs about **$5–8**. That's roughly **$0.005 per lead** — a fraction of what traditional lead providers charge.

## Data Source

All data comes from the **Florida Department of State, Division of Corporations** official bulk data feed via SFTP. This is the same authoritative source behind [sunbiz.org](https://search.sunbiz.org). Public record data, 100% legal.

## Related Actors

- **[Website Company Enricher](https://apify.com/great_pistachio/website-company-enricher)** — Enrich your Florida business leads with company data. Feed the websites from your leads into this actor to get emails, phone numbers, social links, tech stack, and more. A free Clearbit alternative.
- **[Clutch.co Scraper](https://apify.com/great_pistachio/clutch-scraper)** — Scrape agency listings from Clutch.co for B2B lead generation. Pairs well with Florida leads for targeting agencies expanding into the state.