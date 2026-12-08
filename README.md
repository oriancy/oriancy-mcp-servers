# Oriancy MCP Servers — Sovereign B2B Intelligence & Compliance Suite

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![MCP Transport: Streamable HTTP](https://img.shields.io/badge/MCP-Streamable%20HTTP-2F6CA3.svg)](https://modelcontextprotocol.io)
[![Apify Store](https://img.shields.io/badge/Apify%20Store-4%20Live%20Actors-4D8A6B.svg)](https://apify.com/oriancy)

Four lightweight, **Pure-HTTP remote Model Context Protocol (MCP) servers** hosted live on [`mcp.apify.com`](https://mcp.apify.com) (128–256 MB RAM, zero Playwright, zero HTML scraping), powered exclusively by official US, EU, French, UK, Swiss, and UN sovereign public data feeds.

**Free to try** on [Apify's $5/mo Free tier](https://apify.com/oriancy) — transparent `PAY_PER_EVENT` pricing starting at **`$0.00005` per run start**.

---

## Live Remote MCP Servers

| Server / Apify Slug | Official Sovereign Data Sources | Live Pricing (`PAY_PER_EVENT`) | Hosted Streamable HTTP Endpoint |
|---|---|---|---|
| **[`sec-form-d-funding-signals-mcp`](https://apify.com/oriancy/sec-form-d-funding-signals-mcp)** | US SEC EDGAR Form D & D/A XML (`17 U.S.C. § 105` Public Domain) | `$0.00005` start · `$0.0035` / filing (`$0.0024` GOLD) | `https://mcp.apify.com/?actors=oriancy/sec-form-d-funding-signals-mcp` |
| **[`global-eu-sanctions-screening-mcp`](https://apify.com/oriancy/global-eu-sanctions-screening-mcp)** | US OFAC SLS, EU FSF, UN SC, UK FCDO 2026, FR DG Trésor, CH SECO (pre-warmed KVS `< 3s`) | `$0.00005` start · `$0.005` / entity · `$0.010` / SHA-256 cert (opt-in) | `https://mcp.apify.com/?actors=oriancy/global-eu-sanctions-screening-mcp` |
| **[`eu-fr-kyb-compliance-mcp`](https://apify.com/oriancy/eu-fr-kyb-compliance-mcp)** | INSEE Recherche d'Entreprises, DILA BODACC (GDPR-redacted), GLEIF LEI (`CC0 1.0`), EU VIES REST | `$0.00005` start · `$0.008` / dossier · `$0.002` / VIES verified | `https://mcp.apify.com/?actors=oriancy/eu-fr-kyb-compliance-mcp` |
| **[`eu-fr-public-tenders-mcp`](https://apify.com/oriancy/eu-fr-public-tenders-mcp)** | BOAMP (DILA OpenDataSoft v2.1), TED Europa Search API v3 (3-tier deduplication) | `$0.00005` start · `$0.004` / tender (`$0.0028` GOLD) | `https://mcp.apify.com/?actors=oriancy/eu-fr-public-tenders-mcp` |

> **All-in-one endpoint** (mounts all 4 servers in a single MCP connection):
> `https://mcp.apify.com/?actors=oriancy/sec-form-d-funding-signals-mcp,oriancy/global-eu-sanctions-screening-mcp,oriancy/eu-fr-kyb-compliance-mcp,oriancy/eu-fr-public-tenders-mcp`

---

## Quickstart Configuration (Copy-Paste)

Get a free API token in **Apify Console → Settings → API & Integrations** (includes $5/mo Free tier credits).

### Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "oriancy-b2b-suite": {
      "url": "https://mcp.apify.com/?actors=oriancy/sec-form-d-funding-signals-mcp,oriancy/global-eu-sanctions-screening-mcp,oriancy/eu-fr-kyb-compliance-mcp,oriancy/eu-fr-public-tenders-mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "oriancy-b2b-suite": {
      "type": "http",
      "url": "https://mcp.apify.com/?actors=oriancy/sec-form-d-funding-signals-mcp,oriancy/global-eu-sanctions-screening-mcp,oriancy/eu-fr-kyb-compliance-mcp,oriancy/eu-fr-public-tenders-mcp",
      "headers": {
        "Authorization": "Bearer ${input:apify_api_token}"
      }
    }
  },
  "inputs": [
    {
      "id": "apify_api_token",
      "type": "promptString",
      "description": "Apify API Token",
      "password": true
    }
  ]
}
```

### Windsurf (`~/.codeium/windsurf/mcp_config.json`)

```json
{
  "mcpServers": {
    "oriancy-b2b-suite": {
      "serverUrl": "https://mcp.apify.com/?actors=oriancy/sec-form-d-funding-signals-mcp,oriancy/global-eu-sanctions-screening-mcp,oriancy/eu-fr-kyb-compliance-mcp,oriancy/eu-fr-public-tenders-mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

### Claude Desktop (`claude_desktop_config.json`)

Claude Desktop supports remote Streamable HTTP MCP servers via **Settings → Connectors → Add custom connector** (using the URL above + Apify OAuth/Bearer), or locally via `mcp-remote`:

```json
{
  "mcpServers": {
    "oriancy-b2b-suite": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://mcp.apify.com/?actors=oriancy/sec-form-d-funding-signals-mcp,oriancy/global-eu-sanctions-screening-mcp,oriancy/eu-fr-kyb-compliance-mcp,oriancy/eu-fr-public-tenders-mcp",
        "--header",
        "Authorization: Bearer YOUR_APIFY_API_TOKEN"
      ]
    }
  }
}
```

### n8n (MCP Client Tool Node or Ready-to-Import Workflows)

In n8n, add an **MCP Client Tool** node connected to an AI Agent:
- **Endpoint**: `https://mcp.apify.com/?actors=oriancy/sec-form-d-funding-signals-mcp,oriancy/global-eu-sanctions-screening-mcp,oriancy/eu-fr-kyb-compliance-mcp,oriancy/eu-fr-public-tenders-mcp`
- **Server Transport**: `HTTP Streamable`
- **Authentication**: `Bearer Auth` with your Apify API token

Ready-to-import n8n workflow JSON templates are included in [`examples/`](examples/):
- [`examples/n8n-sec-form-d-to-slack-clay.json`](examples/n8n-sec-form-d-to-slack-clay.json) — Weekday SEC Form D funding signal pipeline to Clay & Slack.
- [`examples/n8n-kyb-plus-sanctions-chain.json`](examples/n8n-kyb-plus-sanctions-chain.json) — Automated EU/FR KYB + 6-list sanctions screening chain with SHA-256 audit proofs.

---

## Real Input / Output Examples

### 1. SEC Form D Funding Signals (`oriancy/sec-form-d-funding-signals-mcp`)

**Input:**
```json
{
  "daysBack": 7,
  "minOfferingAmountUsd": 1000000,
  "industryGroup": "Technology",
  "excludePooledInvestmentFunds": true,
  "deduplicateAmendments": true,
  "maxResults": 10
}
```

**Output (dataset item):**
```json
{
  "issuerName": "Acme Robotics Inc.",
  "cik": "0002012345",
  "formType": "D",
  "filingDate": "2026-12-07",
  "industryGroup": "Other Technology",
  "totalOfferingAmountUsd": 8500000,
  "totalAmountSoldUsd": 6200000,
  "federalExemptions": ["06b"],
  "issuerCity": "San Francisco",
  "issuerStateOrCountry": "CA",
  "primaryExecutiveName": "Jane Doe",
  "primaryExecutiveTitle": "Chief Executive Officer",
  "secFilingUrl": "https://www.sec.gov/Archives/edgar/data/2012345/000201234526000001/primary_doc.xml"
}
```

### 2. Global & EU Sanctions Screening (`oriancy/global-eu-sanctions-screening-mcp`)

**Input:**
```json
{
  "entities": [
    { "referenceId": "CLEAN-001", "name": "OVH SAS", "entityType": "ORGANIZATION", "countryCode": "FR" },
    { "referenceId": "TEST-SANCTION-001", "name": "Bank Rossiya", "entityType": "ORGANIZATION", "countryCode": "RU" }
  ],
  "generateAuditCertificate": true
}
```

**Output (dataset item):**
```json
{
  "referenceId": "TEST-SANCTION-001",
  "queryName": "Bank Rossiya",
  "matchStatus": "MATCH",
  "highestScore": 1.0,
  "matchedLists": ["OFAC_SLS", "EU_FSF", "UK_FCDO", "FR_DG_TRESOR", "CH_SECO"],
  "auditCertificateSha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
}
```

### 3. EU & France KYB Compliance (`oriancy/eu-fr-kyb-compliance-mcp`)

**Input:**
```json
{
  "queries": [
    { "siren": "542065479", "countryCode": "FR" },
    { "vatNumber": "IE6388047V" }
  ],
  "includeBodaccRisk": true,
  "includeViesVat": true
}
```

**Output (dataset item):**
```json
{
  "siren": "542065479",
  "legalName": "OVH",
  "countryCode": "FR",
  "status": "ACTIVE",
  "vatNumber": "FR22542065479",
  "viesValid": true,
  "lei": "96950026V1N93N32X041",
  "bodaccInsolvencyRisk": "LOW"
}
```

### 4. EU & France Public Tenders (`oriancy/eu-fr-public-tenders-mcp`)

**Input:**
```json
{
  "cpvCodes": ["72", "48"],
  "countries": ["FR"],
  "sources": ["BOAMP", "TED"]
}
```

**Output (dataset item):**
```json
{
  "tenderId": "BOAMP-26-142891",
  "sources": ["BOAMP", "TED"],
  "title": "Prestations de développement logiciel et hébergement cloud souverain",
  "buyerCountry": "FR",
  "cpvCodes": ["72200000"],
  "deadlineDate": "2026-12-28",
  "noticeUrl": "https://www.boamp.fr/pages/avis/?q=idweb:26-142891"
}
```

---

## Official MCP Registry Manifests

This repository includes schema-validated manifests (`2025-12-11`) for [`registry.modelcontextprotocol.io`](https://registry.modelcontextprotocol.io):

- Root suite manifest: [`server.json`](server.json) (`io.github.oriancy/oriancy-mcp-servers`)
- Per-server manifests: [`manifests/`](manifests/)

Validate locally with [`mcp-publisher`](https://github.com/modelcontextprotocol/registry):

```bash
mcp-publisher validate
```

---

## Links & Support

- **Apify Store Profile**: [https://apify.com/oriancy](https://apify.com/oriancy)
- **Studio**: [https://oriancy.com](https://oriancy.com)
- **Self-Hosted n8n Production Starter (MIT)**: [oriancy/n8n-production-starter](https://github.com/oriancy/n8n-production-starter)
- **Support**: [support@oriancy.com](mailto:support@oriancy.com)
- **License**: [MIT](LICENSE)
