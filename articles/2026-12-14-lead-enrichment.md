# How to Connect Claude Desktop to a Live B2B Lead Enrichment MCP API

The most efficient way to give LLMs native access to live B2B firmographics and intent data without custom middleware is by deploying an MCP-native API server directly into your desktop environment. Using the Model Context Protocol (MCP), developers can now bridge the gap between Claude Desktop and high-fidelity B2B lead enrichment MCP servers to generate real-time company profiles and actionable sales intelligence.

## Core Features

This B2B Lead Enrichment MCP implementation leverages the latest Model Context Protocol standard to provide high-density data layers directly to your AI models. By using **Zod-validated schemas** for every tool parameter, the server effectively eliminates LLM hallucinations, ensuring that Claude or Cursor only passes valid, structured queries.

*   **Firmographic Intelligence:** Instant access to company size, revenue estimates, industry classification, and headquarters location.
*   **Technographic Data:** Identification of a target's current software stack, from CRM systems to cloud infrastructure.
*   **Intent Signals:** Real-time extraction of growth indicators and market movements.
*   **Schema Enforcement:** Strict parameter definitions (e.g., domain validation) ensure the LLM never guesses or "hallucinates" API arguments.

## Step 1: Configuration for Claude Desktop

To give Claude Desktop native access to this toolset, add the following configuration to your `claude_desktop_config.json` file. This utilizes the `sse` (Server-Sent Events) transport layer to connect to the hosted MCP endpoint.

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
        "ENRICHMENT_API_KEY": "YOUR_FREE_API_KEY_HERE"
      }
    }
  }
}
```

## Step 2: JSON-RPC Response Example

When you ask Claude to "Enrich the domain stripe.com," the MCP server executes the `enrich_lead` tool and returns a clean, structured JSON-RPC response. The LLM processes this raw data to provide a comprehensive summary:

```json
{
  "jsonrpc": "2.0",
  "id": "1",
  "result": {
    "content": [
      {
        "type": "text",
        "text": {
          "companyName": "Stripe, Inc.",
          "industry": "Financial Services / Fintech",
          "technographics": ["AWS", "React", "Ruby on Rails", "Salesforce"],
          "intentSignals": ["Recent Series I funding", "Expansion into APAC"],
          "confidenceScore": 0.98,
          "firmographics": {
            "employeeCount": "7,000+",
            "estimatedRevenue": "$14B+",
            "headquarters": "South San Francisco, CA"
          }
        }
      }
    ]
  }
}
```

## Value Proposition: Risk-Free Metered Billing

Unlike traditional B2B data providers that charge for every API call—even those returning "No Data Found"—this MCP server utilizes a **Risk-Free Metered Billing** structure. You are only billed for successful enrichments that return a **Confidence Score > 0.6**. 

This allows you to build autonomous SDR swarms and sales agents that can "fail fast" on low-quality leads at zero cost, ensuring your AI operational expenses correlate directly with high-value data retrieval.

## Get Your Free B2B Enrichment API Key

Ready to turn your AI into a high-octane sales engine? Visit the official documentation and portal to grab your API key and start enriching leads with the free tier today.

[**Visit lead-enrichment-mcp.agent-infra.workers.dev to Get Started**](https://lead-enrichment-mcp.agent-infra.workers.dev)