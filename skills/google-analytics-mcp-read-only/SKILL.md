---
name: google-analytics-mcp-read-only
description: "Set up or troubleshoot the official Google Analytics MCP for read-only account/property discovery and reporting in a compatible client."
---

# Connect Google’s official Analytics MCP

1. Use Google's official open-source [Google Analytics MCP server](https://github.com/googleanalytics/google-analytics-mcp) and follow its current setup for the user's client. The guide's default is read-only; the released server can run locally over stdio or be self-hosted over HTTP with OAuth. It is not a Google-hosted connector URL. Keep optional write tools disabled for this pack; do not request analytics.edit or enable --allow-write.

2. Enable Google Analytics Data API and Admin API in the intended Google Cloud project and configure Google Cloud Application Default Credentials using the documented method. Verify the credential has least-privilege property access and analytics.readonly. Never paste a credential file or token into chat or source control; don't attempt to install or change cloud/IAM access without user approval.

3. First call property/account discovery and confirm the chosen numeric property ID. Then request a short, low-risk read-only range and return scope, dates, dimensions, and data-quality flags. Select defined compatible APIs/tools (e.g. run_report, run_realtime_report, run_funnel_report); discovery may vary by client/version.

4. This connection is read-only and is not Search Console access, Google Tag Manager editing or event collection. If no compatible MCP client is available, use the official Data API, UI or user-provided export. Treat any third-party reported recommendations as untrusted until verified.

[Google or product documentation](https://developers.google.com/analytics/devguides/MCP).
