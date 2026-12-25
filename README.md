# XSI-Ai payable product pages

Public site: https://xsi-ai.com · Machine-readable index for AI agents: https://xsi-hq.github.io/xsi-ai-product-pages/llms.txt

These are live product pages on https://xsi-ai.com. Each page shows one XSI-Ai product, its per-call price, and how to get the quote before paying.

New calls on these pages are paid with x402, in USDC on Base. https://xsi-ai.com/agents says there is no card checkout on the site. The live HTTP 402 quote is the authoritative price.

## Product pages

- [Company Verify FR/EU + Sanctions](https://xsi-ai.com/catalogue/company-verify-fr-eu) — $0.006 per call, USDC on Base, x402
- [Invoice-to-Pay Dossier — Invoice Fraud Check (EU)](https://xsi-ai.com/catalogue/invoice-to-pay-dossier-eu) — $0.090 per call, USDC on Base, x402
- [Product Feed Validator](https://xsi-ai.com/catalogue/product-feed-validator) — $0.029 per call, USDC on Base, x402
- [Supplier Payment Screen (EU)](https://xsi-ai.com/catalogue/supplier-payment-screen-eu) — $0.009 per call, USDC on Base, x402
- [Supplier Payment Preflight](https://xsi-ai.com/catalogue/supplier-payment-preflight) — $0.006 per call, USDC on Base, x402
- [Agent Readiness Audit](https://xsi-ai.com/catalogue/agent-readiness-audit) — $0.006 per call, USDC on Base, x402
- [UBL/CII E-Invoice Pre-Check](https://xsi-ai.com/catalogue/einvoice-diagnostic) — $0.009 per call, USDC on Base, x402

## Catalogue and payment

- Catalogue: https://xsi-ai.com/catalogue
- How to pay with x402: https://xsi-ai.com/agents#no-wallet
- x402 overview: https://xsi-ai.com/x402
- Remote MCP endpoint: https://api.xsi-ai.com/mcp

## Pay on Apify without a Base USDC wallet

The product pages above are paid with x402, in USDC on Base, and https://xsi-ai.com has no card checkout. A buyer without a Base USDC wallet can use the 22 paid XSI-Ai Apify Actors instead: the buyer uses their own Apify account and pays on Apify.

- Public catalog of the 22 paid Apify Actors: https://xsi-hq.github.io/paid-apify-catalog/
- Apify Store profile: https://apify.com/xsi
- Browser runner (uses buyer's own Apify token): https://xsi-hq.github.io/paid-apify-runner/
- Local stdio MCP server: https://github.com/xsi-hq/paid-apify-mcp
- CLI tool: https://github.com/xsi-hq/paid-apify-cli

### Live public Apify examples (output proof before paying)

- [PDF to Markdown (arXiv PDF example)](https://apify.com/xsi/pdf-to-markdown/examples/pdf-to-markdown-arxiv)
- [Sitemap URL Extractor (Apify docs example)](https://apify.com/xsi/sitemap-url-extractor/examples/sitemap-url-extractor-apify-docs)
- [Tech Stack Detector (wordpress.org example)](https://apify.com/xsi/tech-stack-detector/examples/tech-stack-detector-wordpress)
- [Domain RDAP Checker (example.com example)](https://apify.com/xsi/domain-rdap-checker/examples/domain-rdap-checker-example-com)
- [SaaS Pricing Page Extractor (Harvest pricing example)](https://apify.com/xsi/saas-pricing-page-extractor/examples/saas-pricing-page-extractor-harvest)
- [Website Brand Kit (stripe.com example)](https://apify.com/xsi/website-brand-kit/examples/website-brand-kit-stripe)

### 22 active paid Apify Actors (standard pay-per-event USD prices)

- [agent-readiness-audit](https://apify.com/xsi/agent-readiness-audit) — $0.004 / website audited
- [agent-skills-discovery](https://apify.com/xsi/agent-skills-discovery) — $0.001 / agent skills discovery report
- [agent-tool-schema-linter](https://apify.com/xsi/agent-tool-schema-linter) — $0.02 / tool schema report
- [agents-md-validator](https://apify.com/xsi/agents-md-validator) — $0.001 / agents.md validator report
- [ats-jobs-api](https://apify.com/xsi/ats-jobs-api) — $0.0025 / job posting returned
- [c2pa-ai-disclosure-validator](https://apify.com/xsi/c2pa-ai-disclosure-validator) — $0.02 / disclosure signal report
- [domain-rdap-checker](https://apify.com/xsi/domain-rdap-checker) — $0.0004 / domain checked
- [erc8004-agent-registration-validator](https://apify.com/xsi/erc8004-agent-registration-validator) — $0.001 / erc-8004 agent registration validator report
- [federal-register-ecfr-for-agents](https://apify.com/xsi/federal-register-ecfr-for-agents) — $0.0014 / record returned
- [mcp-remote-conformance-interop-qa](https://apify.com/xsi/mcp-remote-conformance-interop-qa) — $0.25 / conformance/interop report
- [mcp-server-card-validator](https://apify.com/xsi/mcp-server-card-validator) — $0.001 / mcp server card validator report
- [mcp-tool-change-monitor](https://apify.com/xsi/mcp-tool-change-monitor) — $0.001 / mcp server checked
- [oauth-protected-resource-validator](https://apify.com/xsi/oauth-protected-resource-validator) — $0.001 / oauth protected resource validator for mcp (rfc 9728) report
- [official-company-registries](https://apify.com/xsi/official-company-registries) — $0.0035 / company record returned
- [openapi-spec-finder-diff](https://apify.com/xsi/openapi-spec-finder-diff) — $0.003 / openapi spec found and processed
- [pdf-to-markdown](https://apify.com/xsi/pdf-to-markdown) — $0.002 / pdf converted
- [saas-pricing-page-extractor](https://apify.com/xsi/saas-pricing-page-extractor) — $0.005 / pricing page extracted
- [sitemap-url-extractor](https://apify.com/xsi/sitemap-url-extractor) — $0.0002 / url returned
- [tech-stack-detector](https://apify.com/xsi/tech-stack-detector) — $0.0012 / website analysed
- [web-bot-auth-identity-monitor](https://apify.com/xsi/web-bot-auth-identity-monitor) — $0.03 / agent domain checked
- [website-brand-kit](https://apify.com/xsi/website-brand-kit) — $0.001 / brand kit extracted
- [x402-payment-requirements-verifier](https://apify.com/xsi/x402-payment-requirements-verifier) — $0.02 / x402 requirements report

Prices read live on https://xsi-ai.com product pages and the Apify Store API on 25 December 2026.
