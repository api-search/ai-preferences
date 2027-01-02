---
api_specs:
- filename: alphaai-calendar-api-openapi.yml
  format: yaml
  label: AlphAI Calendar API
  slug: alphaai-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphaai/openapi/alphaai-calendar-api-openapi.yml
- filename: alphaai-news-api-openapi.yml
  format: yaml
  label: AlphAI News API
  slug: alphaai-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphaai/openapi/alphaai-news-api-openapi.yml
- filename: alphaai-symbols-api-openapi.yml
  format: yaml
  label: AlphAI Symbols API
  slug: alphaai-symbols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphaai/openapi/alphaai-symbols-api-openapi.yml
- filename: alphaai-coverage-api-openapi.yml
  format: yaml
  label: AlphAI Coverage API
  slug: alphaai-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphaai/openapi/alphaai-coverage-api-openapi.yml
- filename: alphaai-radar-api-openapi.yml
  format: yaml
  label: AlphAI Radar API
  slug: alphaai-radar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphaai/openapi/alphaai-radar-api-openapi.yml
- filename: alphaai-stories-api-openapi.yml
  format: yaml
  label: AlphAI Stories API
  slug: alphaai-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphaai/openapi/alphaai-stories-api-openapi.yml
- filename: alphaai-oauth-api-openapi.yml
  format: yaml
  label: AlphAI OAuth API
  slug: alphaai-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphaai/openapi/alphaai-oauth-api-openapi.yml
- filename: alphaai-well-known-api-openapi.yml
  format: yaml
  label: AlphAI .well Known API
  slug: alphaai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphaai/openapi/alphaai-well-known-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: allowed
    text: 'Permitted use: building AI agents, trading bots, dashboards, internal research and monitoring tools.'
  agent_onboarding:
    stance: conditional
    text: Generating multiple accounts to evade quotas — including registrations from disposable/temporary email addresses or automated sign-ups — is prohibited (§8.2)
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://alphai.io/llms.txt
    x-probed: https://alphai.io
  train_ai:
    stance: conditional
    text: Use our data to train, fine-tune, or build models or datasets intended to replicate, compete with, or substitute for the Service
  train_genai:
    stance: conditional
    text: Use our data to train, fine-tune, or build models or datasets intended to replicate, compete with, or substitute for the Service
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: AlphAI
provenance_date: '2026-11-09'
provider_name: AlphAI
provider_slug: alphaai
slug: alphaai-ai-preferences
source_date: '2026-11-09'
source_filename: alphaai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://alphai.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AlphAI\naid: alphaai\nurl: https://alphai.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Use our data to train, fine-tune, or build models or datasets intended to replicate, compete with, or substitute\n    for the Service\ntrain_genai:\n  stance: conditional\n  text: Use our data to train, fine-tune, or build models or datasets intended to replicate, compete with, or substitute\n    for the Service\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: Generating multiple accounts to evade quotas — including registrations from disposable/temporary\
  \ email addresses\n    or automated sign-ups — is prohibited (§8.2)\nagent_actions:\n  stance: allowed\n  text: 'Permitted use: building AI agents, trading bots, dashboards, internal research and monitoring tools.'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://alphai.io/llms.txt\n  x-probed: https://alphai.io\n"
source_yaml_url: https://artifacts.apis.io/alphaai/ai-preferences/alphaai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from AlphAI's own page on 2026-11-09.
synthetic: false
tags:
- Financial News
- Stock Market
- SEC Filings
- Insider Trading
- Fintech
- Market Data
- Sentiment
- AI Agents
- MCP
- LLM
- Trading
---
