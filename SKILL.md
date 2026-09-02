---
name: pe-vc-investor-report
description: Research and draft PE/VC fund quarterly portfolio-company operating updates in Chinese. Use when the user provides a company name, report period, internal materials, news, announcements, interview notes, WeChat posts, website updates, or asks for a fund quarterly report / LP report / investor relations company operating description.
---

# PE/VC Investor Report

## Purpose

Use this skill to turn a portfolio company's internal materials plus public information into one polished Chinese paragraph for a fund quarterly report or investor report.

Default deliverable: a single "公司经营情况描述" paragraph unless the user asks for sources, audit notes, or a different format. For mature portfolio tracking, the paragraph can begin with "报告期内，公司..."; for recently invested projects or first-time entries, prefer a company-profile opening such as "公司是一家..."、"公司定位于..."、"公司聚焦...".

## Inputs To Collect

Before drafting, identify:

- Company name, aliases, English name, product names, founders, or website if provided.
- Report period. If absent, ask once; if the user has provided a fixed period in the task, use that period.
- Internal materials from the user, including pasted notes, files, meeting minutes, or project updates.
- Disclosure preference if mentioned: final paragraph only, or paragraph plus source/evidence notes.

Do not wait for perfect inputs. If company name and report period are available, proceed with research and clearly separate confirmed facts from omitted or uncertain items.

## Research Workflow

1. Search public sources unless the user explicitly says not to browse.
2. Complete the three-channel search gate before drafting. Search and record results from all three channels:
   - News and authoritative media: reputable business/industry media, government/association pages, regulatory/standards-body pages, university/hospital pages, and official event pages.
   - Company official sources: company website, press releases, blog, investor/news page, product/project pages, and official event pages hosted by the company.
   - WeChat public-account sources: the company's official WeChat public account, WeChat articles indexed on the web, official reposts, ecosystem partner reposts, and user-provided WeChat links.
3. Do not treat a general web search as a substitute for the three-channel gate. Use separate targeted queries for news/media, company website, and WeChat. If a channel has no accessible result, record "未检索到可核验结果" for that channel instead of silently skipping it.
4. Prioritize authoritative and traceable sources:
   - Company official website, press releases, blog, investor/news page.
   - Company official WeChat public account posts or reposts from official ecosystem accounts.
   - Regulatory/industry association/government/university/hospital/standards-body pages.
   - Reputable business or industry media, used mainly to corroborate public facts.
5. Use targeted Chinese and English queries:
   - `公司名 2026 第一季度`
   - `公司名 2026 1月 OR 2月 OR 3月`
   - `公司名 产品 发布 合作 入选 认证 标准`
   - `公司名 site:公司官网域名`
   - `公司名 微信 公众号 2026`
   - `site:mp.weixin.qq.com 公司名 2026`
   - `site:mp.weixin.qq.com 公司名 报告期月份关键词`
   - `site:mp.weixin.qq.com 公司名 产品 合作 展会 入选 认证`
   - `公司名 微信公众号 2026 报告期月份关键词`
6. For WeChat content, use web-indexed WeChat pages, official reposts, company website reposts, ecosystem partner reposts, Sogou/WeChat-search-style queries when accessible, or user-provided links. If a source is inaccessible, do not invent its contents.
7. If the user says a specific WeChat article exists, treat that as a strong retrieval clue. Search again with the exact date, title fragments, article phrases, and account/company name. If the article still cannot be opened through available tools, ask the user for the WeChat link, screenshot, title, or pasted text instead of concluding that the article does not exist.
8. Keep an evidence ledger while reading: channel, source title, URL, source type, publication date, event date if different, and the specific report-period facts extracted.
9. Merge public findings with user internal materials. Treat internal materials as useful but not automatically publishable; apply confidentiality and disclosure filters.

## Filtering Rules

Only keep facts clearly tied to the report period. If the event date is unclear, omit it unless the user explicitly confirms it belongs to the period.

Prefer facts about:

- Product release, version iteration, product performance, or solution capability.
- R&D, technology validation, clinical/pipeline progress, device development, certification, or standards work.
- Commercialization, customer validation, order delivery, market expansion, channel progress, or scenario deployment.
- Ecosystem cooperation, industry collaboration, public projects, academic/clinical/industrial partnerships.
- Public qualifications, awards, rankings, government/industry recognition, or conference participation.
- Team or organization progress, only when clearly relevant and not sensitive.
- A short, business-specific future plan.

Exclude from the final paragraph:

- Negative or risk information.
- Financial metrics, financing, valuation, IPO, M&A, exit, transaction, cash flow, profitability, costs, revenue, GMV, or fundraising details.
- Unconfirmed quarterly tracking, old background, historical capability, or generic industry context.
- Sensitive customer, partner, supplier, channel, buyer, or investor names unless clearly public and appropriate for investor-report disclosure.

When a concrete commercial counterparty is sensitive, anonymize while preserving business meaning, such as "某中国主要运营商", "某低空文旅综合服务商", "某全球大型零售连锁企业", "相关生态伙伴", or "多家头部客户".

## Drafting Workflow

Before drafting, read `references/writing-standard.md` and apply it as the detailed writing standard.

Draft in this order:

1. Identify the project type:
   - Mature portfolio tracking: prioritize report-period operating progress.
   - Recently invested project / first-time entry: write a compact company profile that explains what the company does, what product/technology/platform capability exists, applicable scenarios, current stage, and next actions. Do not force a quarterly-progress chronology.
2. Identify the strongest report-period operating facts, and for first-time entries identify essential non-quarterly background facts that help explain the company's current operating state without presenting them as report-period events.
3. If the report also contains an "投资价值" section, avoid repeating market size, industry trend, investment thesis, founder halo, or "why invest" arguments. Convert only what is needed into operating-state language.
4. Remove facts blocked by confidentiality, finance/capital-markets, negativity, or weak date support.
5. Organize facts into a one-paragraph progression: company positioning or key operating fact, core product/technology/platform capability, applicable scenarios, current stage or validation progress, customer/market/ecosystem progress if any, then future action.
6. Convert technical details into business meaning for non-specialist LP/investor readers, explaining or replacing English acronyms and specialized terms when needed.
7. Check subject attribution before writing a claim: distinguish company achievements, founder/team prior experience, joint research, partner achievements, and planned milestones.
8. Run a final quality check for period accuracy, sensitive disclosure, prohibited financial/capital information, hype language, jargon, long sentences, and sentence/punctuation continuity.

## Output Behavior

If the user asks for a final report paragraph only, output only the paragraph.

If the user asks for research support, or if browsing was performed and the user did not prohibit notes, include:

- `经营情况描述`: the final paragraph.
- `依据摘要`: short bullets with source links and dates, grouped or labeled by the three searched channels when useful: news/media, company official sources, and WeChat/public-account sources. If any channel had no accessible evidence, say so briefly.
- `未采用信息`: only if useful, briefly state categories omitted, such as out-of-period, financing, negative, or unconfirmed facts.

Do not expose chain-of-thought. Keep evidence notes concise and source-grounded.

## Quality Bar

The final paragraph should feel like fund quarterly-report prose:

- Objective, positive or neutral, restrained, and information-dense.
- Specific enough to show actual quarterly progress.
- Free of marketing slogans, unsupported "leading" claims, and internal chat language.
- Free of financial, financing, exit, M&A, valuation, revenue, cost, profit, and cash-flow references.
- Safe for semi-external investor-report circulation.
