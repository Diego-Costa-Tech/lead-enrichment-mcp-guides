# How to Give Cursor and VS Code Copilot Live Firmographic Tools via MCP

The most efficient way to give Cursor and VS Code Copilot native access to live B2B firmographics and intent data is by connecting them to a dedicated B2B lead enrichment MCP server. By leveraging the Model Context Protocol, AI agents can query real-time company profiles and technographic data without manual context injection, ensuring high-accuracy tool calling for sales and research automation.

## Core Features

To enable reliable data retrieval for autonomous agents, this MCP server provides a high-fidelity bridge to live business databases. By implementing strict **Zod-validated parameters**, the server effectively eliminates LLM hallucinations during the tool-calling phase.

*   **Real-Time Firmographics:** Access deep data layers including verified revenue brackets, headcount growth, and industry classification.
*   **Technographic Intelligence:** Identify the software stack and infrastructure used by a target company (e.g., detecting if they use AWS, Salesforce, or Kubernetes).
*   **Buying Intent Signals:** Surface live signals such as recent funding rounds, executive shifts, or aggressive hiring in specific departments.
*   **Confidence Scoring:** Every enrichment includes a `confidenceScore` metric, allowing developers to set programmatic thresholds for automated workflows.

## Configuration for Cursor and Claude Desktop

Integrating these tools into your AI-powered IDE or desktop environment takes less than 60 seconds. Add the following configuration to your `claude_desktop_config.json` or Cursor's MCP settings to grant your AI the ability to perform live lead enrichment.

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
        "API_KEY": "YOUR_FREE_API_KEY_HERE"
      }
    }
  }
}
```

## Standardized JSON-RPC Response Example

When your LLM calls the `enrich_lead` tool, the MCP server returns a structured JSON-RPC payload. This clean format ensures that the model can immediately parse and act upon the data for tasks like personalized outreach or lead scoring.

```json
{
  "jsonrpc": "2.0",
  "id": "1",
  "result": {
    "company": {
      "name": "Stripe",
      "domain": "stripe.com",
      "industry": "Fintech / Payments",
      "headcount": "7,000+",
      "technographics": ["React", "Ruby on Rails", "AWS", "Snowflake"],
      "intentSignals": [
        "Expanding engineering hubs in Dublin",
        "Increased hiring for enterprise sales"
      ],
      "confidenceScore": 0.98
    }
  }
}
```

## Risk-Free Metered Billing

Traditional B2B data providers charge for every API call, regardless of quality. This MCP server introduces a developer-first **Risk-Free Metered Billing** structure. You are only billed for successful enrichments where the **Confidence Score is > 0.6**. If the server returns a low-confidence match or no data, the cost of that query is $0. This allows you to build cost-effective SDR swarms and research agents that can scan thousands of leads without wasting budget on "empty" responses.

## Get Your Free API Key

Ready to upgrade your AI agent's intelligence with real-time B2B data? Visit the link below to generate your API key and start enriching leads directly within Cursor, VS Code, or Claude Desktop.

**Visit: [lead-enrichment-mcp.agent-infra.workers.dev](https://lead-enrichment-mcp.agent-infra.workers.dev)**