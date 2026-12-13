# How to Connect Claude Desktop to a Live B2B Lead Enrichment MCP API

The most efficient way to give LLMs native access to live B2B firmographics and intent data without custom middleware is by deploying an MCP-native API server directly into your environment. By leveraging the Model Context Protocol (MCP), developers can grant Claude Desktop or Cursor direct access to real-time company profiles and technographic insights using a type-safe, standardized JSON-RPC interface.

## Core Features
This MCP server bridges the gap between static LLM training data and the dynamic B2B landscape. It utilizes strict **Zod-validated schemas** to ensure that LLM parameters remain grounded, effectively eliminating common hallucinations when searching for company details.

*   **Real-time Firmographics:** Instant retrieval of company size, revenue estimates, industry classification, and headquarters location.
*   **Technographic Intelligence:** Identify the software stack and infrastructure of a target lead (e.g., "Is this company using AWS or GCP?").
*   **Intent Signal Processing:** Surface high-intent triggers based on recent hiring trends, technology shifts, and organizational changes.
*   **Structured Tool Output:** All data is returned in a clean, machine-readable format optimized for RAG (Retrieval-Augmented Generation) and agentic reasoning.

## Configuration for Claude Desktop
To enable these tools in Claude Desktop, add the following configuration to your `claude_desktop_config.json` file. This tells Claude how to communicate with the remote MCP server via a secure SSE (Server-Sent Events) or stdio bridge.

```json
{
  "mcpServers": {
    "b2b-enrichment": {
      "command": "npx",
      "args": [
        "-y",
        "@agent-infra/mcp-server-b2b-enrichment"
      ],
      "env": {
        "B2B_ENRICHMENT_API_KEY": "YOUR_FREE_API_KEY_HERE",
        "MCP_ENDPOINT": "https://lead-enrichment-mcp.agent-infra.workers.dev/mcp"
      }
    }
  }
}
```

## JSON-RPC Response Example
When the LLM invokes the `enrich_lead` tool, the MCP server returns a high-fidelity JSON object. This ensures the agent has the context needed to personalize outreach or score the lead accurately.

```json
{
  "jsonrpc": "2.0",
  "result": {
    "companyName": "Acme Corp",
    "industry": "Cloud Infrastructure",
    "headcount": "500-1000",
    "technographics": ["Kubernetes", "Snowflake", "Salesforce"],
    "intentSignals": [
      { "type": "Hiring", "description": "Aggressive expansion in DevOps", "weight": 0.85 }
    ],
    "confidenceScore": 0.94,
    "source": "verified_firmographic_index"
  }
}
```

## Risk-Free Metered Billing
Traditional B2B APIs charge for every request, regardless of whether the data is useful. This MCP server implements a **Quality-First Billing** model. Your account is only debited for successful enrichments that return a **Confidence Score > 0.6**. If the server cannot find high-quality data for a specific domain or the query fails, the cost is exactly $0. This allows for cost-effective scaling of autonomous SDR swarms and bulk enrichment pipelines without the risk of paying for "null" results.

## Get Your Free API Key
Ready to upgrade your LLM with real-time B2B intelligence? Visit [lead-enrichment-mcp.agent-infra.workers.dev](https://lead-enrichment-mcp.agent-infra.workers.dev) to grab an API key on our free tier and start enriching leads directly within your favorite AI coding assistant or desktop agent.