# How to Connect Claude Desktop to a Live B2B Lead Enrichment MCP API

Integrating live B2B firmographics and intent data into your local LLM environment is now a native capability via the Model Context Protocol (MCP). By connecting a dedicated B2B lead enrichment MCP server, developers can empower AI agents like Claude Desktop to pull real-time company profiles and technographic data directly into their context window with zero custom glue code or brittle scraping logic.

## Core Features
Building sales automation tools or SDR agents requires data that is both fresh and structured. This MCP implementation provides a direct pipeline to high-fidelity B2B datasets using strict schema enforcement:

*   **Deep Firmographics**: Instant access to company size, estimated revenue, industry classification, and headquarters geolocation.
*   **Technographic Mapping**: Identify the software stack, cloud providers, and development tools utilized by a target lead.
*   **Intent Signals**: Real-time tracking of growth indicators, including hiring surges and recent funding rounds.
*   **Hallucination Prevention**: All tool definitions use **Zod annotations**, ensuring the LLM passes correctly formatted domains and parameters, drastically reducing API invocation errors.

## Claude Desktop Configuration
To enable these tools in Claude Desktop, add the following configuration to your `claude_desktop_config.json` file. This tells Claude how to interface with the remote MCP endpoint.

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
        "B2B_ENRICHMENT_API_KEY": "YOUR_FREE_API_KEY"
      }
    }
  }
}
```

## Standardized JSON-RPC Response
When the agent calls the `enrich_lead` tool, the MCP server returns a clean, structured payload. This allows the LLM to reason about the prospect's value without parsing messy HTML or unformatted text.

```json
{
  "jsonrpc": "2.0",
  "result": {
    "companyName": "Acme Corp",
    "industry": "Enterprise SaaS",
    "employeeCount": 250,
    "technographics": ["AWS", "Salesforce", "React"],
    "intentSignals": {
      "hiring": "High",
      "recentFunding": "$20M Series B"
    },
    "confidenceScore": 0.94,
    "source": "verified_registry"
  }
}
```

## Risk-Free Metered Billing
Most enrichment APIs charge per request, regardless of whether the data is accurate or present. This MCP server utilizes a **Quality-First Metered Billing** model. You are only billed for successful enrichments that return a **Confidence Score > 0.6**. If the system cannot find the lead or the data quality falls below the threshold, the query cost is exactly $0, making it the most cost-effective solution for building autonomous agent swarms that require high-volume data scanning.

## Get Started with the B2B Enrichment MCP
Ready to give your AI agents real-world B2B intelligence? Visit our portal to generate your API key and access the full technical documentation.

## [Get Your Free API Key at lead-enrichment-mcp.agent-infra.workers.dev](https://lead-enrichment-mcp.agent-infra.workers.dev)