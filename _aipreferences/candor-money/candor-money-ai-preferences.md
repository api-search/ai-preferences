---
api_specs:
- filename: candor-money-conversations-api-openapi.yml
  format: yaml
  label: Candor Finance Conversations API
  slug: candor-money-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/candor-money/openapi/candor-money-conversations-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: An agent using an authorized CLI or remote MCP client can access the Candor data and operations allowed by that client's scopes.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://candor.money/llms.txt
    x-probed: https://candor.money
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
name: Candor Finance
provenance_date: '2026-11-09'
provider_name: Candor Finance
provider_slug: candor-money
slug: candor-money-ai-preferences
source_date: '2026-11-09'
source_filename: candor-money-ai-preferences.yml
source_heading: AI Preferences
source_page: https://candor.money/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Candor Finance\naid: candor-money\nurl: https://candor.money/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: An agent using an authorized CLI or remote MCP client can access the Candor data and operations allowed\n    by that client's scopes.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://candor.money/llms.txt\n  x-probed: https://candor.money\n"
source_yaml_url: https://artifacts.apis.io/candor-money/ai-preferences/candor-money-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Candor Finance's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Finance
- Artificial Intelligence
- Personal Finance
- Budgeting
---
