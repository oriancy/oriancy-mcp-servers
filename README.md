# Oriancy MCP Servers — Sovereign B2B Intelligence & Compliance Suite

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-oriancy-oriancy-mcp-servers-c422964d/badge.svg)](https://www.tensorblock.co/mcp/servers/github-oriancy-oriancy-mcp-servers-c422964d)

[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-io.github.oriancy%2Foriancy--mcp--servers-1F6FEB.svg)](https://registry.modelcontextprotocol.io)
[![MCP Transport: Streamable HTTP](https://img.shields.io/badge/MCP-Streamable%20HTTP-2F6CA3.svg)](https://modelcontextprotocol.io)
[![Apify Store](https://img.shields.io/badge/Apify%20Store-6%20Live%20Actors-4D8A6B.svg)](https://apify.com/oriancy)
[![Architecture](https://img.shields.io/badge/Pure--HTTP-0%20Playwright%20%C2%B7%200%20API%20Key-111827.svg)](#architecture--measured-performance)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Six **Pure-HTTP remote Model Context Protocol (MCP) servers** hosted live on [`mcp.apify.com`](https://mcp.apify.com) — **128–256 MB RAM, 0 Playwright, 0 HTML scraping, 0 external API keys** — powered exclusively by official US, EU, French, UK, Swiss, and UN sovereign public data feeds.

- **Official MCP Registry ID**: `io.github.oriancy/oriancy-mcp-servers` (indexed on Official MCP Registry, Glama & mcp.so)
- **Measured Latency**: **`4.35 s`** live end-to-end screening on `global-eu-sanctions-screening-mcp` via pre-warmed Apify KVS cache across 6 sovereign lists
- **Free to Start**: Works out of the box on [Apify's $5/mo Free tier](https://apify.com/oriancy) — transparent `PAY_PER_EVENT` pricing starting at **`$0.00005` per run start**

---

## Live Remote MCP Servers

| Server / Apify Store Link | Official Sovereign Data Sources | Live Pricing (`PAY_PER_EVENT`) | Hosted Streamable HTTP Endpoint |
|---|---|---|---|
| **[`sec-form-d-funding-signals-mcp`](https://apify.com/oriancy/sec-form-d-funding-signals-mcp)** | US SEC EDGAR Form D & D/A XML (`17 U.S.C. § 105` Public Domain) | `$0.00005` start · `$0.0035` / filing (`$0.0024` GOLD) | `https://mcp.apify.com/?actors=oriancy/sec-form-d-funding-signals-mcp` |
| **[`global-eu-sanctions-screening-mcp`](https://apify.com/oriancy/global-eu-sanctions-screening-mcp)** | US OFAC SLS, EU FSF, UN SC, UK FCDO 2026, FR DG Trésor, CH SECO (pre-warmed KVS, **`4.35 s`** measured) | `$0.00005` start · `$0.005` / entity · `$0.010` / SHA-256 cert (opt-in) | `https://mcp.apify.com/?actors=oriancy/global-eu-sanctions-screening-mcp` |
| **[`eu-fr-kyb-compliance-mcp`](https://apify.com/oriancy/eu-fr-kyb-compliance-mcp)** | INSEE Recherche d'Entreprises, DILA BODACC (GDPR-redacted), GLEIF LEI (`CC0 1.0`), EU VIES REST | `$0.00005` start · `$0.008` / dossier · `$0.002` / VIES verified | `https://mcp.apify.com/?actors=oriancy/eu-fr-kyb-compliance-mcp` |
| **[`eu-fr-public-tenders-mcp`](https://apify.com/oriancy/eu-fr-public-tenders-mcp)** | BOAMP (DILA OpenDataSoft v2.1), TED Europa Search API v3 (3-tier deduplication) | `$0.00005` start · `$0.004` / tender (`$0.0028` GOLD) | `https://mcp.apify.com/?actors=oriancy/eu-fr-public-tenders-mcp` |
| **[`fr-rge-btp-lead-enricher`](https://apify.com/oriancy/fr-rge-btp-lead-enricher)** | ADEME RGE (155k+ active qualifications), Etalab INSEE Recherche d'Entreprises (GDPR opt-out filter), DILA BODACC v2.1 | `$0.00005` start · `$0.01` / lead (`$0.007` GOLD) | `https://mcp.apify.com/?actors=oriancy/fr-rge-btp-lead-enricher` |
| **[`eu-taric-hs-duty-oracle`](https://apify.com/oriancy/eu-taric-hs-duty-oracle)** | HMG Northern Ireland Trade Tariff (`XI` EU TARIC mirror & `GB` UK Global Tariff), EC TEDB VAT SOAP, ECB Eurofxref FX, EU July 2026 €3 HS-line rule | `$0.00005` start · `$0.005` / HS-line (`$0.0035` GOLD) | `https://mcp.apify.com/?actors=oriancy/eu-taric-hs-duty-oracle` |

> **All-in-one Streamable HTTP endpoint** (mounts all 6 servers in a single MCP connection):
> ```text
> https://mcp.apify.com/?actors=oriancy/sec-form-d-funding-signals-mcp,oriancy/eu-fr-public-tenders-mcp,oriancy/eu-fr-kyb-compliance-mcp,oriancy/global-eu-sanctions-screening-mcp,oriancy/fr-rge-btp-lead-enricher,oriancy/eu-taric-hs-duty-oracle
> ```

---

## Architecture & Measured Performance

| Guarantee | Verified Spec |
|---|---|
| **Sanctions Screening Latency** | **`4.35 s`** measured live end-to-end across 6 sovereign lists (pre-warmed Apify KVS cache) |
| **Runtime Footprint** | Pure-HTTP Node.js (`128–256 MB` RAM) · **0 Playwright** · **0 Puppeteer** · **0 headless Chromium** |
| **Third-Party API Keys** | **0 external API keys** required — direct sovereign feeds (only your free Apify token for `mcp.apify.com`) |
| **Auditability & GDPR** | Opt-in SHA-256 sanctions certificates (`auditCertificate`) · GDPR-redacted BODACC natural-person records |
| **Registry & Discovery** | Official MCP Registry `io.github.oriancy/oriancy-mcp-servers` · Schema `2025-12-11` ([`server.json`](server.json)) |

---

## Quickstart Configuration (Copy-Paste)

Get a free API token in **Apify Console → Settings → API & Integrations** (includes **$5/mo Free tier credits**, no credit card required to test).

### Claude Desktop

**Option A — Native Remote Connector (recommended, zero local Node.js):**
1. Open **Claude Desktop → Settings → Connectors → Add custom connector**.
2. Paste the Streamable HTTP URL:
   ```text
   https://mcp.apify.com/?actors=oriancy/sec-form-d-funding-signals-mcp,oriancy/eu-fr-public-tenders-mcp,oriancy/eu-fr-kyb-compliance-mcp,oriancy/global-eu-sanctions-screening-mcp,oriancy/fr-rge-btp-lead-enricher,oriancy/eu-taric-hs-duty-oracle
   ```
3. Authorize with your Apify account (OAuth or Bearer token).

**Option B — Local `claude_desktop_config.json` via `mcp-remote`:**
```json
{
  "mcpServers": {
    "oriancy-b2b-suite": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://mcp.apify.com/?actors=oriancy/sec-form-d-funding-signals-mcp,oriancy/eu-fr-public-tenders-mcp,oriancy/eu-fr-kyb-compliance-mcp,oriancy/global-eu-sanctions-screening-mcp,oriancy/fr-rge-btp-lead-enricher,oriancy/eu-taric-hs-duty-oracle",
        "--header",
        "Authorization: Bearer YOUR_APIFY_API_TOKEN"
      ]
    }
  }
}
```

### Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "oriancy-b2b-suite": {
      "url": "https://mcp.apify.com/?actors=oriancy/sec-form-d-funding-signals-mcp,oriancy/eu-fr-public-tenders-mcp,oriancy/eu-fr-kyb-compliance-mcp,oriancy/global-eu-sanctions-screening-mcp,oriancy/fr-rge-btp-lead-enricher,oriancy/eu-taric-hs-duty-oracle",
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
      "url": "https://mcp.apify.com/?actors=oriancy/sec-form-d-funding-signals-mcp,oriancy/eu-fr-public-tenders-mcp,oriancy/eu-fr-kyb-compliance-mcp,oriancy/global-eu-sanctions-screening-mcp,oriancy/fr-rge-btp-lead-enricher,oriancy/eu-taric-hs-duty-oracle",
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

### n8n (MCP Client Tool Node + Ready-to-Import Workflows)

In n8n, add an **MCP Client Tool** node connected to an **AI Agent** node with these exact parameters:

```json
{
  "endpointUrl": "https://mcp.apify.com/?actors=oriancy/sec-form-d-funding-signals-mcp,oriancy/eu-fr-public-tenders-mcp,oriancy/eu-fr-kyb-compliance-mcp,oriancy/global-eu-sanctions-screening-mcp,oriancy/fr-rge-btp-lead-enricher,oriancy/eu-taric-hs-duty-oracle",
  "serverTransport": "httpStreamable",
  "authentication": "bearerAuth",
  "include": "all"
}
```

- **Credential**: Create a `Bearer Auth` credential containing your Apify API token.
- **Ready-to-import n8n workflows** in [`examples/`](examples/):
  - [`examples/n8n-sec-form-d-to-slack-clay.json`](examples/n8n-sec-form-d-to-slack-clay.json) — Weekday SEC Form D funding signal pipeline to Clay & Slack.
  - [`examples/n8n-kyb-plus-sanctions-chain.json`](examples/n8n-kyb-plus-sanctions-chain.json) — Automated EU/FR KYB + 6-list sanctions screening chain with SHA-256 audit proofs.

### Windsurf (`~/.codeium/windsurf/mcp_config.json`)

```json
{
  "mcpServers": {
    "oriancy-b2b-suite": {
      "serverUrl": "https://mcp.apify.com/?actors=oriancy/sec-form-d-funding-signals-mcp,oriancy/eu-fr-public-tenders-mcp,oriancy/eu-fr-kyb-compliance-mcp,oriancy/global-eu-sanctions-screening-mcp,oriancy/fr-rge-btp-lead-enricher,oriancy/eu-taric-hs-duty-oracle",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

---

## Real Input / Output JSON Examples

### 1. SEC Form D Funding Signals ([`oriancy/sec-form-d-funding-signals-mcp`](https://apify.com/oriancy/sec-form-d-funding-signals-mcp))

**Input:**
```json
{
  "daysBack": 7,
  "minOfferingAmountUsd": 100000,
  "industryGroup": "Other Technology",
  "excludePooledInvestmentFunds": true,
  "deduplicateAmendments": true,
  "maxResults": 10
}
```

**Output (real dataset item schema):**
```json
{
  "accessionNumber": "0002161512-26-000002",
  "cik": "0002161512",
  "cikNumber": "2161512",
  "fileNumber": "021-604280",
  "formType": "D/A",
  "filingDate": "2026-12-07",
  "schemaVersion": "X0708",
  "issuerName": "Kestrel Defense Systems Inc.",
  "entityType": "Corporation",
  "jurisdictionOfInc": "DELAWARE",
  "yearOfInc": 2026,
  "incorporatedWithinFiveYears": true,
  "issuerCity": "VENTURA",
  "issuerStateOrCountry": "CA",
  "industryGroup": "Other Technology",
  "isPooledInvestmentFund": false,
  "totalOfferingAmountUsd": 120000,
  "totalAmountSoldUsd": 100000,
  "totalRemainingUsd": 20000,
  "percentSold": 83.33,
  "federalExemptions": ["Rule 506(b)"],
  "securitiesOffered": ["Other: Simple Agreement for Future Equity (SAFE)"],
  "dateOfFirstSale": "2026-11-02",
  "totalNumberAlreadyInvested": 4
}
```

### 2. Global & EU Sanctions Screening ([`oriancy/global-eu-sanctions-screening-mcp`](https://apify.com/oriancy/global-eu-sanctions-screening-mcp))

> Measured live end-to-end latency: **`4.35 s`** (pre-warmed Apify KVS cache across all 6 sovereign sanctions feeds — 0 Playwright, 0 external API key).

**Input:**
```json
{
  "entities": [
    { "referenceId": "CHECK-001", "name": "Stellantis Auto SAS", "entityType": "ORGANIZATION", "countryCode": "FR" },
    { "referenceId": "CHECK-002", "name": "Bank Rossiya", "entityType": "ORGANIZATION", "countryCode": "RU" }
  ],
  "generateAuditCertificate": true
}
```

**Output (real dataset item schema):**
```json
{
  "referenceId": "CHECK-002",
  "query": {
    "name": "Bank Rossiya",
    "normalizedName": "bank rossiya",
    "entityType": "ORGANIZATION",
    "countryCode": "RU",
    "birthYear": null,
    "identifierProvided": false
  },
  "riskDecision": "HIT",
  "matchStatus": "EXACT_MATCH",
  "highestScore": 100,
  "matchCount": 4,
  "matchedLists": ["US_OFAC", "EU_FSF", "UK_FCDO", "FR_DGTRESOR"],
  "matches": [
    {
      "list": "US_OFAC",
      "sourceEntityId": "16695",
      "sourceReference": "OFAC-SDN-16695",
      "entityType": "ORGANIZATION",
      "primaryName": "BANK ROSSIYA",
      "matchedName": "BANK ROSSIYA",
      "matchedVia": "EXACT_NAME",
      "score": 100,
      "aliases": ["AKTSIONERNY BANK ROSSIYA"],
      "programs": ["UKRAINE-EO13661"],
      "countries": ["RU"]
    }
  ],
  "sourcePartialError": false,
  "pepCoverage": "EXCLUDED_SOVEREIGN_SANCTIONS_ONLY",
  "auditCertificate": {
    "certificateId": "SAN-9F3A1C4E8B2D",
    "screenedAtUtc": "2026-12-06T16:45:00.000Z",
    "listsRequested": ["US_OFAC", "EU_FSF", "UN_SC", "UK_FCDO", "FR_DGTRESOR", "CH_SECO"],
    "listsChecked": ["US_OFAC", "EU_FSF", "UN_SC", "UK_FCDO", "FR_DGTRESOR", "CH_SECO"]
  }
}
```

### 3. EU & France KYB Compliance ([`oriancy/eu-fr-kyb-compliance-mcp`](https://apify.com/oriancy/eu-fr-kyb-compliance-mcp))

**Input:**
```json
{
  "queries": [
    { "siren": "542065479", "countryCode": "FR" },
    { "vatNumber": "IE6388047V" }
  ],
  "includeBodaccRisk": true,
  "includeViesVat": true,
  "includeLei": true,
  "redactPersonalData": true
}
```

**Output (real dataset item schema):**
```json
{
  "queryInput": { "siren": "542065479", "countryCode": "FR" },
  "resolved": true,
  "complianceDecision": "PASS",
  "kybRiskScore": 0,
  "riskReasons": [],
  "identity": {
    "legalName": "STELLANTIS AUTO SAS",
    "countryCode": "FR",
    "registrationId": "542065479",
    "headquartersSiret": "54206547900988",
    "lei": "969500HXH031HJIFGL63",
    "leiStatus": "ISSUED",
    "status": "ACTIVE",
    "legalFormCode": "5710",
    "nafCode": "29.10Z",
    "incorporationDate": "1954-01-01",
    "address": "2 BOULEVARD DE L EUROPE 78300 POISSY"
  },
  "vatCompliance": {
    "vatNumber": "FR82542065479",
    "countryCode": "FR",
    "syntaxValid": true,
    "viesStatus": "VERIFIED",
    "viesValid": true,
    "viesName": "SAS STELLANTIS AUTO SAS",
    "viesCheckedAt": "2026-12-06T12:00:00Z"
  },
  "bodaccRisk": {
    "checked": true,
    "redactedPersonalData": true,
    "activeInsolvencyProcedure": false,
    "hasHistoricalInsolvency": false,
    "hasRadiationNotice": false,
    "totalNoticesFound": 250,
    "legalEntityNoticesAnalyzed": 25
  }
}
```

### 4. EU & France Public Tenders ([`oriancy/eu-fr-public-tenders-mcp`](https://apify.com/oriancy/eu-fr-public-tenders-mcp))

**Input:**
```json
{
  "cpvCodes": ["72", "48"],
  "countries": ["FR"],
  "sources": ["BOAMP", "TED"]
}
```

**Output (real dataset item schema):**
```json
{
  "tenderId": "ted:831848-2026",
  "sources": ["TED", "BOAMP"],
  "deduplicatedFromCount": 2,
  "dedupMatchStrategy": "CONTRACT_FOLDER_ID",
  "title": "Prestations d'infogérance cloud souverain et cybersécurité",
  "buyerName": "INRAE Centre PACA",
  "country": "FR",
  "cpvCodes": ["48730000", "72000000", "72250000"],
  "estimatedValueEur": 450000,
  "currency": "EUR",
  "publicationDate": "2026-12-01",
  "deadlineIso": "2027-01-15T11:00:00.000Z",
  "daysRemaining": 40,
  "procedureType": "Appel d'offres ouvert",
  "primaryUrl": "https://ted.europa.eu/en/notice/-/detail/831848-2026",
  "portalUrls": {
    "ted": "https://ted.europa.eu/en/notice/-/detail/831848-2026",
    "boamp": "https://www.boamp.fr/pages/avis/?q=idweb:26-117400"
  },
  "cpvMatchScore": 90,
  "sourcesAttribution": [
    "TED Europa API v3 / Publications Office of the EU (2011/833/EU, CC BY 4.0)",
    "BOAMP / DILA France (Licence Ouverte 2.0)"
  ],
  "fetchedAt": "2026-12-06T12:05:00.000Z"
}
```

### 5. France RGE BTP Lead Enricher ([`oriancy/fr-rge-btp-lead-enricher`](https://apify.com/oriancy/fr-rge-btp-lead-enricher))

**Input:**
```json
{
  "domaine": "solaire",
  "departement": "34",
  "expiringWithinDays": 90,
  "maxResults": 25,
  "excludeCommercialOpposition": true
}
```

**Output (real dataset item schema):**
```json
{
  "siret": "51748820100024",
  "siren": "517488201",
  "companyName": "LE SOLAIRE",
  "postalCode": "34290",
  "city": "MONTBLANC",
  "email": "anais@le-solaire.fr",
  "phone": "04 67 93 81 82",
  "rgeDomainsSummary": "Panneaux solaires photovoltaïques",
  "rgeQualificationCount": 2,
  "nearestRgeExpiryDate": "2026-12-29",
  "rgeExpiringSoon": true,
  "legalStatus": "A",
  "primaryDirector": "ANAIS DUCROQ",
  "latestRevenueEur": 396065,
  "financialsStatus": "AVAILABLE",
  "bodaccCollectiveAlert": false,
  "commercialOptOut": false,
  "leadScore": 88
}
```

### 6. EU TARIC HS Duty & Landed Cost Oracle ([`oriancy/eu-taric-hs-duty-oracle`](https://apify.com/oriancy/eu-taric-hs-duty-oracle))

**Input:**
```json
{
  "destinationCountry": "FR",
  "applyEuJuly2026Fee": true,
  "shippingCostEur": 12,
  "items": [
    { "hsCode": "6109100010", "originCountry": "CN", "customsValueEur": 54, "quantity": 3 },
    { "hsCode": "8517130000", "originCountry": "CN", "customsValueEur": 45, "quantity": 1 }
  ]
}
```

**Output (real dataset item schema):**
```json
{
  "lineIndex": 0,
  "hsCodeInput": "6109100010",
  "hsCodeResolved": "6109100010",
  "hsSubheading6": "610910",
  "originCountry": "CN",
  "destinationCountry": "FR",
  "quantity": 3,
  "customsRegime": "EU_JULY_2026_FLAT_3EUR",
  "intrinsicValueEur": 54,
  "allocatedShippingEur": 6.55,
  "cifValueEur": 60.55,
  "eu3EurFlatDutyApplied": true,
  "eu3EurFlatDutyEur": 3,
  "customsDutyEur": 3,
  "destinationVatRatePct": 20,
  "vatSource": "TEDB_LIVE",
  "vatBaseEur": 63.55,
  "importVatEur": 12.71,
  "totalLandedCostEur": 76.26,
  "parcelSummary": {
    "totalIntrinsicValueEur": 99,
    "distinctHsOriginLines": 2,
    "totalCustomsDutyEur": 6,
    "totalImportVatEur": 23.4,
    "totalLandedCostEur": 140.4
  },
  "tariffSource": "HMG_XI_EU_TARIC"
}
```

---

## Official MCP Registry Manifests

This repository publishes schema-validated manifests (`2025-12-11`) to [`registry.modelcontextprotocol.io`](https://registry.modelcontextprotocol.io):

- **Official MCP Registry ID**: `io.github.oriancy/oriancy-mcp-servers`
- **Root suite manifest**: [`server.json`](server.json)
- **Per-server manifests**: [`manifests/`](manifests/)

Validate locally with [`mcp-publisher`](https://github.com/modelcontextprotocol/registry):

```bash
mcp-publisher validate
```

---

## Links & Support

- **Apify Store Profile**: [https://apify.com/oriancy](https://apify.com/oriancy)
  - [SEC Form D Funding Signals MCP](https://apify.com/oriancy/sec-form-d-funding-signals-mcp)
  - [Global & EU Sanctions Screening MCP](https://apify.com/oriancy/global-eu-sanctions-screening-mcp)
  - [EU & France KYB Compliance MCP](https://apify.com/oriancy/eu-fr-kyb-compliance-mcp)
  - [EU & France Public Tenders MCP](https://apify.com/oriancy/eu-fr-public-tenders-mcp)
  - [France RGE BTP Lead Enricher MCP](https://apify.com/oriancy/fr-rge-btp-lead-enricher)
  - [EU TARIC HS Duty & Landed Cost Oracle MCP](https://apify.com/oriancy/eu-taric-hs-duty-oracle)
- **Studio**: [https://oriancy.com](https://oriancy.com)
- **Self-Hosted n8n Production Starter (MIT)**: [oriancy/n8n-production-starter](https://github.com/oriancy/n8n-production-starter)
- **Support**: [support@oriancy.com](mailto:support@oriancy.com)
- **License**: [MIT](LICENSE)
