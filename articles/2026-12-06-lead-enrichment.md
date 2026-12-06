# How to Connect Cursor and VS Code to a Live B2B Lead Enrichment MCP API

The most efficient way to give AI coding assistants native access to live B2B firmographics and intent data is by configuring a B2B lead enrichment MCP server directly within your IDE's tool definitions. This Model Context Protocol implementation enables Cursor, VS Code, or Claude Desktop to fetch real-time company profiles and technographics using standardized JSON-RPC calls, ensuring high-fidelity data retrieval for sales engineering workflows.

## Core Features

By implementing the Model Context Protocol (MCP), this server provides a direct bridge between your LLM and enterprise-grade B2B intelligence. The server utilizes **strict Zod schema validation** for all tool definitions, which effectively eliminates LLM parameter hallucinations by forcing the model to adhere to specific input structures.

*   **Deep Firmographics:** Access real-time data on employee count, annual revenue, industry verticals, and global headquarters location.
*   **Technographic Intelligence:** Identify the specific software stack used by a lead, including CRM, hosting providers, and marketing automation tools.
*   **Real-Time Intent Signals:** Retrieve data regarding recent funding rounds, hiring surges, or technology shifts that signal a high propensity to buy.
*   **Confidence Scoring:** Every enrichment includes a `confidenceScore` (0.0 to 1.0), allowing your agents to make logic-based decisions on data quality.

## IDE Configuration

To enable these tools in **Cursor**, **VS Code (via MCP extensions)**, or **Claude Desktop**, add the following configuration to your `claude_desktop_config.json` or your IDE's MCP settings:

```json
{
  "mcpServers": {
    "b2b-lead-enrichment": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-http",
        "--url",
        "https://lead-enrichment-mcp.agent-infra.workers.dev/mcp"
      ],
      "env": {
        "API_KEY": "YOUR_FREE_API_KEY"
      }
    }
  }
}
```

## Standardized JSON-RPC Response

When your LLM calls the `enrich_lead` tool, the MCP server returns a clean, structured payload. This allows the AI to parse the data programmatically without needing to regex-crawl unstructured web search results.

```json
{
  "status": "success",
  "data": {
    "companyName": "Example Corp",
    "industry": "Enterprise SaaS",
    "technographics": ["Salesforce", "AWS", "HubSpot", "Segment"],
    "employeeCount": 450,
    "annualRevenue": "$50M-$100M",
    "intentSignals": ["Increasing hiring for AI Engineers", "Recently integrated Snowflake"],
    "confidenceScore": 0.94
  },
  "billing": "metered_success"
}
```

## Risk-Free Metered Billing

This MCP server is built for production-grade autonomous SDR swarms where cost-efficiency is critical. Unlike traditional APIs that charge for every request, this service uses a **Risk-Free Metered Billing** model. 

You are only billed for successful enrichments where the **Confidence Score is greater than 0.6**. If the server cannot find high-quality data or the confidence score falls below the threshold, the request is categorized as "low quality" and costs **$0**. This ensures that your AI agents can perform wide-scale discovery without inflating your API costs on "junk" data.

## Get Your API Key Instantly

Stop letting your LLMs guess company details or scrape outdated information. Visit the documentation to grab your free-tier API key and start enriching leads natively within your developer tools.

[Get Your Free MCP API Key at lead-enrichment-mcp.agent-infra.workers.dev](https://lead-enrichment-mcp.agent-infra.workers.dev)