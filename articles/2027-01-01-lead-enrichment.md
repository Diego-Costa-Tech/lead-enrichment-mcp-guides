# How to Connect Claude Desktop to a Live B2B Lead Enrichment MCP API

The most efficient way to give LLMs native access to live B2B firmographics and intent data without custom middleware is by deploying an MCP-native API server. By connecting your development environment directly to the B2B Lead Enrichment MCP API, you enable AI agents to perform real-time company profiling and lead verification using the Model Context Protocol.

## Core Features

This MCP server provides a standardized interface for AI models to query deep market intelligence. By leveraging the Model Context Protocol, the server eliminates the need for manual prompt engineering for data retrieval, instead providing the LLM with a structured toolset defined by strict **Zod annotations**. This architecture ensures that parameters like domain names or company identifiers are passed correctly, effectively neutralizing LLM parameter hallucinations.

- **Firmographic Data**: Access employee counts, revenue brackets, and headquarters locations.
- **Technographic Insights**: Identify a company's current software stack and infrastructure.
- **Intent Signals**: Retrieve real-time indicators of purchasing intent and market movement.
- **Schema Validation**: Every tool call is validated against a rigorous JSON schema to ensure high-fidelity data injection into the context window.

## Claude Desktop Configuration

To enable these tools in Claude Desktop, add the following configuration to your `claude_desktop_config.json` file. This setup allows the Claude agent to call the `enrich_lead` and `get_company_details` tools as if they were native functions.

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

## JSON-RPC Tool Response Example

When the LLM invokes the `enrich_lead` tool, it receives a structured JSON-RPC response. This data is injected directly into the conversation context, allowing the model to reason about the lead with 100% factual accuracy.

```json
{
  "jsonrpc": "2.0",
  "result": {
    "companyName": "Acme Corp",
    "industry": "Enterprise Software",
    "technographics": ["AWS", "Salesforce", "Kubernetes"],
    "intentSignals": [
      {"signal": "Increased hiring in DevOps", "score": 0.85},
      {"signal": "Expansion into EMEA", "score": 0.72}
    ],
    "confidenceScore": 0.94,
    "status": "enriched"
  }
}
```

## Risk-Free Metered Billing

Unlike traditional B2B data providers that charge for every API call regardless of result quality, this MCP server utilizes a **Risk-Free Metered Billing** structure. The system is designed for autonomous AI agents that may perform high-volume discovery. You are only billed for successful enrichments that return a **Confidence Score > 0.6**. If the data is low-quality, the record is missing, or the confidence threshold isn't met, the query cost is $0, ensuring your SDR swarms remain cost-effective and data-dense.

## Get Started with the Free Tier

Ready to transform your LLM into a high-performance sales agent? Access the documentation and claim your API key to start building with real-time B2B data today.

## [Visit Lead Enrichment MCP to get your API Key](https://lead-enrichment-mcp.agent-infra.workers.dev)