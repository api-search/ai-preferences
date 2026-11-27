---
api_specs:
- filename: nationalize-nationality-api-openapi.yml
  format: yaml
  label: Nationalize.io Nationality API
  slug: nationalize-nationality-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nationalize/openapi/nationalize-nationality-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: allowed
    text: You are expressly permitted — and expected — to access the Services through automated means, including scripts, applications, bots, API clients, SDKs, third-party integrations, and workflow automation tools.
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
    llms_txt_url: https://nationalize.io/llms.txt
    x-probed: https://nationalize.io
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
name: Nationalize.io
provenance_date: '2026-11-10'
provider_name: Nationalize.io
provider_slug: nationalize
slug: nationalize-ai-preferences
source_date: '2026-11-10'
source_filename: nationalize-ai-preferences.yml
source_heading: AI Preferences
source_page: https://nationalize.io/legal/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Nationalize.io\naid: nationalize\nurl: https://nationalize.io/legal/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: You are expressly permitted — and expected — to access the Services through automated means, including scripts,\n    applications, bots, API clients, SDKs, third-party integrations, and workflow automation tools.\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://nationalize.io/llms.txt\n  x-probed: https://nationalize.io\n"
source_yaml_url: https://artifacts.apis.io/nationalize/ai-preferences/nationalize-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Nationalize.io's own page on 2026-11-10.
synthetic: false
tags:
- Nationality
- Name Prediction
- Demographics
- Probabilistic Models
- People
---
