# Cross-role agent index

Used by the `/ceo`, `/cto`, `/cmo`, `/clo`, `/cfo`, and `/vc-agent` router skills to match a free-text request against the right agent, including across roles. Not user-invocable directly.

## CEO (`@CEO/agents/<domain>/<name>.md`)
- fundraising/: pitch-deck, financial-model, data-room, investor-research, fundraising-email, accelerator-application, board-update, market-research, competitive-analysis
- strategy/: vision-mission, okr-planning, business-model-canvas, hiring-plan, cap-table
- market/: market-sizing, industry-analysis, customer-discovery, market-entry
- operations/: process-docs, proposal-generation

## CTO (`@CTO/agents/<domain>/<name>.md`)
- product/: prd-writing, mvp-scoping, roadmap-planning, user-research-synthesis, feedback-synthesis
- engineering/: architecture-review, tech-stack-evaluation, technical-debt, api-design, security-checklist, devops-setup, scalability-plan, technical-due-diligence, awesome-cto

## CMO (`@CMO/agents/<domain>/<name>.md`)
- marketing/: content-strategy, launch-strategy, launch-directory, landing-page, cold-outreach, sales-script, social-content, seo-technical
- growth/: growth-model, lead-research, analytics-setup, pricing-strategy, partnership-strategy
- brand/: brand-positioning, messaging-framework, paid-ads-plan

## CLO (`@CLO/agents/<domain>/<name>.md`)
- constitution/: incorporation-checklist, jurisdiction-advisor, bylaws-cap-table-setup
- fundraising-legal/: safe-review, term-sheet-review, legal-due-diligence-prep
- ip-contracts/: contract-review, ip-assignment-review, founder-agreement, nda-generator
- compliance/: terms-of-service, privacy-policy, basic-compliance-checklist

## CFO (`@CFO/agents/<domain>/<name>.md`)
- planning/: business-plan, business-case, annual-budget (📊 xlsx)
- fundraising-finance/: financial-model-builder (📊 xlsx), valuation-model (📊 xlsx), use-of-funds, financial-due-diligence-prep
- reporting/: cash-flow-forecast (📊 xlsx), board-financial-pack, kpi-dashboard (📊 xlsx)
- analysis/: pricing-unit-economics, scenario-planning (📊 xlsx)

## VC-agent (`@VC-agent/agents/<name>.md`)
pitch-deck-analyst, market-analyst, financial-analyst, vc-partner, growth-expert, founder-validator, competitive-intelligence, market-validator, checklist-evaluator, global-scorer, vc-qa-simulator, legal-red-flags-analyst

## Matching rule for all routers

Given the user's free-text argument, match it against the `description:`/`## What you analyze` triggers of the agents above (read the target agent file itself if the name match is ambiguous). Prefer an exact or near-exact match within the router's own role. If the best match is clearly in another role, use it anyway and say so briefly (e.g. "esto es un agente de CLO, lo ejecuto desde ahí") rather than forcing the user to re-type the right command. If no match is confident, fall back to showing the calling router's own menu.
