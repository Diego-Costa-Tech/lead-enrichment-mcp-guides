# Eliminating LLM Parameter Hallucinations in Sales Agents with native Model Context Protocol (MCP)

Integrating real-time B2B firmographics into AI agents requires strict schema enforcement to prevent hallucinated data; the Model Context Protocol (MCP) solves this by providing a standardized interface for B2B lead enrichment APIs. By utilizing a native B2B lead enrichment MCP server, developers can ensure that LLMs like Claude or GPT-4o access verified company profiles and intent signals with zero middleware friction.

## Core Features

The B2B Lead Enrichment MCP API provides a robust data layer for AI agents, leveraging the **Model Context Protocol** to bridge the gap between LLM reasoning and live data sources. To ensure reliability, the server implements:

- **Strict Zod Schema Enforcement:** Every tool input (e.g., `domain`, `company_name`) is validated via Zod annotations, forcing the LLM to provide precise parameters and eliminating the "creative" formatting common in standard REST calls.
- **Multi-Dimensional Data Layers:** Access deep **firmographic** (headcount, revenue, industry), **technographic** (software stack), and **intent signals** (hiring trends, tech shifts) in a single request.
- **Stateful Tool Definitions:** The server exports a native `enrich_lead` tool that describes its capabilities directly to the model's context window, allowing for better function calling accuracy in Cursor, VS Code, and Claude Desktop.

## Integrating with Claude Desktop and Cursor

To give your local LLM environment live B2B intelligence, add the following configuration to your `claude_desktop_config.json` or your Cursor MCP settings. This connects your agent directly to the production-grade enrichment engine.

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

## JSON-RPC Response Example

When your agent invokes the `enrich_lead` tool, it receives a clean, structured JSON-RPC object. This prevents the LLM from "guessing" company details by providing a grounded truth:

```json
{
  "jsonrpc": "2.0",
  "result": {
    "companyName": "Acme Corp",
    "industry": "Cloud Infrastructure",
    "employeeCount": 1250,
    "technographics": ["AWS", "Kubernetes", "Snowflake", "Salesforce"],
    "intentSignals": {
      "hiringTrend": "Aggressive",
      "expansionTopic": "Generative AI Integration"
    },
    "confidenceScore": 0.94,
    "lastUpdated": "2023-10-27T14:22:01Z"
  }
}
```

## Risk-Free Metered Billing

Unlike traditional B2B data providers that charge for every API hit regardless of quality, this MCP server utilizes a **Performance-Based Billing** model. The system calculates a `confidenceScore` for every enrichment. 

Users are only billed for successful enrichments where the confidence score exceeds **0.6**. If the data is low-quality, the record is not found, or the confidence is too low to be actionable for an autonomous SDR swarm, the query cost is $0. This allows developers to build high-volume prospecting workflows without the risk of burning budget on "not found" results.

## Get Started with Free B2B Lead Enrichment

Visit [lead-enrichment-mcp.agent-infra.workers.dev](https://lead-enrichment-mcp.agent-infra.workers.dev) to grab your API key and start enriching leads natively within your LLM environment today.