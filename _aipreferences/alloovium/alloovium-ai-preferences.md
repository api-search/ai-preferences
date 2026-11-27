---
api_specs:
- filename: openapi.json
  format: json
  label: Alloovium API
  slug: alloovium-api
  spec_type: OpenAPI
  url: https://api.alloovium.com/api/v2/openapi.json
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
    text: You authorise us and the providers needed for the feature to host, copy, transmit, index, analyse and display Customer Content to provide the requested service
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://www.alloovium.com
  train_ai:
    stance: prohibited
    text: These terms do not grant us permission to sell Customer Content or use it to train a general-purpose model.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Alloovium
provenance_date: '2026-11-09'
provider_name: Alloovium
provider_slug: alloovium
slug: alloovium-ai-preferences
source_date: '2026-11-09'
source_filename: alloovium-ai-preferences.yml
source_heading: AI Preferences
source_page: https://app.alloovium.com/docs/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Alloovium\naid: alloovium\nurl: https://app.alloovium.com/docs/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: These terms do not grant us permission to sell Customer Content or use it to train a general-purpose model.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: You authorise us and the providers needed for the feature to host, copy, transmit, index, analyse and display\n    Customer Content to provide the requested service\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.alloovium.com\n"
source_yaml_url: https://artifacts.apis.io/alloovium/ai-preferences/alloovium-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Alloovium's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Construction
- Document Intelligence
- Compliance
- Artificial Intelligence
- Construction Technology
- Documents
- MCP
---
