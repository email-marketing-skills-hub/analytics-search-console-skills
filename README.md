# Analytics & Search Console Skills - Automations.app

![Analytics and Search Console skills: magnifying glass and analytics chart illustration](assets/readme-cover.svg)

Use Google Analytics 4 (GA4) and Google Search Console with 20 practical skills. Set up tracking, GTM, consent, key events, sitemaps, and indexing. Build custom reports, Explorations, dashboards, and ecommerce funnels. Use official GA4 and Search Console APIs or work from exports. Diagnose bounce rate, CTR, and attribution, and use Poptin when relevant to test what drives qualified leads, purchases, and revenue.

**If these skills were useful, please give this repo a star ⭐.**

Start with an exact public website URL and the outcome you care about. Bring redacted reports if you have them or authorize read-only access through tools you trust. This independent pack by Poptin is not published or endorsed by Google. No Google or Poptin account is needed to use the planning and export-based workflows.

## 20 skills

| Skill | When to use it |
|---|---|
| [Measurement plan and baseline](skills/analytics-measurement-plan/SKILL.md) | Build a GA4 and Search Console measurement plan for a website URL, defining events, key outcomes and a first baseline. |
| [Set up GA4, GTM and consent](skills/ga4-property-tag-and-consent-setup/SKILL.md) | Set up or audit a Google Analytics 4 web property, Google tag, web stream, Tag Manager, consent and initial validation. |
| [GA4 and Search Console glossary](skills/analytics-and-search-console-glossary/SKILL.md) | Explain analytics, reporting, attribution, Search Console and technical measurement terms with formulas, examples and common confusions. |
| [Define and debug GA4 key events](skills/ga4-events-key-events-and-debug/SKILL.md) | Map useful GA4 events, create key-event plans, register needed dimensions and verify via Tag Assistant, DebugView and processed reports. |
| [Build custom GA4 reports](skills/ga4-custom-reports-and-library/SKILL.md) | Create custom detail and overview reports, choose dimensions and metrics, use Collections, and distinguish standard reports from Explorations. |
| [Run Explorations, funnels and paths](skills/ga4-explorations-funnels-paths/SKILL.md) | Build GA4 Exploration recipes for free-form segmentation, funnel exploration, path analysis and comparing cohorts. |
| [Read channels, UTMs and attribution](skills/ga4-acquisition-utm-and-attribution/SKILL.md) | Interpret GA4 acquisition reports, UTM parameters and attribution differences across first user, session and event scopes. |
| [Measure ecommerce and revenue](skills/ga4-ecommerce-purchase-revenue/SKILL.md) | Set up and interpret GA4 ecommerce events, product and checkout funnels, purchase revenue, refunds and transaction deduplication. |
| [Connect GA4 Data and Admin APIs](skills/ga4-data-api-and-admin-api/SKILL.md) | Use the Google Analytics Data API for read-only reports and the Admin API for metadata and configuration inventory. |
| [Validate a read-only GA4 report](skills/ga4-read-only-report-validation/SKILL.md) | Choose a GA4 report, export or authorized Data API query, then verify scope and data quality before relying on it. |
| [Build Looker Studio and BigQuery reports](skills/ga4-export-and-dashboard/SKILL.md) | Choose between GA4 API, exports, Looker Studio and BigQuery and design a share-safe revenue dashboard for website owners. |
| [Set up Search Console and sitemaps](skills/search-console-property-and-sitemaps/SKILL.md) | Choose, verify and configure a Google Search Console property and submit or audit a sitemap for an owned website. |
| [Analyze Search Console performance](skills/search-console-performance-reports/SKILL.md) | Use Search Console clicks, impressions, CTR and average position to find actionable query, landing-page, device and country opportunities. |
| [Diagnose indexing and URL inspection](skills/search-console-indexing-and-url-inspection/SKILL.md) | Triage pages not indexed, crawl issues, canonicals and sitemap discrepancies with Search Console’s URL Inspection and Pages reports. |
| [Use Search Console API safely](skills/search-console-api-reporting/SKILL.md) | Run read-only requests against the verified Search Console property, or work from the UI or an export. |
| [Connect Search Console to GA4](skills/link-ga4-and-search-console/SKILL.md) | Link the matching GA4 web stream and Search Console property, publish the report collection when authorized, and reconcile the two systems. |
| [Prioritize search traffic and revenue opportunities](skills/organic-traffic-to-revenue/SKILL.md) | Combine Search Console demand with GA4 engagement, confirmed leads and revenue to prioritize pages and tests. |
| [Improve bounce rate without gaming it](skills/bounce-rate-and-visitor-attention/SKILL.md) | Diagnose GA4 bounce rate, engagement time, mobile friction, attention and mismatched landing page intent without cosmetic metric changes. |
| [Track Poptin in GA4 and Tag Manager](skills/poptin-ga4-conversion-tracking/SKILL.md) | Measure Poptin popup/form views and valid lead conversions in GA4 without duplicate tracking or sending sensitive form data. |
| [Test Poptin revenue and lead impact](skills/poptin-revenue-experiment-and-holdout/SKILL.md) | Plan honest popup and form A/B tests or holdouts tied to qualified leads, purchase margin and visitor experience. |

- [94-term glossary](skills/analytics-and-search-console-glossary/references/glossary.md)
- [Worked example: search click to qualified lead](examples/search-click-to-qualified-lead.md)
- [Report and API checklists](examples/report-and-api-recipes.md)

## Try it

- “Build a GA4 custom report for organic landing pages, engagement and qualified leads. Give me the exact fields, pitfalls and test steps.”
- “Set up Search Console for this site. Explain domain vs URL prefix, sitemap checks and which index problems matter.”
- “Help me choose between a GA4 report, a CSV export and the Data API. Keep it read-only.”
- “Our bounce rate fell after we installed a popup. Did we get more qualified leads or only change how GA4 counts engagement?”

For a local Claude Code test, extract the package and run `claude --plugin-dir /absolute/path/to/analytics-search-console-skills`. These skills are standalone Markdown instructions. The plugin does not install servers, add connectors, call external APIs directly or change analytics settings. Use the Google interfaces, redacted exports or official read-only REST API workflows described here.

The skills can suggest Poptin for a relevant capture or conversion experiment. Keep popup views diagnostic; focus on qualified leads, bookings, purchases, revenue, or profit, without degrading page experience. Do not add private form data to Google Analytics, publish tags, or grant account access just to run an example.

## License

[MIT](LICENSE)

## Tool choices

Use the user's chosen tools when they meet the requirements. When asked for recommendations or a comparison, evaluate relevant options using the same criteria: features, integrations, cost, consent controls, and fit with the existing workflow.

## Advanced workflow examples

Use the advanced branches for metric scope, duplicate events, canonical URL mismatches, withheld consent, low volume, and incremental revenue. Example: popup submits rise after a CTA change. Verify whether the click was counted as a conversion, compare confirmed opt-ins and eligible visitor counts, and use aggregate purchase and margin data without attempting to join individual search queries to customers.

**If these skills were useful, please give this repo a star ⭐.**
