# Apitally for Antigravity

Connect Google Antigravity to your [Apitally](https://apitally.io) account through Apitally's hosted MCP server (`https://mcp.apitally.io/mcp`).

Apitally is a simple API analytics, request logging, and monitoring tool for Python, Node.js, Go, and .NET APIs, built on OpenTelemetry.

## What you can do

With this plugin, Antigravity sees what you see in Apitally and can manage apps, alerts, and settings on your behalf:

- **Analyze API traffic and consumers:** track request volume, error rates, response times, and data transfer over time or broken down by endpoint, status code, consumer, or consumer group.
- **Inspect individual requests in full:** search request logs, application logs emitted during request handling, and trace spans. Open any request to view headers, request and response bodies, correlated logs, and trace spans.
- **Investigate errors and performance:** list 4xx and 5xx errors with affected consumers, validation error details, and stack traces. Check response time percentiles (p50, p75, p95), Apdex scores, and CPU and memory usage.
- **Check uptime and alerts:** view uptime and health check results, active alert rules, and alert history.
- **Set up and configure Apitally:** create apps and write tokens for new APIs, add chart annotations for deployments, manage custom alert rules and uptime checks, exclude endpoints, set response time thresholds, mark expected client errors, and rename or group consumers.

## Prerequisites

- An [Apitally](https://apitally.io) account with an active subscription or free trial.
- Admin or owner role in your Apitally team is required for write access.

## Install

Install from GitHub with the Antigravity CLI:

```bash
agy plugin install https://github.com/apitally/antigravity-plugin
```

Once installed, sign in via OAuth when prompted. On the Apitally consent screen, choose **Read-only** or **Read & write** access. Write tools are hidden on read-only connections, and you can review or revoke connected agents at any time in the Apitally dashboard under **Settings > Agents**.

## Example prompts

- `Why are POST /orders requests from Acme failing this morning?`
- `Who are the top 10 consumers of our API, and which parts of the API do each of them use?`
- `Set up an alert for our prod API if the 5xx error rate goes above 5% over 15 minutes.`

## Support and documentation

- Documentation: https://docs.apitally.io/agents/mcp-server
- Support: https://docs.apitally.io/support or `support@apitally.io`
- Privacy policy: https://apitally.io/privacy
- Security: https://apitally.io/security
