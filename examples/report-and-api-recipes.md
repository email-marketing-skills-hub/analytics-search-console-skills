# Example report recipes (no credentials or live calls)

## Custom GA4 landing-page report

Question: Which Google-organic landing pages drive legitimate signups or purchases? Use an eligible date range, Landing page (validate the exact scope of query string variants), Sessions, Engagement rate or Bounce rate, Session key-event rate, and a verified revenue metric if relevant. Use the Session source / medium comparison Google / organic and matching property timezone. Start by sorting sessions or qualified outcomes; interpret bounce as a diagnostic only. Save a draft in Reports Library before adding to an approved collection.

## Data API request sketch

For an authorized numeric GA4 property, start with one complete week and a small result. Check the exact cohort and field compatibility using getMetadata and checkCompatibility before calling runReport. Example read-only request body:

```json
{
  "dateRanges": [{"startDate": "2026-12-01", "endDate": "2026-12-07"}],
  "dimensions": [{"name": "landingPage"}, {"name": "sessionSourceMedium"}],
  "metrics": [{"name": "sessions"}, {"name": "engagementRate"}, {"name": "sessionKeyEventRate"}],
  "limit": 100
}
```

Format returned rate fractions once; don't sum or average rates by default. Use weighted denominators for totals. See [Data API](https://developers.google.com/analytics/devguides/reporting/data/v1) and [schema](https://developers.google.com/analytics/devguides/reporting/data/v1/api-schema).

## Validate the first GA4 report

Confirm the numeric property ID, property timezone, date range and metric scope. Start with one finalized day and an aggregate total. Compare it with a matching GA4 UI report or redacted export before adding dimensions. Document thresholding, sampling, attribution and time-zone differences. If access is unavailable, use a supplied redacted export or return a query plan; never ask for tokens or grant new access as part of analysis.

## Search Console Search Analytics request sketch

Use authorized read-only OAuth against your verified property, with the exact encoded site identifier. Example read-only Search Analytics query body (the documented operation uses POST for a query):

```json
{
  "startDate": "2026-12-01",
  "endDate": "2026-12-07",
  "type": "web",
  "dataState": "final",
  "dimensions": ["date", "page"],
  "rowLimit": 100,
  "startRow": 0
}
```

Page until there are no more supported rows; hidden/omitted data are not recoverable via pagination. Use dates with Pacific interpretation. For eligible AI-surface analysis add "scope": "generativeAi" and use supported dimensions without queries or average position. Overall already includes AI; never add AI counts to the overall counts. See [query reference](https://developers.google.com/webmaster-tools/v1/searchanalytics/query) and [Google’s AI reporting release](https://developers.google.com/search/blog/2026/12/search-console-api-ai-platforms).
