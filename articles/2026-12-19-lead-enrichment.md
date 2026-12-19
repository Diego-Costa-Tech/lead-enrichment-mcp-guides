# How to Connect Cursor and VS Code to a Live B2B Lead Enrichment MCP API

Integrating a B2B lead enrichment MCP server into your IDE allows LLMs like Claude and GPT-4 to access real-time firmographics and intent data without leaving your coding environment. This setup leverages the Model Context Protocol (MCP) to provide Cursor and VS Code with native tools for retrieving granular company profiles, technographic stacks, and growth signals during the development of sales automation or CRM workflows.

## Core Features
The B2B Lead Enrichment MCP API provides a standardized interface for AI agents to query deep organizational data. By utilizing **Model Context Protocol**, the server exposes a set of tools that allow LLMs to perform deep-dives into corporate entities using strict **Zod-schema annotations** to prevent parameter hallucinations.

*   **Real-time Firmographics:** Access up-to-date data on company size, revenue brackets, headquarters location, and industry classification.
*   **Technographic Intelligence:** Identify the software stack a target company uses, including cloud providers, CRM systems, and frontend frameworks.
*   **Intent & Growth Signals:** Track hiring trends, recent funding rounds, and product launches to identify high-propensity leads.
*   **Hallucination Prevention:** The `enrich_lead` tool utilizes structured input validation, ensuring the LLM passes properly formatted domains and company names, resulting in high-precision data retrieval.

## Configuration for Cursor and Claude Desktop
To enable these tools, add the following configuration to your `cursor.json` or `claude_desktop_config.json`. This points your environment to the hosted MCP endpoint.

```json
{
  "mcpServers": {
    "b2b-enrichment": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-http",
        "--url",
        "https://lead-enrichment-mcp.agent-infra.workers.dev/mcp"
      ],
      "env": {
        "API_KEY": "YOUR_ENRICHMENT_API_KEY"
      }
    }
  }
}
```

## Standardized JSON-RPC Response Payload
When the LLM invokes the `enrich_lead` tool, it receives a clean, structured JSON-RPC response. This allows the AI to parse the data programmatically and use it to generate personalized outreach or update local database schemas.

```json
{
  "jsonrpc": "2.0",
  "result": {
    "tool_results": [
      {
        "companyName": "Example Corp",
        "domain": "example.com",
        "industry": "Enterprise Software",
        "technographics": ["AWS", "Salesforce", "React", "PostgreSQL"],
        "intentSignals": {
          "hiringTrend": "Increasing",
          "recentFunding": "Series C",
          "techSpend": "High"
        },
        "confidenceScore": 0.94,
        "enrichmentStatus": "success"
      }
    ]
  }
}
```

## Risk-Free Metered Billing
Efficiency is built into the protocol. This MCP server operates on a **Risk-Free Metered Billing** model. Unlike legacy providers that charge for every API hit regardless of quality, you are only billed for successful enrichments that return a **Confidence Score > 0.6**. If the server cannot find high-quality, verifiable data for a query, the cost is $0, making it the most cost-effective solution for building autonomous SDR swarms and high-volume lead processing pipelines.

## Get Started for Free
Ready to give your AI agents real-time B2B intelligence? Visit our dashboard to generate your API key and access the free tier instantly.

[Get Your B2B Lead Enrichment MCP API Key](https://lead-enrichment-mcp.agent-infra.workers.dev)