# GA4, Search Console and conversion glossary

94 practical terms. These definitions identify default semantics, not a guarantee that a particular report contains the field or that everyone configures it the same way.

## GA4 collection and administration

- **Account:** Organizational Analytics container for one or more properties.
- **Property:** Reporting configuration and data boundary for a site or app.
- **Data stream:** Web or app input to a property.
- **Numeric property ID:** Identifier used in Data API property requests; not the G- ID.
- **Measurement ID:** G- identifier associated with a GA4 web stream.
- **Google tag:** Tag that sends data to configured Google measurement destinations.
- **GTM container:** Versioned group of tags, triggers and variables; its GTM- ID is not a stream ID.
- **Tag Assistant:** Testing and preview surface for tag firing and consent state.
- **DebugView:** Debug-device event inspection; not a finalized report.
- **Enhanced Measurement:** Optional automatically collected web interactions; check for overlap with custom tags.
- **Consent Mode:** Adjusts tag behavior based on consent signals; it does not obtain permission.
- **Internal traffic filter:** Configured traffic treatment; test first because active exclusions are not retroactive or recoverable for future filtered events.
- **Cross-domain measurement:** Carries measurement across specified related domains in a compatible setup; verify attribution and consent.
- **Retention:** Property setting that affects availability for event-level analysis, including Explorations; check current scope and plan.
- **Key event:** An important GA4 event designated as a business outcome; not the same thing as an imported Ads conversion.
- **Event parameter:** Additional event context such as a nonpersonal placement name.
- **User property:** Attribute applied to a user in GA4; avoid personal identifiers or data not allowed by the provider.
- **Custom definition:** Property-level reported dimension or metric for eligible custom data; do not assume historical backfill.

## GA4 analysis

- **Dimension:** Descriptive grouping such as device or landing page.
- **Metric:** Numeric measurement such as sessions or revenue.
- **Scope:** Level at which a field is defined: user, session, event or item.
- **Event:** An interaction or state reported to GA4.
- **Event count:** Number of event occurrences, not the number of unique people or sessions.
- **Total users:** Distinct users counted by the property under the selected reporting conditions.
- **Active users:** Users meeting GA4’s active-user criteria; often the UI’s Users metric.
- **New users:** Users associated with first visit/open in the selected period under GA4’s definitions.
- **Session:** A group of interactions during a visit under GA4’s session rules.
- **Engaged session:** A session that exceeds the configured engagement time threshold (default 10 seconds), records a key event, or has at least two page/screen views.
- **Engagement rate:** Engaged sessions divided by sessions.
- **Bounce rate:** Non-engaged sessions divided by sessions; 1 minus engagement rate.
- **Average engagement time:** Average measured foreground/focus time; specify whether the source divides by active users or sessions.
- **Views:** Page and screen views, including repeated views.
- **Landing page:** Entry page for a measured session; verify whether the dimension includes a query string.
- **Session key-event rate:** Share of sessions in which at least one key event occurred; not key events divided by sessions.
- **User key-event rate:** Share of users who triggered at least one key event.
- **Funnel exploration:** Ordered series of steps with drop-off denominators; select open or closed entry rules.
- **Path exploration:** Sequences observed around a starting or ending point; not evidence of causality.
- **Collection:** Set of reports made available in Reports navigation when published.
- **Custom report:** Persistent customized report; distinct from the ad-hoc Explore workspace.
- **Sampling:** Calculation from a subset of available observations; inspect the data-quality indicator.
- **Thresholding:** Provider privacy protection that may withhold low-volume data or rows.
- **(other) row:** Aggregated high-cardinality values; not the same as unknown or zero.
- **(not set):** A dimension value was unavailable or not populated.
- **Reporting identity:** How GA4 resolves and deduplicates users for a reporting surface.
- **Modeling:** Statistical estimation Google may use in configured reports, not raw observed events.
- **First user source:** How the user initially arrived under first-user acquisition scope.
- **Session source:** How traffic arrived for the visit under session scope.
- **Event attribution:** Rules for allocating outcome credit, which can differ from visit acquisition.
- **UTM parameters:** External campaign labels; never put personal identifiers in them.
- **Default channel group:** Google-defined grouping of sources and mediums within the chosen scope.
- **Attribution lookback window:** How far back eligible interactions can receive credit in the applicable report.
- **Transaction ID:** Unique nonpersonal order identifier for purchase deduplication and reconciliation.
- **Purchase revenue:** GA4’s purchase metric using the reporting currency and documented refund treatment; not necessarily accounting revenue.
- **Net revenue/margin:** Business-defined amounts after specified refunds, discounts or costs; define outside GA4 if needed.
- **Realtime:** Short recent window for debugging and observation, not a finalized total.

## Search Console

- **Domain property:** All URLs under the verified domain, including protocols/subdomains, typically verified through DNS.
- **URL-prefix property:** An exact URL prefix, with explicit protocol/host and optionally a path scope.
- **Platform property:** Verified content profile such as YouTube, Instagram, TikTok or X for supported Search Console reports; not necessarily a website property.
- **Click:** A recorded click from the selected Google Search/Discover surface under its reporting rules.
- **Impression:** Appearance opportunity counted according to the chosen Search Console surface and result type.
- **CTR:** Clicks divided by impressions, for matching filters and scopes.
- **Average position:** Average reported search-result position across impressions under the applicable Google aggregation; not a live keyword rank.
- **Query:** Reported search term where available; some are withheld for privacy.
- **Page:** Reported URL, often Google's canonical for performance reporting.
- **Search type:** Selected reporting surface such as web, image, or Discover; compare equivalent types.
- **Search appearance:** A Search Console result-feature grouping, not a generic device or campaign label.
- **Anonymized queries:** Low-volume or sensitive query text withheld; filtered totals and row sums can differ.
- **Canonical URL:** Preferred representative URL of similar content; declared and Google-selected can differ.
- **Crawl:** Google requests the URL and related resources.
- **Rendering:** Processing the page and its resources to determine accessible content.
- **Indexing:** Processing and storing a page for possible search display; does not guarantee ranking.
- **Sitemap:** Discovery list or feed of representative URLs; not a guarantee of indexing.
- **robots.txt:** Crawler access guidance; disallow and noindex serve different purposes.
- **noindex:** Directive requesting a page not be indexed, generally needing crawler access to see it.
- **URL Inspection:** Google’s per-URL diagnostic; the API reports the indexed version, not the UI’s live test.
- **Search Analytics API:** Read aggregate performance with dimensions and filters; rows are subject to privacy and internal limits.
- **Finalized data:** Completed API time slices, preferred for comparisons; remains distinct from real-time web analytics.
- **Provisional data:** Recent, incomplete slices that can change and need explicit labeling.
- **Generative AI scope:** Eligible Google AI-surface clicks, impressions and CTR; no exact queries or average position. Overall already includes it.

## APIs, data and conversion tests

- **Data API:** GA4 reporting API for compatible dimensions and metrics.
- **Admin API:** GA4 metadata and settings API, distinct from reporting.
- **Measurement Protocol:** Supplemental GA4 event collection API, not reporting.
- **MCP:** Model Context Protocol, a way for AI clients to use authorized tools. It is not a Google Analytics metric, a Google API credential, or an integration included in this skills pack.
- **Application Default Credentials:** Google's mechanism for picking up configured app credentials; property entitlement is still required.
- **BigQuery export:** Event or search data sent to authorized BigQuery tables, with separate scope, modeling and cost considerations.
- **Quota:** Provider limits on data queries, rows or other use; handle limits without bypassing them.
- **Qualified lead:** A lead meeting agreed business criteria, not every form submission or link click.
- **Primary outcome:** The preselected measure used for the test decision.
- **Guardrail:** A measure such as checkout completion or performance that should not deteriorate beyond a chosen tolerance.
- **Holdout:** An eligible group intentionally withheld from a change to estimate incremental impact.
- **Assigned eligible session:** A session in the experiment’s population and assignment, whether or not it saw the popup.
- **Incremental lift:** Difference vs a suitable control caused by the intervention, subject to experimental validity.
- **Revenue per eligible session:** Attributed or observed revenue divided by eligible sessions; state which and both time windows.
- **Poptin view vs submit:** Views and UI conversions are diagnostic; a submit event may also represent a conversion-counted link click, not automatically a lead.

Source references: [GA4 Data API schema](https://developers.google.com/analytics/devguides/reporting/data/v1/api-schema), [Google Analytics Help](https://support.google.com/analytics/), [Search Console Performance](https://support.google.com/webmasters/answer/7576553), and [Search Console API](https://developers.google.com/webmaster-tools/).
