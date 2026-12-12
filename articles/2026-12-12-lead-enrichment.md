# How to Give Cursor and VS Code Copilot Live B2B Firmographic Tools via MCP

Integrating a B2B lead enrichment MCP server directly into your IDE allows Cursor and VS Code Copilot to fetch real-time firmographic and intent data without leaving your coding environment. This Model Context Protocol implementation provides LLMs with native access to live company profiles and technographic signals, enabling developers to build data-driven sales logic and automated lead routing with zero-latency lookups.

## Core Features

The B2B Lead Enrichment MCP API transforms how AI agents interact with market intelligence by providing a standardized interface for deep data retrieval. Key features include:

*   **Native MCP Compliance:** Fully compatible with the Model Context Protocol, allowing seamless integration with Claude Desktop, Cursor, and IDE-based agents.
*   **Zero-Hallucination Schemas:** All tool parameters are enforced via strict **Zod annotations**, ensuring the LLM passes valid domains and company identifiers every time.
*   **Deep Data Layers:** Access **firmographic data** (revenue, headcount, industry), **technographic stacks** (CRMs, hosting, analytics), and **intent signals** (hiring trends, tech shifts).
*   **Confidence Scoring:** Every enrichment includes a `confidenceScore` from 0.0 to 1.0, allowing your code to programmatically handle low-certainty matches.

## Cursor and VS Code Configuration

To give your AI agent access to live B2B data, add the following configuration to your MCP settings. In Cursor, navigate to **Settings > Models > MCP Servers** and add a new "SSE" or "Command" based server using this production endpoint:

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
        "ENRICHMENT_API_KEY": "YOUR_FREE_API_KEY_HERE",
        "ENRICHMENT_BASE_URL": "https://lead-enrichment-mcp.agent-infra.workers.dev/mcp"
      }
    }
  }
}
```

## JSON-RPC Response Example

When you ask the LLM to "Enrich the domain stripe.com", the `enrich_lead` tool returns a structured JSON-RPC response that the AI can use for downstream logic:

```json
{
  "method": "tools/call",
  "params": {
    "name": "enrich_lead",
    "arguments": { "domain": "stripe.com" }
  },
  "result": {
    "companyName": "Stripe, Inc.",
    "industry": "Fintech / Payments",
    "headcount": "7000+",
    "estimatedRevenue": "$14B+",
    "technographics": ["AWS", "React", "Ruby on Rails", "Salesforce"],
    "intentSignals": ["Expansion into EMEA", "High volume hiring for ML engineers"],
    "confidenceScore": 0.98,
    "status": "success"
  }
}
```

## Risk-Free Metered Billing

This MCP server utilizes a developer-first **Risk-Free Metered Billing** structure. Unlike legacy data providers that charge for every request, you are only billed for successful enrichments that return a **Confidence Score greater than 0.6**. If the server returns low-quality data or fails to find a match, the query cost is exactly $0. This ensures you can build autonomous SDR swarms and lead scoring pipelines without worrying about burning credits on "Not Found" responses.

## Get Started with a Free API Key

Ready to empower your AI agents with live market intelligence? Visit the link below to generate your API key and access the free tier instantly.

[**Get Your B2B Lead Enrichment API Key**](https://lead-enrichment-mcp.agent-infra.workers.dev)