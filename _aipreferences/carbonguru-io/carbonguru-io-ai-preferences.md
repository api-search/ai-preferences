---
api_specs:
- filename: carbonguru-io-analysis-api-openapi.yml
  format: yaml
  label: CarbonGuru Analysis API
  slug: carbonguru-io-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonguru-io/openapi/carbonguru-io-analysis-api-openapi.yml
- filename: carbonguru-io-history-api-openapi.yml
  format: yaml
  label: CarbonGuru History API
  slug: carbonguru-io-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonguru-io/openapi/carbonguru-io-history-api-openapi.yml
- filename: carbonguru-io-offsets-api-openapi.yml
  format: yaml
  label: CarbonGuru Offsets API
  slug: carbonguru-io-offsets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonguru-io/openapi/carbonguru-io-offsets-api-openapi.yml
- filename: carbonguru-io-reference-api-openapi.yml
  format: yaml
  label: CarbonGuru Reference API
  slug: carbonguru-io-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonguru-io/openapi/carbonguru-io-reference-api-openapi.yml
- filename: carbonguru-io-service-api-openapi.yml
  format: yaml
  label: CarbonGuru Service API
  slug: carbonguru-io-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonguru-io/openapi/carbonguru-io-service-api-openapi.yml
- filename: carbonguru-io-store-api-openapi.yml
  format: yaml
  label: CarbonGuru Store API
  slug: carbonguru-io-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonguru-io/openapi/carbonguru-io-store-api-openapi.yml
- filename: carbonguru-io-webhooks-api-openapi.yml
  format: yaml
  label: CarbonGuru Webhooks API
  slug: carbonguru-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonguru-io/openapi/carbonguru-io-webhooks-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: that agent can perform carbon analysis, search your history, and manage your offset cart on your behalf, subject to the permissions you grant during authorization.
  agent_onboarding:
    stance: allowed
    text: Connect CarbonGuru to AI assistants including Claude, ChatGPT, Gemini, and Copilot via the Model Context Protocol (MCP).
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: CarbonGuru uses AI to identify what you purchased
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://carbonguru.io
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: CarbonGuru
provenance_date: '2026-11-09'
provider_name: CarbonGuru
provider_slug: carbonguru-io
slug: carbonguru-io-ai-preferences
source_date: '2026-11-09'
source_filename: carbonguru-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://carbonguru.io/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CarbonGuru\naid: carbonguru-io\nurl: https://carbonguru.io/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: CarbonGuru uses AI to identify what you purchased\nagent_onboarding:\n  stance: allowed\n  text: Connect CarbonGuru to AI assistants including Claude, ChatGPT, Gemini, and Copilot via the Model Context\n    Protocol (MCP).\nagent_actions:\n  stance: conditional\n  text: that agent can perform carbon analysis, search your history, and manage your offset cart on your behalf,\n    subject to\
  \ the permissions you grant during authorization.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://carbonguru.io\n"
source_yaml_url: https://artifacts.apis.io/carbonguru-io/ai-preferences/carbonguru-io-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from CarbonGuru's own page on 2026-11-09.
synthetic: false
tags:
- Carbon Footprinting
- Automated Offsetting
- E-Commerce
- Marketplace
- B2B
- Consumer
- Sustainability
---
