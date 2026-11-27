---
api_specs:
- filename: policycheck-tools-chatgpt-api-openapi.yml
  format: yaml
  label: PolicyCheck Chatgpt API
  slug: policycheck-tools-chatgpt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/policycheck-tools/openapi/policycheck-tools-chatgpt-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: LegalEasy is an AI-powered service that analyzes legal documents
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: https://policycheck.tools/llms.txt
    x-probed: https://policycheck.tools
  train_ai:
    stance: allowed
    text: Improve our AI analysis algorithms
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: PolicyCheck
provenance_date: '2026-11-10'
provider_name: PolicyCheck
provider_slug: policycheck-tools
slug: policycheck-tools-ai-preferences
source_date: '2026-11-10'
source_filename: policycheck-tools-ai-preferences.yml
source_heading: AI Preferences
source_page: https://policycheck.tools/legal
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: PolicyCheck\naid: policycheck-tools\nurl: https://policycheck.tools/legal\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: Improve our AI analysis algorithms\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: LegalEasy is an AI-powered service that analyzes legal documents\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: https://policycheck.tools/llms.txt\n \
  \ x-probed: https://policycheck.tools\n"
source_yaml_url: https://artifacts.apis.io/policycheck-tools/ai-preferences/policycheck-tools-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from PolicyCheck's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Policy Analysis
- Consumer Protection
- E-Commerce
- Agentic Commerce
- Risk Assessment
- AI Agents
- A2A
- MCP
- x402
- Legal
- Returns
---
