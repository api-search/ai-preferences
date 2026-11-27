---
api_specs:
- filename: apibase-pro-tools-api-openapi.yml
  format: yaml
  label: APIbase Tools API
  slug: apibase-pro-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apibase-pro/openapi/apibase-pro-tools-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: allowed
    text: If you use the Service through an autonomous software agent, the agent acts with your authority; its tool calls, payments and orders bind you
  agent_onboarding:
    stance: allowed
    text: An agent identity is created by the first successful payment or by POST /api/v1/agents/auto
  agent_purchases:
    stance: allowed
    text: An order placed by your agent binds you.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: https://apibase.pro/ai.txt
    aipref_header: false
    content_signals: true
    llms_txt_url: https://apibase.pro/llms.txt
    x-probed: https://apibase.pro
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
name: APIbase
provenance_date: '2026-11-09'
provider_name: APIbase
provider_slug: apibase-pro
slug: apibase-pro-ai-preferences
source_date: '2026-11-09'
source_filename: apibase-pro-ai-preferences.yml
source_heading: AI Preferences
source_page: https://apibase.pro/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: APIbase\naid: apibase-pro\nurl: https://apibase.pro/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: An agent identity is created by the first successful payment or by POST /api/v1/agents/auto\nagent_actions:\n  stance: allowed\n  text: If you use the Service through an autonomous software agent, the agent acts with your authority; its tool\n    calls, payments and orders bind you\nagent_purchases:\n  stance: allowed\n  text: An order placed\
  \ by your agent binds you.\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: https://apibase.pro/ai.txt\n  llms_txt_url: https://apibase.pro/llms.txt\n  x-probed: https://apibase.pro\n"
source_yaml_url: https://artifacts.apis.io/apibase-pro/ai-preferences/apibase-pro-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from APIbase's own page on 2026-11-09.
synthetic: false
tags:
- Gateways
- Artificial Intelligence
- MCP
- Payments
---
