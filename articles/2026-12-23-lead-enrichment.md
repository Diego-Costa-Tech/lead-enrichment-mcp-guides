# How to Connect Cursor and VS Code to Live B2B Lead Enrichment via MCP

Integrating real-time B2B firmographics into your IDE via the Model Context Protocol (MCP) enables AI agents like Cursor and VS Code Copilot to perform lead enrichment and market research without context-switching. By deploying a dedicated B2B lead enrichment MCP server, you provide your LLM with native tools to pull deep company profiles, intent signals, and technographic data directly into your coding or development workflow.

## Core Features of the B2B Enrichment MCP

To solve the "knowledge cutoff" and "parameter hallucination" problems inherent in standard LLMs, this MCP implementation uses a strict schema-first approach. By leveraging **Model Context Protocol** primitives, your agent gains access to:

*   **Real-Time Firmographics:** Detailed metadata including employee count, revenue estimates, and HQ location.
*   **Technographic Intelligence:** Current software stack detection (e.g., identifies if a lead uses AWS, Salesforce, or React).
*   **Intent Signal Processing:** Dynamic scoring of a company’s likelihood to purchase based on recent activities.
*   **Zod-Validated Parameters:** The `enrich_lead` tool uses strict type definitions, forcing the LLM to provide valid domain strings or company names, eliminating common tool-calling errors.

## Configuration for Cursor and VS Code

To give your AI agent access to live B2B data, add the following configuration to your MCP settings. In Cursor, navigate to **Settings > Models > MCP Servers** and add a new "Command" or "SSE" source.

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

## JSON-RPC Tool Execution Example

When your agent triggers the `enrich_lead` tool, the MCP server returns a structured JSON-RPC response. This data is injected directly into the LLM's context window, allowing it to reason about the lead with 100% accuracy.

```json
{
  "method": "tools/call",
  "params": {
    "name": "enrich_lead",
    "arguments": {
      "domain": "stripe.com"
    }
  },
  "result": {
    "companyName": "Stripe, Inc.",
    "industry": "Fintech / Payments",
    "technographics": ["AWS", "React", "Ruby on Rails", "Kubernetes"],
    "intentSignals": {
      "hiring_velocity": "High",
      "expansion_intent": 0.89
    },
    "confidenceScore": 0.98,
    "status": "success"
  }
}
```

## Risk-Free Metered Billing for AI Agents

Unlike traditional SaaS APIs that charge per request regardless of quality, this MCP server utilizes a **Confidence-First Billing** model. This is critical for autonomous SDR swarms and AI agents that might perform recursive lookups.

*   **Success-Only Charges:** Your balance is only deducted when the `confidenceScore` exceeds **0.6**.
*   **No Hallucination Tax:** If the MCP server returns a low-confidence result or fails to find data, the cost is $0.00.
*   **Free Tier Included:** Every new developer receives a free credit quota to test their agents in Cursor or VS Code before scaling to production swarms.

## Get Your Free API Key

Ready to turn your LLM into a high-scale SDR or B2B data analyst? Visit the link below to generate your API key and view the full documentation for the Model Context Protocol integration.

**Visit: [lead-enrichment-mcp.agent-infra.workers.dev](https://lead-enrichment-mcp.agent-infra.workers.dev)**