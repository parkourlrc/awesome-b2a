# Awesome B2A

[English](README.md) | **简体中文**

B2A（business-to-agent）相关资源合集，关注企业如何把商品数据、结账、支付、身份和售后能力开放给代表用户行事的 AI Agent。

这里的 B2A 指 **business-to-agent**。它描述智能体商务里的企业侧：人设定预算和限制，Agent 负责搜索、比价和下单。商家直接打交道的是软件，而不是一次浏览器会话。

收录标准：链接可访问；每条资源必须对应一个可验证的机制、协议、商家接入方式或采用数据。厂商文档可以收录，前提是它描述真实产品或规范；纯 SEO 文章不收。

最后核对：2026 年 12 月。

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0--1.0-lightgrey.svg)](#许可证)

## 目录

- [推广](#推广)
- [B2A 是什么](#b2a-是什么)
- [和 B2C、B2B 的区别](#和-b2c-b2b-的区别)
- [B2A 的技术栈](#b2a-的技术栈)
- [协议与标准](#协议与标准)
- [平台与商家工具](#平台与商家工具)
- [商品目录与 Agent 接口](#商品目录与-agent-接口)
- [支付、身份与风控](#支付-身份与风控)
- [数据与市场信号](#数据与市场信号)
- [中文资料](#中文资料)
- [工具与 SDK](#工具与-sdk)
- [参与贡献](#参与贡献)
- [许可证](#许可证)

## 推广

> 本段为推广内容，不影响清单的收录标准。

[bestapi.fugue.pro](https://bestapi.fugue.pro) 是一个 AI API 中转站，服务方主打稳定、安全和低价，提供主流模型的统一接口，按量计费。

第三方服务，使用前请自行确认可用性、密钥处理方式和计费规则。

## B2A 是什么

B2A 是一种销售模式：买方是代表个人或企业行事的 AI Agent。人给出任务和边界——预算、配送时间、品牌范围、退货条件等；Agent 查询商品目录、比较报价并下单。商家仍然把东西卖给一个人，但直接对接的是一台“机器客户”。

这套模式不只用于零售，也覆盖差旅预订、企业采购、SaaS 订阅和按次调用 API。共同点是：Agent 获得授权，可以比较选项并代表某人完成交易。

Stripe 把智能体商务分成三条路径：**B2A**（接入 ChatGPT、Perplexity 等第三方 AI 渠道）、**A2C**（在自家网站或 App 里运行品牌 Agent）、**A2A**（让自动采购 Agent 之间直接交易，比如周期性补货）。本清单聚焦 B2A。

## 和 B2C、B2B 的区别

| | B2C | B2B | B2A |
| --- | --- | --- | --- |
| 谁做选择 | 个人 | 企业采购组 | 代表个人或企业的 AI Agent |
| 决策依据 | 品牌、评价、便利、情绪 | 价格、合同、供应商可靠性 | 总价、库存、配送时效、退货条款、可验证评价 |
| 主要触点 | 网站、App、广告 | 客户经理、招投标、供应商门户 | Feed、API、Agent 协议 |
| 忠诚度怎么体现 | 习惯、会员 | 合同 | 用户给 Agent 的规则 |
| 交易为什么会失败 | 结账体验差 | 条款不透明 | 数据缺失、验证码、API 不稳定 |

## B2A 的技术栈

| 层 | 作用 | 当前例子 |
| --- | --- | --- |
| 商品发现 | 用机器可读格式发布完整、实时的商品数据 | Shopify Catalog、Google Merchant Center、Schema.org Product、llms.txt |
| Agent 接口 | 让 Agent 在商家内部搜索、选择并执行动作 | MCP、A2A、WebMCP |
| 结账 | 不靠人点页面，创建购物车、计算税费和运费并完成订单 | ACP、UCP |
| 支付 | 在可验证用户意图和受控凭证下完成资金转移 | AP2、Visa TAP、Mastercard Agent Pay、x402 |
| 售后 | 在同一会话里回答订单、退货和客服问题 | 订单 API、退货 API、品牌知识库 |

## 协议与标准

- [Agentic Commerce Protocol（ACP）](https://www.agenticcommerce.dev/) — OpenAI 与 Stripe 发起的开放结账标准，Apache-2.0。定义结账会话、商品 Feed、委托支付和订单 Webhook；商家仍是 merchant of record。OpenAI 是第一个实现平台。
- [Universal Commerce Protocol（UCP）](https://ucp.dev/) — Google 发起的跨平台标准，覆盖发现、结账和售后。与 Shopify、Etsy、Wayfair、Target、Walmart 共同开发，兼容 A2A、AP2、MCP。
- [Agent Payments Protocol（AP2）](https://ap2-protocol.org/) — 与支付方式无关，基于 intent、cart、payment 三类 mandate。支持银行卡、银行转账和稳定币；v0.2 增加 human-not-present 流程。标准化工作转入 FIDO Alliance。
- [Visa Trusted Agent Protocol（TAP）](https://developer.visa.com/capabilities/trusted-agent-protocol) — 基于 HTTP Message Signatures（RFC 9421）的密码学 Agent 识别。让商家区分可信商务 Agent 和普通机器人，并传递经过验证的消费者与支付数据。
- [Mastercard Agent Pay](https://www.mastercard.com/content/mccom/us/en/news-and-trends/press/2025/april/mastercard-unveils-agent-pay-pioneering-agentic-payments-technology-to-power-commerce-in-the-age-of-ai.html) — Agentic token、Agent 注册和用户设定的消费规则。覆盖卡、账户和稳定币通道；2026 年 6 月增加机器对机器支付。
- [Agent2Agent（A2A）](https://a2a-protocol.org/) — Agent 之间的任务委派与协作。最初由 Google 开发，现由 Linux Foundation 托管；它不是结账协议。
- [Model Context Protocol（MCP）](https://modelcontextprotocol.io/) — 基于 JSON-RPC 的 Agent 到工具接口。把商品搜索、购物车、结账和订单查询暴露给 Agent 的常见方式。
- [x402](https://www.x402.org/) — 基于 HTTP 402 的机器对机器支付协议。由 Coinbase 发起，现归 Linux Foundation；更适合 API 调用、数据访问和按次付费服务，不是实物零售的主力方案。
- [WebMCP](https://webmachinelearning.github.io/webmcp/) — 浏览器草案 API，让网站在用户会话内把 JavaScript 工具暴露给 Agent。它是 W3C Web Machine Learning Community Group 的草案，不是正式标准。
- [llms.txt](https://llmstxt.org/) — 放在 `/llms.txt` 的小文本文件，给语言模型一份站点核心页面地图。它帮助发现，不替代结构化商品数据或结账协议。

## 平台与商家工具

- [OpenAI：Buy it in ChatGPT](https://openai.com/index/buy-it-in-chatgpt/) — ChatGPT 内的 Instant Checkout，由 ACP 支撑。2025 年 9 月在美国上线，先支持单件商品；商家保留支付、履约和客户关系。
- [Google：Business Agent 与 UCP 结账](https://blog.google/products/ads-commerce/agentic-commerce-ai-tools-protocol-retailers-platforms/) — Search 里的品牌 Business Agent，回答商品问题；AI Mode 和 Gemini 内支持 UCP 结账。首批结账只对符合条件的美国商家开放，使用 Google Pay。
- [Shopify：Agentic storefronts](https://help.shopify.com/en/manual/online-sales-channels/agentic-storefronts) — 通过 Shopify Catalog 和 agentic checkout 接入 ChatGPT、Google AI Mode 与 Gemini、Microsoft Copilot 和 Meta。符合条件的商店默认开启；商家保留客户关系。
- [Amazon：Buy for Me](https://www.aboutamazon.com/news/retail/amazon-shopping-app-buy-for-me-brands) — Amazon 代表客户到第三方品牌站下单，传递加密后的姓名、地址和支付信息。品牌仍是卖家，负责配送、退货和客服。
- [Perplexity：Shop like a Pro](https://www.perplexity.ai/hub/blog/shop-like-a-pro) — Buy with Pro 让美国 Pro 用户在 Perplexity 内结账。Merchant Program 让零售商提交商品数据并接入结账。
- [Microsoft：Copilot Checkout](https://www.about.ads.microsoft.com/en/blog/post/january-2026/conversations-that-convert-copilot-checkout-and-brand-agents) — Copilot 内结账，接入 PayPal、Shopify 和 Stripe。商家仍是 merchant of record，保留交易、客户和履约数据。
- [PayPal：Agent Ready](https://developer.paypal.com/agent-ready/overview/) — 一次接入同时支持 ACP 和 UCP，覆盖 ChatGPT、Google AI Mode 和 Gemini。支持委托支付 token 和 Google Pay 凭证，不需要为每个平台单独开发。

## 商品目录与 Agent 接口

- [Schema.org Product](https://schema.org/Product) — 商品、Offer、价格、库存和评价的基础词汇。平台没有专用商品 Feed 时，它是最常见的兜底。
- [Google 商家信息结构化数据](https://developers.google.com/search/docs/appearance/structured-data/merchant-listing) — 商家信息展示所需的 `Product` 和 `Offer` 字段，包括价格、库存、配送和退货。
- [Shopify：Agentic commerce 开发者文档](https://shopify.dev/docs/agents) — Shop MCP 支持商品搜索、购物车、结账和订单历史；需要平台自己管理买家身份时，也可以直接接 UCP。
- [OpenAI：Commerce 文档](https://developers.openai.com/commerce) — ACP 商家文档：商品 Feed、结账会话、订单 Webhook 和支付委托。
- [Stripe：Agentic Commerce 文档](https://docs.stripe.com/agentic-commerce) — Shared Payment Token、Order Intents API 和 agent-ready checkout。可与 ACP、UCP 以及兼容的支付服务商配合。
- [Brand Design Ltd.：bd-commerce/1](https://branddesign.host/commerce/v1/manifest) — 面向 Agent 下单和支付的直连 REST 接口，提供公开的 manifest 和 OpenAPI 3.0 描述。Agent 可自行注册，每个请求都用 HMAC-SHA256 签名；下单和支付要求 Agent 通过其开发方域名的验证，Agent 自有域名上的 DNS TXT 记录还可以设定所有者的消费上限。

## 支付、身份与风控

- [Visa：Agentic Payments 报告（PDF）](https://www.visa.com/vcom-assets/content/dam/visa/reimagine-visa/thought-leadership/documents/agentic-payments-report.pdf) — 对比 ACP、UCP、AP2、TAP、x402 和 MPP；覆盖交易量、商家与 PSP 的角色，以及发现到结账之间的缺口。
- [Mastercard：Agent Pay for Machines](https://www.mastercard.com/by/ru/news-and-trends/press/2026/june/mastercard-launches-agent-pay-for-machines.html) — 机器对机器支付，包含可验证意图、机构设定的消费权限，以及卡、账户和稳定币结算。发布时公布了 30 多家合作方。
- [Stripe：Shared Payment Tokens](https://docs.stripe.com/agentic-commerce/concepts/shared-payment-tokens) — 一种委托支付凭证，让 Agent 完成购买，同时不把底层卡号暴露给 Agent。

## 数据与市场信号

- [Adobe：2026 美国网络星期一](https://news.adobe.com/news/2026/12/us-cyber-monday-hits-record) — Adobe Analytics 测得美国零售站点 AI 流量同比增长 91%，AI 流量转化率高出 72%，每次访问收入高出 103%。
- [Salesforce：2026 网络星期结果](https://www.salesforce.com/news/press-releases/2026/12/03/cyber-week-results-2026/) — 厂商自报数据：AI 与 Agent 影响了全球 3524 亿美元网络星期销售中的 775 亿美元；五分之一消费者从 AI 开始购物；品牌站点近三分之一访问为非人类流量。
- [HUMAN Security：2026 年 10 月 Agent 流量报告](https://www.humansecurity.com/learn/blog/october-2026-agentic-traffic/) — HUMAN 网络遥测：8 月到 10 月 Agent 流量增长约 8 倍；85% 的请求落在商品和搜索页，结账请求量环比增长 117%。

## 中文资料

- [腾讯新闻：B2A 时代会来吗](http://news.qq.com/rain/a/20261209A054XX00) — 结合 Adobe 2026 年数据，分析 Agent 推荐的重叠度，以及价格与信任之间的取舍。
- [36Kr：B2A 的崛起](https://36kr.com/p/4066736981316486) — a16z B2A 文章的中文编译，附 Shopify、Human Security、Supabase、Vercel 和 Stripe 的采用数据。
- [AWS 中国：什么是智能体商务](https://aws.amazon.com/cn/what-is/agentic-commerce/) — 用中文解释智能体商务、B2A 以及 Agent 发起交易背后的基础设施。
- [新浪财经：赛富时预测 2026 网络星期](http://finance.sina.cn/2026-11-12/detail-iniyntuz3784587.d.html) — Salesforce 对 2026 网络星期的预测，以及 AI 与 Agent 影响销售的占比。

## 工具与 SDK

- [agentic-commerce-protocol/agentic-commerce-protocol](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol) — ACP 规范、Schema 和参考实现。
- [Universal-Commerce-Protocol/ucp](https://github.com/Universal-Commerce-Protocol/ucp) — UCP 规范、SDK 和参考实现。
- [google-agentic-commerce/AP2](https://github.com/google-agentic-commerce/AP2) — AP2 规范、示例和 SDK。
- [coinbase/x402](https://github.com/coinbase/x402) — x402 的 TypeScript 和 Python SDK、facilitator 与示例。
- [paypal/agent-toolkit](https://github.com/paypal/agent-toolkit) — 创建订单、订阅、发票以及商品发现的工具集。
- [Shopify：WebMCP 工具](https://shopify.dev/docs/api/web-mcp) — Shopify 在 Liquid 和 Hydrogen 店面暴露的 WebMCP 工具，支持商品搜索、购物车、结账和页面导航。

## 参与贡献

欢迎提交 PR。每个 PR 加一条链接，说明它能证明或记录什么，并标注来源是官方、厂商还是第三方。失效链接会定期清理。

## 许可证

本清单以 [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/) 发布。引用文章、图片和商标的版权归各自所有者。本清单由社区维护，不隶属于任何厂商。
