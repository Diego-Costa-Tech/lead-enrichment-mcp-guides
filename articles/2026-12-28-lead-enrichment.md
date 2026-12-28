# How to Connect Claude Desktop to a Live B2B Lead Enrichment MCP API

The most efficient way to give LLMs native access to live B2B firmographics and intent data without custom middleware is by deploying an MCP-native API server directly into your local environment. By integrating this B2B lead enrichment MCP server, you enable Claude Desktop or Cursor to fetch real-time company profiles and verified contact data using the standard Model Context Protocol.

## Core Features
This MCP server exposes a high-performance `enrich_lead` tool designed for agents that require accurate, real-time data to drive outbound workflows.
*   **Deep Firmographics:** Access precise data points including **annual revenue, headcount growth, and funding stages**.
*   **Technographic Intelligence:** Identify the target’s current tech stack to tailor sales pitches or product comparisons.
*   **Intent Signal Mapping:** Retrieve real-time indicators of a company's buying intent or recent market movements.
*   **Zero-Hallucination Parameters:** The tool definitions use strict **Zod-based schema annotations**, ensuring that LLMs generate valid JSON-RPC calls without inventing parameters or data formats.

## Claude Desktop & Cursor Configuration
To bridge your LLM to the live enrichment data stream, add the following configuration to your `claude_desktop_config.json` (macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`) or your Cursor MCP settings.

```json
{
  "mcpServers": {
    "b2b-enrichment": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-http",
        "https://lead-enrichment-mcp.agent-infra.workers.dev/mcp"
      ],
      "env": {
        "B2B_ENRICHMENT_API_KEY": "YOUR_FREE_API_KEY"
      }
    }
  }
}
```

## Standardized JSON-RPC Response
When the agent executes the `enrich_lead` tool, the MCP server returns a clean, structured payload. This allows the model to reason about the prospect with high certainty.

```json
{
  "tool_use_id": "call_12345",
  "content": [
    {
      "type": "text",
      "text": {
        "companyName": "Acme Corp",
        "industry": "Enterprise SaaS",
        "technographics": ["AWS", "Salesforce", "Kubernetes"],
        "intentSignals": "High - Recent expansion into EMEA",
        "confidenceScore": 0.94,
        "enrichmentStatus": "success"
      }
    }
  ]
}
```

## Value Proposition: Success-Based Metered Billing
Traditional B2B data providers charge heavy upfront subscriptions regardless of data quality. This MCP server implements a **Risk-Free Metered Billing** structure. You are only billed for successful enrichments that return a **Confidence Score higher than 0.6**. If the server cannot find reliable data or the match quality is low, the query cost is exactly $0, making it the most cost-effective solution for building autonomous SDR swarms and high-volume sales agents.

## Get Your Free B2B Lead Enrichment API Key
Ready to upgrade your AI agent's intelligence? Visit [lead-enrichment-mcp.agent-infra.workers.dev](https://lead-enrichment-mcp.agent-infra.workers.dev) to generate your API key and start enriching leads with the free tier today.