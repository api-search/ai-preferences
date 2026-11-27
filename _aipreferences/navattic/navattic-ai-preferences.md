---
api_specs:
- filename: navattic-health-api-openapi.yml
  format: yaml
  label: Navattic Health API
  slug: navattic-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navattic/openapi/navattic-health-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Customer is responsible for all actions taken by AI Features initiated through Customer's account, including any consequences arising from automated browser interactions.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Customer shall not use AI Features to process, store, or interact with personally identifiable information, protected health information, financial account data, or any other sensitive or regulated data
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://www.navattic.com/llms.txt
    x-probed: https://www.navattic.com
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
name: Navattic
provenance_date: '2026-11-10'
provider_name: Navattic
provider_slug: navattic
slug: navattic-ai-preferences
source_date: '2026-11-10'
source_filename: navattic-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.navattic.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Navattic\naid: navattic\nurl: https://www.navattic.com/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Customer shall not use AI Features to process, store, or interact with personally identifiable information,\n    protected health information, financial account data, or any other sensitive or regulated data\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Customer is responsible for all actions taken by AI Features initiated through\
  \ Customer's account, including\n    any consequences arising from automated browser interactions.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.navattic.com/llms.txt\n  x-probed: https://www.navattic.com\n"
source_yaml_url: https://artifacts.apis.io/navattic/ai-preferences/navattic-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Navattic's own page on 2026-11-10.
synthetic: false
tags:
- Interactive Demos
- Product Demo
- Sales Enablement
- Marketing
- No-Code
- Webhook
- CRM Integration
- Sales Automation
- MCP
- Agents
- Product Analytics
- A2A
---
