# 上架资料（Store Listing）

> 用于懒猫应用商店后台填写。`package.yml` 中已包含名称/描述/使用须知的 zh/en 版本；截图需在开发者中心上传（本仓库未包含，可从运行中的应用界面截取：主页表单、Provider Catalog、计划确认页、报告页）。

## 一句话简介（zh）

输入域名，用真实 AI 大模型回答审计你的品牌可见性与竞品表现，每条结论都有据可查。

## 一句话简介（en）

Audit your brand visibility in real AI answers — evidence-linked reports, BYOK, self-hosted.

## 关键词

- 中文：GEO、AI 可见性、品牌监控、竞品分析、AI 搜索优化、AEO、大模型审计、关键词分析、引用溯源
- English: GEO, AI visibility, brand monitoring, competitor analysis, AI search optimization, answer engine optimization, LLM audit, keyword analysis, citation tracking

## 详细描述（zh）

NiubiGEO 是一款开源、自托管的 AI 品牌可见性与竞品审计工具（GEO / AEO）。

- **输入一个域名**：自动发现品牌、所属品类、竞品和关键词（基于站点证据，而非凭空生成）。
- **确认后再执行**：生成一组真实客户会问的问题清单，由你逐条确认、增删后才会调用 AI 厂商 API。
- **真实 API、自带密钥（BYOK）**：支持 OpenRouter、OpenAI、Anthropic、Gemini、Perplexity、DeepSeek 及任意 OpenAI 兼容接口；密钥可在网页内直接配置，也可以安装时填写。
- **可追溯的报告**：每个结论都链接到具体的 AI 回答或引用来源；确认竞品与"可能相关品牌"分开列出；证据不足时明确拒绝下结论。
- **厂商原生联网搜索**：可开关，关闭时绝不发送任何搜索/ grounding 工具。
- **数据都在你的盒子上**：报告、密钥、审计计划草稿、表单状态全部本地持久化，支持多浏览器同步；升级不丢数据。

没有配置密钥时，审计会被明确阻止——本工具绝不生成虚假的"分析结果"。

## 详细描述（en）

NiubiGEO is an open-source, self-hosted AI brand visibility and competitor audit tool (GEO / AEO).

- **Start from a domain**: discovers the brand, category, competitors and keywords from real site evidence.
- **Confirm before running**: a set of real customer questions is generated for your review — no provider call happens until you confirm.
- **Real APIs, bring your own key**: OpenRouter, OpenAI, Anthropic, Gemini, Perplexity, DeepSeek, or any OpenAI-compatible endpoint. Keys can be managed in the web UI.
- **Evidence-linked reports**: every conclusion links to a concrete AI answer or cited source; insufficient evidence means no conclusion.
- **Provider-native web search**: optional, off means no search tools are sent at all.
- **Your data stays on your box**: reports, keys, plan drafts and form state persist locally and sync across browsers.

Without a configured key, audits are blocked — the tool never fabricates results.
