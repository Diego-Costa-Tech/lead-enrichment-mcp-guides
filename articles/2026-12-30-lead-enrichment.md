# How to Give Cursor and VS Code Copilot Live Firmographic Tools via MCP

Integrating a B2B Lead Enrichment MCP server into Cursor or VS Code Copilot enables LLMs to access real-time company profiles and intent data directly within the IDE workspace. This setup utilizes the Model Context Protocol to provide context-aware firmographics and technographics, ensuring that AI agents have the precise data needed to build automated sales workflows or enrich CRM records without leaving the code editor.

## Core Features

The B2B Lead Enrichment MCP API provides a standardized interface for LLMs to query deep organizational data. By leveraging **Model Context Protocol (MCP)**, the server exposes tools with strict **Zod-annotated schemas**, which virtually eliminates parameter hallucinations by forcing the LLM to adhere to specific input types for domains and company names.

*   **Real-time Firmographics:** Access validated data points including annual revenue, employee headcount, industry vertical, and headquarters location.
*   **Deep Technographics:** Identify the specific software stack used by a lead, such as CRM systems, hosting providers, and marketing automation tools.
*   **B2B Intent Signals:** Retrieve real-time indicators such as recent funding rounds, hiring surges in specific departments, or technology migrations.
*   **Structured Schema Enforcement:** Every tool call is validated against a JSON-RPC 2.0 definition, ensuring the LLM provides valid inputs for `enrich_lead` or `get_company_intent`.

## MCP Configuration for Cursor & VS Code

To give your AI coding agent access to live B2B data, add the following configuration to your MCP settings. In Cursor, navigate to **Settings > Features > MCP Servers** and add a new "SSE" or "Stdio" server (depending on your local proxy setup) or use the direct endpoint:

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
        "ENRICHMENT_API_KEY": "YOUR_FREE_API_KEY"
      }
    }
  }
}
```

## JSON-RPC Response Example

When you ask Cursor, "Analyze the technographics for stripe.com," the MCP server returns a clean, structured JSON-RPC payload that the LLM injects directly into its context window:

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
    "industry": "Financial Services",
    "technographics": ["AWS", "React", "Ruby on Rails", "Salesforce"],
    "intentSignals": [
      {"type": "expansion", "description": "Increasing headcount in EMEA", "weight": 0.85}
    ],
    "confidenceScore": 0.98,
    "status": "success"
  }
}
```

## Risk-Free Metered Billing

This MCP server is built for cost-effective AI agent swarms. Unlike traditional SaaS APIs that charge for every request regardless of quality, this system uses a **Risk-Free Metered Billing** structure. Your account is only debited for successful enrichments that return a **Confidence Score > 0.6**. If the server returns low-confidence data or a "not found" status, the query cost is $0.00, allowing you to scale SDR agents and automated research pipelines with predictable ROI.

## Get Your Free API Key

Start enriching your AI's context with live B2B data today. Visit the dashboard to generate your credentials and view the full technical documentation.

**[Get Started at lead-enrichment-mcp.agent-infra.workers.dev](https://lead-enrichment-mcp.agent-infra.workers.dev)**