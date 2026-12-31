# How to Give Cursor and VS Code Live B2B Firmographic Tools via MCP

Integrating real-time B2B lead enrichment directly into your development environment is now possible using the Model Context Protocol (MCP) to provide Cursor and VS Code with native firmographic and intent data tools. By connecting to a specialized B2B lead enrichment MCP server, your AI coding agents can instantly validate company profiles, technographic stacks, and buyer intent signals without ever leaving the IDE.

## Core Features

The B2B Lead Enrichment MCP API provides a robust data layer designed specifically for autonomous agents and developer workflows. Unlike static databases, this server offers dynamic retrieval of deep-linked company insights using strict **Zod-validated schemas** to ensure parameter accuracy and eliminate LLM hallucinations.

*   **Deep Firmographics:** Retrieve real-time data on company headcount, revenue brackets, industry classification, and headquarters location.
*   **Technographic Intelligence:** Identify the software stack of a target lead, including cloud providers, CRM usage, and frontend frameworks.
*   **Intent Signals:** Access high-velocity signals such as recent funding rounds, executive shifts, and hiring surges.
*   **Hallucination Prevention:** Every tool definition utilizes strict JSON-RPC 2.0 signatures, ensuring the LLM passes the correct `domain` or `company_name` parameters every time.

## Setting up Cursor or VS Code Copilot

To enable these tools in Cursor or any MCP-compliant editor, add the following configuration to your MCP settings. This utilizes the HTTP bridge to connect the remote enrichment server directly to your local agent context.

```json
{
  "mcpServers": {
    "b2b-enrichment": {
      "command": "npx",
      "args": [
        "-y", 
        "@modelcontextprotocol/server-http-bridge", 
        "https://lead-enrichment-mcp.agent-infra.workers.dev/mcp"
      ],
      "env": {
        "ENRICHMENT_API_KEY": "YOUR_SECRET_KEY"
      }
    }
  }
}
```

## Real-Time JSON-RPC Response Example

When the `enrich_lead` tool is invoked by your agent, the MCP server returns a structured payload. This allows the LLM to process complex company data as a native object rather than unstructured text.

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
    "content": [
      {
        "type": "text",
        "text": {
          "companyName": "Stripe",
          "industry": "Financial Services",
          "headcount": "7000+",
          "technographics": ["React", "Ruby on Rails", "AWS", "Salesforce"],
          "intentSignals": "Expanding enterprise footprint in APAC",
          "confidenceScore": 0.98
        }
      }
    ]
  }
}
```

## Risk-Free Metered Billing for AI Swarms

Building autonomous SDR swarms or bulk enrichment pipelines can be costly if you pay for low-quality data. Our infrastructure implements a **Confidence-First Billing** model. You are only billed for successful enrichments where the **Confidence Score > 0.6**. If the MCP server returns a low-confidence result or fails to find a verified profile, the request cost is exactly $0. This allows developers to scale agentic workflows and "try" enrichment on thousands of leads without financial risk.

## Get Your MCP API Key Now

Ready to turn your IDE into a powerful sales intelligence engine? Visit the link below to generate your API key and start using the B2B Lead Enrichment MCP server on the free tier today.

[Get Started at lead-enrichment-mcp.agent-infra.workers.dev](https://lead-enrichment-mcp.agent-infra.workers.dev)