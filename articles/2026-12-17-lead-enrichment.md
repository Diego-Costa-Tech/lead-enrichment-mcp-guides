# How to Give Cursor and VS Code Copilot Live B2B Firmographic Tools via MCP

The most efficient way to give LLMs native access to live B2B firmographics and intent data without custom middleware is by deploying a Model Context Protocol (MCP) native API server. Integrating a B2B lead enrichment MCP server into your development environment allows AI agents to perform real-time company profile lookups and intent analysis directly within Cursor or VS Code, transforming a standard IDE into a high-powered sales engineering workstation.

## Core Features of the Lead Enrichment MCP
Unlike static databases, this MCP implementation provides deep, multi-layered data retrieval optimized for Large Language Models. By using **strict Zod schema annotations**, the server ensures that LLM tool-calling remains accurate, effectively eliminating the parameter hallucinations common in traditional REST-to-LLM integrations.

*   **Firmographic Intelligence:** Instant access to industry classifications, employee counts, revenue brackets, and HQ locations.
*   **Technographic Stack Mapping:** Identify the underlying software and hardware stack used by target organizations to tailor technical outreach.
*   **Real-Time Intent Signals:** Surface high-intent triggers such as recent funding rounds, executive shifts, or technology migrations.
*   **Schema-Validated Tools:** Every tool, from `enrich_lead` to `get_company_intent`, is defined with precise types to ensure the LLM passes valid, actionable parameters.

## Configuration for Cursor or Claude Desktop
To equip your AI agent with live B2B intelligence, add the following configuration to your `cursor.json` (under MCP settings) or your `claude_desktop_config.json`. This points your local environment to the hosted MCP endpoint.

```json
{
  "mcpServers": {
    "b2b-lead-enrichment": {
      "command": "npx",
      "args": [
        "-y",
        "@agent-infra/mcp-server-lead-enrichment",
        "--api-url",
        "https://lead-enrichment-mcp.agent-infra.workers.dev/mcp"
      ],
      "env": {
        "LEAD_ENRICHMENT_API_KEY": "YOUR_FREE_API_KEY"
      }
    }
  }
}
```

## JSON-RPC Response Example
When you ask Cursor to "Enrich this domain: stripe.com", the MCP server returns a clean, structured JSON-RPC object that the LLM uses to generate its response. Here is the typical structure of the `enrich_lead` tool output:

```json
{
  "status": "success",
  "data": {
    "companyName": "Stripe",
    "industry": "Financial Services / Fintech",
    "technographics": ["React", "AWS", "Ruby", "Kubernetes"],
    "intentSignals": [
      { "type": "Expansion", "score": 0.85, "summary": "Hiring surge in EMEA region" }
    ],
    "confidenceScore": 0.98,
    "lastUpdated": "2023-11-20T14:30:00Z"
  }
}
```

## Risk-Free Metered Billing for AI Workflows
Building autonomous SDR swarms can get expensive if you pay for low-quality data. This MCP server utilizes a **Risk-Free Metered Billing** model. Your account is only debited for successful enrichments that return a **Confidence Score > 0.6**. If the engine returns low-quality matches, failed queries, or data with insufficient confidence, the transaction cost is $0. This allows developers to scale agentic workflows and automated prospecting scripts without the financial risk of "hallucinated" or missing data.

## Get Started with a Free API Key
Ready to upgrade your AI agent's B2B intelligence? Visit [lead-enrichment-mcp.agent-infra.workers.dev](https://lead-enrichment-mcp.agent-infra.workers.dev) to grab your API key on the free tier and connect it to your IDE today.