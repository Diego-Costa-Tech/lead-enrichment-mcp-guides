# Supercharge Cursor and VS Code with a Live B2B Lead Enrichment MCP API

Integrating a dedicated B2B lead enrichment MCP server allows AI IDEs like Cursor and VS Code to access real-time firmographic and intent data directly within your development workflow. By leveraging the Model Context Protocol, developers can eliminate manual data scraping and prevent LLM hallucinations by providing agents with a structured, tool-calling interface for high-confidence B2B intelligence.

## Core Features of the MCP Lead Enrichment Tool

This MCP server provides a production-grade bridge between LLMs and live market intelligence. Unlike static datasets, this tool-calling interface ensures that your AI agents—whether they are SDR swarms or automated research scripts—operate on fresh data.

*   **Deep Firmographics:** Access real-time data on company size, revenue brackets, headquarters location, and industry classification.
*   **Technographic Stack:** Identify the software and infrastructure a company uses to tailor technical outreach or product integration scripts.
*   **Intent Signals:** Capture high-intent triggers to prioritize leads based on current market movements.
*   **Hallucination Prevention:** All parameters are governed by strict **Zod annotations**, ensuring the LLM passes correctly formatted domain names and company identifiers, reducing the "lazy parameter" problem common in sales automation.

## Integrating with Cursor or VS Code

To give Cursor or VS Code native access to B2B data, add the following configuration to your MCP settings. This enables the `enrich_lead` tool directly in the AI's "Composer" or "Chat" modes.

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
        "API_KEY": "YOUR_FREE_KEY_HERE"
      }
    }
  }
}
```

## JSON-RPC Response Example

When your LLM calls the `enrich_lead` tool, it receives a clean, structured JSON-RPC object. This ensures the model doesn't have to guess at the company's background; it has the ground truth data immediately available in its context window.

```json
{
  "method": "enrich_lead",
  "result": {
    "companyName": "Example Corp",
    "industry": "Enterprise SaaS",
    "technographics": ["AWS", "Salesforce", "React", "Snowflake"],
    "intentSignals": "High interest in AI observability tools",
    "employeeCount": 250,
    "confidenceScore": 0.98,
    "lastUpdated": "2023-10-27T14:30:00Z"
  }
}
```

## Performance-Driven Metered Billing

This API is designed for enterprise reliability with a developer-friendly cost model. We utilize a **Risk-Free Metered Billing** structure: you are only billed for successful enrichments that return a **Confidence Score > 0.6**. If the data is low-quality, the domain is unreachable, or the enrichment fails, the query is billed at $0. This allows you to build autonomous SDR agents that can scan thousands of leads without the risk of paying for "No Results Found" responses.

## Get Your Free B2B Lead Enrichment API Key

Ready to bridge the gap between your LLM and real-world B2B data? Visit the link below to generate your API key and start building high-fidelity sales and research agents today.

**Start for free at [lead-enrichment-mcp.agent-infra.workers.dev](https://lead-enrichment-mcp.agent-infra.workers.dev)**