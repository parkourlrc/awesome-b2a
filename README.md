# Awesome B2A

**English** | [简体中文](README.zh-CN.md)

A curated list of resources on business-to-agent (B2A) commerce: how companies make product data, checkout, payments, identity, and support usable by AI agents acting for customers.

B2A here means **business-to-agent**. It describes the business side of agentic commerce. A person or a company sets the budget and constraints; an AI agent searches, compares, and completes the purchase. The seller's direct counterpart is software, not a browser session.

Inclusion criteria: links must resolve, and each entry must document a B2A mechanism, a protocol, a merchant integration, or measured adoption. Vendor documentation is allowed when it describes a real product or specification. Pure SEO posts are excluded.

Last checked: December 2026.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0--1.0-lightgrey.svg)](#license)

## Contents

- [Promotion](#promotion)
- [What B2A means](#what-b2a-means)
- [How it differs from B2C and B2B](#how-it-differs-from-b2c-and-b2b)
- [The B2A stack](#the-b2a-stack)
- [Protocols and standards](#protocols-and-standards)
- [Platforms and merchant tooling](#platforms-and-merchant-tooling)
- [Catalog and agent interfaces](#catalog-and-agent-interfaces)
- [Payments, identity, and trust](#payments-identity-and-trust)
- [Data and market signals](#data-and-market-signals)
- [Chinese-language explainers](#chinese-language-explainers)
- [Tools and SDKs](#tools-and-sdks)
- [Contributing](#contributing)
- [License](#license)

## Promotion

> Promotional content. It does not affect the list's inclusion criteria.

[bestapi.fugue.pro](https://bestapi.fugue.pro) is an AI API relay. The operator advertises it as stable, secure, and low-cost, with a unified endpoint for common models and usage-based billing.

Third-party service. Check availability, key handling, and billing terms before use.

## What B2A means

B2A (business-to-agent) is a sales model in which the buyer is an AI agent acting for a person or a company. The person sets the task and the limits: budget, delivery window, brands, return terms, and other constraints. The agent queries catalogs, compares offers, and places the order. The business still sells to a person, but its direct counterpart is a machine customer.

The model is not limited to retail. It also covers travel booking, corporate procurement, SaaS subscriptions, and pay-per-call APIs. The common thread is an agent authorized to compare options and commit a transaction on someone else's behalf.

Stripe separates agentic commerce into three paths: **B2A** (sell through third-party AI surfaces such as ChatGPT or Perplexity), **A2C** (run a branded agent on your own site or app), and **A2A** (let autonomous purchasing agents transact with each other, for example recurring replenishment). This list focuses on B2A.

## How it differs from B2C and B2B

| | B2C | B2B | B2A |
| --- | --- | --- | --- |
| Who chooses | A person | A company's buying group | An AI agent acting for a person or company |
| What drives the choice | Brand, reviews, convenience, emotion | Price, contract, supplier reliability | Total price, availability, delivery time, return terms, verifiable reviews |
| Main touchpoint | Website, app, advertising | Account manager, tender, supplier portal | Feed, API, agent protocol |
| How loyalty works | Habit, membership | Contract | The rules the user gives the agent |
| What kills the deal | A poor checkout | Opaque terms | Missing data, a CAPTCHA, an unstable API |

## The B2A stack

| Layer | What it does | Current examples |
| --- | --- | --- |
| Product discovery | Publish complete, current product data in machine-readable form | Shopify Catalog, Google Merchant Center, Schema.org Product, llms.txt |
| Agent interface | Let an agent search, select, and act inside the business | MCP, A2A, WebMCP |
| Checkout | Create a cart, quote tax and shipping, and complete an order without a human clicking through pages | ACP, UCP |
| Payment | Move funds with proof of user intent and controlled credentials | AP2, Visa TAP, Mastercard Agent Pay, x402 |
| Post-purchase | Answer order, return, and support questions in the same session | Order APIs, returns APIs, brand knowledge bases |

## Protocols and standards

- [Agentic Commerce Protocol (ACP)](https://www.agenticcommerce.dev/) — OpenAI and Stripe's open checkout standard, Apache-2.0. It defines checkout sessions, feeds, delegated payment, and order webhooks; the merchant remains merchant of record. OpenAI is the first platform to implement it.
- [Universal Commerce Protocol (UCP)](https://ucp.dev/) — Google's cross-platform standard for discovery, checkout, and post-purchase. Co-developed with Shopify, Etsy, Wayfair, Target, and Walmart; compatible with A2A, AP2, and MCP.
- [Agent Payments Protocol (AP2)](https://ap2-protocol.org/) — Payment-agnostic protocol built on intent, cart, and payment mandates. It supports cards, bank transfers, and stablecoins; v0.2 added human-not-present flows. Standardization moved to the FIDO Alliance.
- [Visa Trusted Agent Protocol (TAP)](https://developer.visa.com/capabilities/trusted-agent-protocol) — Cryptographic agent recognition built on HTTP Message Signatures (RFC 9421). It lets merchants distinguish a trusted commerce agent from a bot, and pass verified consumer and payment data.
- [Mastercard Agent Pay](https://www.mastercard.com/content/mccom/us/en/news-and-trends/press/2025/april/mastercard-unveils-agent-pay-pioneering-agentic-payments-technology-to-power-commerce-in-the-age-of-ai.html) — Agentic tokens, agent registration, and consumer-set spending rules. It covers card, account, and stablecoin rails, and added machine-to-machine payments in June 2026.
- [Agent2Agent (A2A)](https://a2a-protocol.org/) — Agent-to-agent task delegation and coordination. Originally developed by Google and now hosted by the Linux Foundation; it is not a checkout protocol.
- [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) — Agent-to-tool interface over JSON-RPC. It is the common way to expose catalog search, cart, checkout, and order-history tools to an agent.
- [x402](https://www.x402.org/) — HTTP 402-based payment protocol for machine-to-machine payments. Coinbase-originated and now under the Linux Foundation; strongest fit for API calls, data access, and pay-per-use services rather than physical retail.
- [WebMCP](https://webmachinelearning.github.io/webmcp/) — Draft browser API that lets a site expose JavaScript tools to an agent inside the user's session. It is a W3C Web Machine Learning Community Group draft, not a standard.
- [llms.txt](https://llmstxt.org/) — A small text file at `/llms.txt` that gives language models a curated map of a site's most useful pages. It helps discovery; it does not replace structured product data or a checkout protocol.

## Platforms and merchant tooling

- [OpenAI: Buy it in ChatGPT](https://openai.com/index/buy-it-in-chatgpt/) — Instant Checkout inside ChatGPT, powered by ACP. It launched in the US in September 2025 with single-item purchases; merchants keep payment, fulfillment, and customer relationships.
- [Google: Business Agent and UCP checkout](https://blog.google/products/ads-commerce/agentic-commerce-ai-tools-protocol-retailers-platforms/) — A branded agent in Search that answers product questions, plus UCP checkout in AI Mode and Gemini. The first checkout rollout was limited to eligible US retailers and used Google Pay.
- [Shopify: Agentic storefronts](https://help.shopify.com/en/manual/online-sales-channels/agentic-storefronts) — Shopify Catalog and agentic checkout across ChatGPT, Google AI Mode and Gemini, Microsoft Copilot, and Meta. The feature is on by default for eligible stores; merchants keep the customer relationship.
- [Amazon: Buy for Me](https://www.aboutamazon.com/news/retail/amazon-shopping-app-buy-for-me-brands) — Amazon buys from a third-party brand's site on the customer's behalf, passing encrypted name, address, and payment details. The brand remains the seller and handles delivery, returns, and support.
- [Perplexity: Shop like a Pro](https://www.perplexity.ai/hub/blog/shop-like-a-pro) — Buy with Pro lets US Pro subscribers check out inside Perplexity. The merchant program lets retailers submit product data and integrate checkout.
- [Microsoft: Copilot Checkout](https://www.about.ads.microsoft.com/en/blog/post/january-2026/conversations-that-convert-copilot-checkout-and-brand-agents) — Checkout inside Copilot with PayPal, Shopify, and Stripe. The merchant stays merchant of record and keeps transaction, customer, and fulfillment data.
- [PayPal: Agent Ready](https://developer.paypal.com/agent-ready/overview/) — One integration for ACP and UCP across ChatGPT, Google AI Mode, and Gemini. It supports delegated payment tokens and Google Pay credentials without building a separate integration for each platform.

## Catalog and agent interfaces

- [Schema.org Product](https://schema.org/Product) — Base vocabulary for product, offer, price, availability, and reviews. It is the common fallback when a platform has no dedicated commerce feed.
- [Google merchant listing structured data](https://developers.google.com/search/docs/appearance/structured-data/merchant-listing) — Required and recommended `Product` and `Offer` fields for merchant listings, including price, availability, shipping, and returns.
- [Shopify: Agentic commerce developer docs](https://shopify.dev/docs/agents) — Shop MCP for product search, cart, checkout, and order history; UCP direct integration for platforms that manage buyer identity themselves.
- [OpenAI: Commerce docs](https://developers.openai.com/commerce) — ACP merchant documentation: product feed, checkout sessions, order webhooks, and payment delegation.
- [Stripe: Agentic Commerce docs](https://docs.stripe.com/agentic-commerce) — Shared Payment Tokens, Order Intents API, and agent-ready checkout. Works with ACP and UCP and with any compatible payment service provider.
- [Brand Design Ltd.: bd-commerce/1](https://branddesign.host/commerce/v1/manifest) — Direct REST interface for agent orders and payments, with a public manifest and an OpenAPI 3.0 description. Agents register themselves and sign every request with HMAC-SHA256; orders and payments require a robot verified against its maker's domain, and a DNS TXT record on the agent's own domain can set the owner's spending limit.

## Payments, identity, and trust

- [Visa: Agentic Payments report (PDF)](https://www.visa.com/vcom-assets/content/dam/visa/reimagine-visa/thought-leadership/documents/agentic-payments-report.pdf) — Compares ACP, UCP, AP2, TAP, x402, and MPP; covers transaction volumes, merchant and PSP roles, and the gaps between discovery and checkout.
- [Mastercard: Agent Pay for Machines](https://www.mastercard.com/by/ru/news-and-trends/press/2026/june/mastercard-launches-agent-pay-for-machines.html) — Machine-to-machine payments with verifiable intent, organization-set spend permissions, and settlement across cards, accounts, and stablecoins. More than 30 partners were named at launch.
- [Stripe: Shared Payment Tokens](https://docs.stripe.com/agentic-commerce/concepts/shared-payment-tokens) — A delegated payment credential that lets an agent complete a purchase without exposing the underlying card number to the agent.

## Data and market signals

- [Adobe: US Cyber Monday 2026](https://news.adobe.com/news/2026/12/us-cyber-monday-hits-record) — Adobe Analytics measured a 91% year-over-year increase in AI traffic to US retail sites, 72% better conversion from AI traffic, and 103% more revenue per visit.
- [Salesforce: Cyber Week 2026 results](https://www.salesforce.com/news/press-releases/2026/12/03/cyber-week-results-2026/) — Vendor-reported data: AI and agents influenced $77.5 billion of $352.4 billion in global online sales; one in five shoppers started with AI; non-human traffic was nearly one-third of brand site visits.
- [HUMAN Security: State of Agentic Traffic, October 2026](https://www.humansecurity.com/learn/blog/october-2026-agentic-traffic/) — Telemetry from HUMAN's network: agentic traffic grew about 8x from August to October; 85% of requests hit product and search pages, while checkout volume grew 117% month over month.

## Chinese-language explainers

- [腾讯新闻：B2A 时代会来吗](http://news.qq.com/rain/a/20261209A054XX00) — Chinese analysis of Adobe's 2026 data, agent recommendation overlap, and the gap between price and trust in agent-mediated shopping.
- [36Kr：B2A 的崛起](https://36kr.com/p/4066736981316486) — Chinese translation of a16z's B2A thesis, with Shopify, Human Security, Supabase, Vercel, and Stripe adoption numbers.
- [AWS 中国：什么是智能体商务](https://aws.amazon.com/cn/what-is/agentic-commerce/) — Plain-language Chinese guide to agentic commerce, B2A, and the infrastructure behind agent-initiated transactions.
- [新浪财经：赛富时预测 2026 网络星期](http://finance.sina.cn/2026-11-12/detail-iniyntuz3784587.d.html) — Chinese summary of Salesforce's Cyber Week forecast and the share of sales influenced by AI and agents.

## Tools and SDKs

- [agentic-commerce-protocol/agentic-commerce-protocol](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol) — ACP specification, schema, and reference implementation.
- [Universal-Commerce-Protocol/ucp](https://github.com/Universal-Commerce-Protocol/ucp) — UCP specification, SDKs, and reference implementations.
- [google-agentic-commerce/AP2](https://github.com/google-agentic-commerce/AP2) — AP2 specification, samples, and SDK.
- [coinbase/x402](https://github.com/coinbase/x402) — x402 TypeScript and Python SDKs, facilitator, and examples.
- [paypal/agent-toolkit](https://github.com/paypal/agent-toolkit) — Tools for creating orders, subscriptions, and invoices, and for product discovery.
- [Shopify: WebMCP tools](https://shopify.dev/docs/api/web-mcp) — WebMCP tools that Shopify exposes on Liquid and Hydrogen storefronts for catalog search, cart, checkout, and navigation.

## Contributing

Pull requests are welcome. Add one link per pull request, state what it proves or documents, and note whether the source is official, vendor-published, or third-party. Dead links are removed periodically.

## License

This list is released under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/). Copyrights for quoted articles, images, and trademarks remain with their owners. This list is community-maintained and not affiliated with any vendor.
