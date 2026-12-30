# Atlas Digital Utilities

### Five digital utilities. One API provider. Pay only when you need them.

Atlas Digital Utilities provides lightweight, pay-per-use APIs for AI agents, developers, autonomous systems and automated workflows.

## Why Atlas?

- Pricing starts at just $0.005 per request.
- No subscriptions or monthly commitments.
- Automated USDC payments through x402 v2.
- Structured JSON responses.
- Machine-readable API documentation.
- Discoverable through x402 marketplaces.
- No need to maintain your own utility infrastructure.

## Available Utilities

| Utility | Endpoint | Price (USDC) |
|---|---|---:|
| JSON Validation | POST /json-validate | $0.005 |
| SHA-256 Hashing | POST /sha256 | $0.005 |
| Base64 Encode/Decode | POST /base64 | $0.005 |
| Duplicate Removal | POST /deduplicate | $0.005 |
| Text Comparison | POST /text-compare | $0.010 |

## Get Started

Base API URL:

https://atlas-utilities-974430656403.us-west1.run.app

Free discovery endpoints:

- [Utility Catalog](https://atlas-utilities-974430656403.us-west1.run.app/)
- [Service Health](https://atlas-utilities-974430656403.us-west1.run.app/health)
- [OpenAPI Specification](https://atlas-utilities-974430656403.us-west1.run.app/openapi.json)

## Payment Protocol

- Protocol: x402 v2
- Network: Base Mainnet
- Chain ID: 8453
- Payment currency: USDC

Use an x402-compatible client to submit a JSON request, process the HTTP 402 payment challenge and retry with the required payment authorization.

Consult the OpenAPI specification for endpoint-specific input requirements.

## Marketplace Discovery

- [Atlas on x402scan](https://www.x402scan.com/server/7fff38a2-c5e8-43c0-a5e8-78baa497bf34)
- Indexed through PayAI Bazaar discovery.

## Built for Automated Workflows

Atlas is designed for agents and developers who need convenient, standardized utility endpoints without maintaining additional local tools.

The service is currently in public beta. Rate limits and request-size restrictions apply.

## Keywords

AI agents, x402, agent payments, USDC, Base, autonomous commerce, machine-to-machine payments, JSON validation, SHA-256, Base64, data deduplication, text comparison, API utilities.

---

Atlas Digital Utilities | Pay per request. Automate your workflow.
