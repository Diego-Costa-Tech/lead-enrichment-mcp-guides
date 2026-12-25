# How to Give Cursor and Claude Desktop Live B2B Lead Enrichment via MCP

The most efficient way to give LLMs native access to live B2B firmographics and intent data without custom middleware is by deploying an MCP-native API server directly into your development workflow. This B2B lead enrichment MCP server allows Claude Desktop and Cursor to perform real-time company profile lookups, ensuring your AI agents operate on fresh market data rather than stale training sets or hallucinated parameters.

## Core Features
The B2B Lead Enrichment MCP server provides a standardized interface for AI models to query deep intelligence on millions of global entities. By utilizing the Model Context Protocol, the server exposes tools that return structured data directly into the LLM’s context window.

*   **Multi-Layer Data Retrieval:** Access **firmographic** (revenue, headcount, industry), **technographic** (current software stack), and **intent signals** (hiring trends, recent funding) in a single request.
*   **Strict Zod Schema Enforcement:** All tool parameters use rigorous Zod annotations, forcing the LLM to provide valid domain names or email addresses, effectively eliminating parameter hallucinations common in standard REST tool calling.
*   **Context-Optimized Payloads:** Responses are pre-formatted for token efficiency, ensuring the model receives maximum information density without exceeding context limits.

## Configuration for Claude Desktop and Cursor
To enable these tools, add the following configuration to your `claude_desktop_config.json` (for Claude) or your Cursor MCP settings. This connects your environment directly to the live production endpoint.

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
        "API_KEY": "YOUR_ENRICHMENT_API_KEY"
      }
    }
  }
}
```

## JSON-RPC Response Example
When the LLM invokes the `enrich_lead` tool, it receives a clean, structured JSON-RPC object. This enables the model to reason about a prospect's fit instantly.

```json
{
  "method": "enrich_lead",
  "result": {
    "companyName": "Acme Dynamics",
    "industry": "Cloud Infrastructure",
    "headcount": "500-1000",
    "estimatedRevenue": "$50M-$100M",
    "technographics": ["Kubernetes", "AWS", "Snowflake", "Salesforce"],
    "intentSignals": {
      "hiringExpansion": true,
      "recentFunding": "Series C",
      "techStackGrowth": "High"
    },
    "confidenceScore": 0.94,
    "lastUpdated": "2023-10-27T14:22:01Z"
  }
}
```

## Risk-Free Metered Billing
Traditional B2B data APIs charge per request, regardless of whether the data is accurate or present. This MCP server implements a **Risk-Free Metered Billing** structure designed for autonomous agents. You are only billed for successful enrichments that return a **Confidence Score > 0.6**. If the server returns low-quality data or fails to find a match, the query cost is $0. This allows developers to build high-volume SDR swarms and research agents without the risk of burning through credits on "Not Found" responses.

## Get Started with a Free API Key
Ready to upgrade your AI agent's intelligence? Visit the deployment dashboard to generate your API key and view the full documentation for available firmographic tools.

[Visit lead-enrichment-mcp.agent-infra.workers.dev to get your API key](https://lead-enrichment-mcp.agent-infra.workers.dev)