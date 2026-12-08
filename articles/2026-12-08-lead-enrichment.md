# How to Give Cursor and VS Code Copilot Live B2B Lead Enrichment Tools via MCP

Integrating a production-grade B2B lead enrichment MCP server allows Cursor and VS Code AI agents to fetch real-time company profiles and firmographics directly within your IDE workflow. By leveraging the Model Context Protocol (MCP), developers can eliminate context-switching and provide LLMs with ground-truth data for building sales automation, personalized outreach, or market research tools natively.

## Core Features

The B2B Lead Enrichment MCP API provides a standardized interface for LLMs to query deep organizational data without the overhead of custom middleware or complex OAuth flows.

*   **Firmographic Intelligence**: Instant access to company size, industry classification, revenue ranges, and global headquarters data.
*   **Technographic Discovery**: Identification of a company's current tech stack, including cloud providers, CRM usage, and frontend frameworks.
*   **Real-Time Intent Signals**: Aggregated data points reflecting organizational shifts and purchasing signals.
*   **Strict Zod Schema Enforcement**: All tool parameters are strictly typed using Zod annotations, ensuring that LLMs like Claude 3.5 Sonnet or GPT-4o accurately populate required fields such as `domain` or `company_name` without hallucinations.

## Configuration for Cursor and Claude Desktop

To enable these tools, add the following configuration to your MCP settings file (e.g., `claude_desktop_config.json` or Cursor's MCP settings). Replace `YOUR_API_KEY` with the key obtained from the provider dashboard.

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
        "B2B_ENRICH_API_KEY": "YOUR_API_KEY"
      }
    }
  }
}
```

## Standardized JSON-RPC Response Example

When your AI agent invokes the `enrich_lead` tool, it receives a clean, structured JSON object optimized for LLM consumption. This ensures the agent can reason about the company profile with high precision.

```json
{
  "status": "success",
  "data": {
    "companyName": "Acme Corp",
    "industry": "Enterprise Software",
    "employeeCount": 1250,
    "technographics": ["AWS", "Salesforce", "React", "Snowflake"],
    "intentSignals": [
      { "type": "Hiring Expansion", "relevance": 0.92 },
      { "type": "Tech Stack Update", "relevance": 0.85 }
    ],
    "confidenceScore": 0.98
  },
  "usage": {
    "cost": 0.05,
    "currency": "USD"
  }
}
```

## Risk-Free Metered Billing

Unlike traditional B2B data providers that charge heavy annual seat licenses, this MCP server utilizes a **Risk-Free Metered Billing** model. This is specifically designed for autonomous agent swarms where query volume can fluctuate:

1.  **Confidence Thresholding**: You are only billed for successful enrichments where the `confidenceScore` is greater than 0.6.
2.  **Zero-Cost Failures**: If the API returns "No Results Found" or fails to find a high-confidence match, the cost for that specific query is $0.
3.  **LLM-Friendly**: The pricing structure encourages iterative agent queries without the risk of burning budget on low-quality data.

## Get Your Free API Key Today

Ready to supercharge your SDR agents and IDE workflows with live firmographics? Visit the link below to generate your API key and access the free tier instantly.

[Visit lead-enrichment-mcp.agent-infra.workers.dev to Get Started](https://lead-enrichment-mcp.agent-infra.workers.dev)