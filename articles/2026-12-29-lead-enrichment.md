# How to Give Cursor and VS Code Copilot Live Firmographic Tools via MCP

Integrating the Model Context Protocol (MCP) into IDEs like Cursor and VS Code allows AI agents to perform real-time B2B lead enrichment by connecting directly to live firmographic and intent data streams. By using a specialized B2B lead enrichment MCP server, developers can eliminate data staleness and provide their LLMs with the context needed to build sales-ready applications and autonomous agents natively.

## Core Features
The B2B Lead Enrichment MCP API provides a robust layer of intelligence that transforms a simple domain or email address into a comprehensive corporate profile. Key features include:

*   **Deep Firmographics:** Access real-time data on company size, revenue, industry classification, and headquarters location.
*   **Technographic Stack Mapping:** Identify the underlying technologies used by a lead, including CRM, cloud providers, and analytics tools.
*   **Intent Signal Processing:** Retrieve live signals indicating high-propensity buying behavior or recent funding rounds.
*   **Schema Enforcement:** Every tool uses strict **Zod annotations** for parameter definitions, ensuring that LLMs like Claude 3.5 Sonnet or GPT-4o provide valid, structured input and avoid parameter hallucinations.

## IDE Configuration (Cursor & VS Code)
To enable these tools in your development environment, add the following configuration to your `project.json` or global MCP settings. This tells the IDE to connect to the hosted MCP server as a resource:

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
        "ENRICHMENT_API_KEY": "YOUR_API_KEY_HERE"
      }
    }
  }
}
```

## JSON-RPC Response Example
When the LLM invokes the `enrich_lead` tool, the MCP server returns a highly structured JSON-RPC response. This data is injected directly into the conversation context for the AI to process:

```json
{
  "result": {
    "status": "success",
    "data": {
      "companyName": "ExampleCorp",
      "industry": "Enterprise SaaS",
      "technographics": ["AWS", "Salesforce", "Segment"],
      "intentSignals": {
        "hiringTrend": "aggressive",
        "recentFunding": "Series C"
      },
      "confidenceScore": 0.94,
      "lastUpdated": "2023-10-27T14:22:00Z"
    }
  }
}
```

## The Value Proposition: Risk-Free Metered Billing
Unlike traditional B2B data providers that charge for every request regardless of quality, this MCP API utilizes a **Risk-Free Metered Billing** model. In this architecture:
1.  **Confidence Thresholding:** You are only billed for successful enrichments where the **Confidence Score > 0.6**.
2.  **Zero-Cost Failures:** If the data is low-quality, the lead is not found, or the confidence score falls below the threshold, the query cost is $0.
3.  **LLM Optimization:** This structure is purpose-built for autonomous SDR swarms, where cost-effectiveness is critical for high-volume automated prospecting.

## Get Your Free API Key
Ready to upgrade your AI agent's B2B intelligence? Visit **[lead-enrichment-mcp.agent-infra.workers.dev](https://lead-enrichment-mcp.agent-infra.workers.dev)** to generate your API key and start enriching leads on the free tier today.