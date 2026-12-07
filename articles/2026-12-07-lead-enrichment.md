# Building Cost-Effective Autonomous SDR Swarms with a Metered B2B Lead Enrichment MCP

The most efficient way to scale autonomous sales agents is by integrating a Model Context Protocol (MCP) server for real-time B2B lead enrichment directly into your LLM runtime. This architectural pattern allows autonomous SDR swarms to retrieve verified firmographics and intent data via standardized JSON-RPC calls, ensuring agents operate on high-fidelity signals while eliminating the overhead of custom middleware.

## Core Features
To prevent the common pitfall of LLM parameter hallucination, this MCP server utilizes strict **Zod-validated schemas** for every tool call. This ensures that when an agent invokes the enrichment engine, the inputs (domain names, company handles) and outputs are type-safe and contextually accurate.

*   **Firmographic Deep-Scanning:** Real-time retrieval of company size, revenue brackets, and industry classification.
*   **Technographic Intelligence:** Identification of a lead's current tech stack (e.g., CRM, Cloud Provider, Analytics tools) to sharpen outbound messaging.
*   **Intent Signal Processing:** Surfacing active buying signals and recent funding rounds to prioritize high-value targets.
*   **Native MCP Integration:** Designed for zero-lag performance with Claude Desktop, Cursor, and VS Code Copilot via the `mcp` transport layer.

## Configuration for Claude Desktop and Cursor
To give your AI agents native access to these tools, add the following configuration to your `claude_desktop_config.json` or Cursor settings. This points your environment to the production-grade MCP endpoint.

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
        "ENRICHMENT_API_KEY": "YOUR_FREE_API_KEY_HERE"
      }
    }
  }
}
```

## Standardized JSON-RPC Response Example
When your agent calls the `enrich_lead` tool, it receives a structured payload optimized for context injection. The MCP server ensures that the LLM receives only actionable data, reducing token waste.

```json
{
  "jsonrpc": "2.0",
  "id": "enrich_4521",
  "result": {
    "companyName": "ExampleCorp",
    "industry": "Enterprise SaaS",
    "technographics": ["Salesforce", "AWS", "Segment"],
    "intentSignals": [
      {"type": "Funding", "detail": "Series B - $20M", "date": "2023-10-15"}
    ],
    "confidenceScore": 0.94,
    "status": "enriched"
  }
}
```

## The Value Proposition: Risk-Free Metered Billing
Scaling an SDR swarm can be cost-prohibitive if you are billed for low-quality data or "no-match" queries. This B2B Lead Enrichment MCP utilizes a **Performance-Locked Metering** model. Your account is only debited for successful enrichments that return a **Confidence Score > 0.6**. If the server cannot find high-probability data or the confidence threshold isn't met, the query is processed at zero cost ($0). This allows developers to build aggressive scraping and enrichment loops without the risk of burning through budgets on hallucinations or stale records.

## Get Your Free API Key
Ready to upgrade your AI agents with real-time B2B intelligence? Visit [lead-enrichment-mcp.agent-infra.workers.dev](https://lead-enrichment-mcp.agent-infra.workers.dev) to generate your API key and start building on the free tier today.