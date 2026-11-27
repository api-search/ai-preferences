---
api_specs:
- filename: mcprating-io-openapi-generated.yml
  format: yaml
  label: mcprating-io API
  slug: mcprating-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcprating-io/openapi/_ae-authored/mcprating-io-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: scrape or use automated means in a way that places an unreasonable load on the Service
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
    content_signals: false
    llms_txt_url: null
    x-probed: https://mcprating.io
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
name: mcprating-io
provenance_date: '2026-11-10'
provider_name: mcprating-io
provider_slug: mcprating-io
slug: mcprating-io-ai-preferences
source_date: '2026-11-10'
source_filename: mcprating-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://mcprating.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: mcprating-io\naid: mcprating-io\nurl: https://mcprating.io/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: scrape or use automated means in a way that places an unreasonable load on the Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://mcprating.io\n"
source_yaml_url: https://artifacts.apis.io/mcprating-io/ai-preferences/mcprating-io-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from mcprating-io's own page on 2026-11-10.
synthetic: false
tags:
- Company
- MCP
- Platform
- Catalog
- Security
---
