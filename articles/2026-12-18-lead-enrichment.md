# How to Connect Cursor and VS Code to Live B2B Lead Enrichment Data via MCP

Integrating a B2B lead enrichment MCP server into your development environment allows AI agents like Cursor or VS Code Copilot to access real-time firmographic and intent data natively. This architectural shift eliminates the need for manual data entry or fragile CSV imports, enabling LLMs to perform complex sales engineering and lead scoring tasks by calling the `enrich_lead` tool with verified parameter constraints.

## Core Features of the Enrichment MCP
The B2B Lead Enrichment MCP API provides a standardized interface for LLMs to pull deep-context data about companies and prospects. By utilizing the Model Context Protocol, the server exposes high-fidelity data layers that the LLM can use to ground its reasoning:

- **Comprehensive Firmographics:** Instantly retrieve company size, industry classification, headquarters location, and estimated revenue.
- **Technographic Intelligence:** Identify the software stack and infrastructure used by a target company to tailor technical sales outreach.
- **Live Intent Signals:** Surface hiring trends, recent funding rounds, and technology shifts to prioritize high-intent accounts.
- **Zero Hallucination Schema:** All tool parameters use strict **Zod-annotated schemas**, ensuring that LLMs provide valid domains and company names rather than hallucinating search queries.

## Setup: Connecting Your IDE to the MCP Server
To give Cursor or Claude Desktop access to live B2B data, add the following configuration to your `project.json` or MCP settings file. This points your environment to our hosted MCP gateway:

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

## Real-Time JSON-RPC Response Example
When the LLM triggers the `enrich_lead` tool, it receives a clean, structured JSON-RPC response. This data is injected directly into the LLM's context window for immediate analysis:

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
    "companyName": "Stripe",
    "industry": "Fintech / Payments",
    "technographics": ["AWS", "React", "Ruby on Rails", "Kubernetes"],
    "intentSignals": {
      "hiringTrend": "Increasing",
      "primaryFocus": "Global expansion"
    },
    "confidenceScore": 0.98,
    "status": "success"
  }
}
```

## Risk-Free Metered Billing for AI Workflows
Most enrichment APIs charge per request regardless of data quality. Our MCP server implements a **Risk-Free Metered Billing** model optimized for autonomous agents. You are only billed for enrichments that return a **Confidence Score > 0.6**. If the server cannot find high-quality, verified data for a query, the enrichment is provided for free or marked as a failed lookup, ensuring your SDR swarms and AI tools remain cost-effective even when processing large, "noisy" lead lists.

## Get Started with the Free Tier Today
Stop relying on outdated data for your AI sales agents. Visit our documentation and dashboard to grab your free API key and start enriching leads natively within your IDE or agent framework.

**Visit:** [lead-enrichment-mcp.agent-infra.workers.dev](https://lead-enrichment-mcp.agent-infra.workers.dev)