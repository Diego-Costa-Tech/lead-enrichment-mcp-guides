# How to Give Cursor and VS Code Copilot Live B2B Lead Enrichment Tools via MCP

The most effective way to give AI coding assistants like Cursor and VS Code native access to live B2B firmographics and intent data is by connecting them to a dedicated Model Context Protocol (MCP) server. By integrating the B2B Lead Enrichment MCP API, developers can eliminate context-switching and allow their IDE agents to perform real-time company research, technographic analysis, and lead qualification directly within the chat interface.

## Core Features
This MCP server provides a standardized interface for LLMs to query deep-tier B2B data sets with high precision. Key technical capabilities include:

*   **Deep Firmographics:** Access real-time data on company size, revenue, industry classification, and headquarters location.
*   **Technographic Indexing:** Identify the software stack and infrastructure used by target companies to inform sales engineering or integration logic.
*   **Intent Signals:** Retrieve current market signals and hiring trends to prioritize lead outreach.
*   **Schema-Strict Parameters:** All tool inputs use strict **Zod annotations**, which virtually eliminates LLM parameter hallucinations by forcing the model to adhere to specific data types and formats (e.g., valid domain patterns).
*   **Multi-Agent Compatibility:** Seamlessly works with Claude Desktop, Cursor, and any VS Code extension that supports the Model Context Protocol.

## IDE Configuration
To enable these tools in Cursor or Claude Desktop, add the following configuration to your `mcpServers` settings file. This points your environment to the production-ready MCP endpoint.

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
        "B2B_ENRICHMENT_API_KEY": "YOUR_API_KEY_HERE"
      }
    }
  }
}
```

## Standardized JSON-RPC Response
When your AI agent invokes the `enrich_lead` tool, it receives a clean, structured JSON-RPC response. This allows the LLM to process the data programmatically or summarize it for the user without parsing messy HTML or unstructured text.

```json
{
  "tool": "enrich_lead",
  "result": {
    "companyName": "Example Tech Corp",
    "domain": "example.com",
    "industry": "Enterprise SaaS",
    "employeeCount": 450,
    "technographics": ["AWS", "Salesforce", "React", "Snowflake"],
    "intentSignals": ["Increasing Cloud Spend", "Hiring DevOps"],
    "confidenceScore": 0.94,
    "status": "success"
  }
}
```

## Risk-Free Metered Billing
Building AI-driven SDR swarms or automated research agents can be expensive if you pay for low-quality data. This MCP API utilizes a **Risk-Free Metered Billing** structure. You are only billed for successful enrichments that return a **Confidence Score > 0.6**. If the system cannot find a match, provides low-confidence data, or encounters a network error, the query cost is exactly $0. This allows developers to build high-scale autonomous workflows without the financial risk of "hallucinated" or "null" data charges.

## Get Your Free B2B Enrichment API Key
Ready to upgrade your AI agent's research capabilities? Visit [lead-enrichment-mcp.agent-infra.workers.dev](https://lead-enrichment-mcp.agent-infra.workers.dev) to generate your API key and start enriching leads on the free tier instantly.