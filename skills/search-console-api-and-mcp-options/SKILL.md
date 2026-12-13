---
name: search-console-api-and-mcp-options
description: "Connect the official Google Search Console REST API and distinguish verified third-party or client MCP options from Google’s Analytics MCP."
---

# Use Search Console API safely

1. Use authorized site access and least-privilege read-only OAuth, such as Google’s documented webmasters.readonly scope for reading reports. List accessible sites, confirm the exact property string (sc-domain or exact URL prefix) and request only the intended dataset. Do not ask for keys or tokens in chat.

2. Use Search Analytics query for aggregate performance, Sites/Sitemaps for inventory, and URL Inspection for indexed information. Search Analytics query is read-only despite using POST; pin the correct API endpoint and avoid write operations. Check current API docs for dataState, supported dimensions and required options.

3. Request finalized daily data for steady-state reports. If explicitly using dataState all or hourly_all, label provisional rows and validate hour grouping where required. Page with startRow and rowLimit; returned rows may still omit lower-volume or anonymized results. Use appropriate data export for larger authorized workloads, without claiming full historical coverage. Search Analytics daily dates are Pacific time; page up to 25,000 per call, with a documented top-row bound of 50,000 per day per search type. More pagination cannot recover omitted data; consider the authorized bulk export for appropriate site-level use.

4. Google’s Analytics MCP is not Search Console. Check Google's [official MCP catalog](https://github.com/google/mcp) before making a current availability claim; use the REST API by default if an official Search Console MCP is not documented. If the user requests a third-party MCP, verify publisher, permissions, data destination, credentials and read-only behavior before enabling anything.

[Google or product documentation](https://developers.google.com/webmaster-tools/v1/api_reference_index).
