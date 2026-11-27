---
api_specs:
- filename: 5arz-com-api-openapi.json
  format: json
  label: 5arz Proof-of-Human API API
  slug: 5arz-proof-of-human-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/5arz-com/openapi/_original/5arz-com-api-openapi.json
claim_count: 1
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://5arz.com/llms.txt
    x-probed: https://5arz.com
  train_ai:
    stance: allowed
    text: Your anonymized answers may be licensed or sold to AI research organizations and labeled-data buyers as part of our revenue model.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: 5arz
provenance_date: '2026-11-09'
provider_name: 5arz
provider_slug: 5arz-com
slug: 5arz-com-ai-preferences
source_date: '2026-11-09'
source_filename: 5arz-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://5arz.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: 5arz\naid: 5arz-com\nurl: https://5arz.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: Your anonymized answers may be licensed or sold to AI research organizations and labeled-data buyers as\n    part of our revenue model.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://5arz.com/llms.txt\n\
  \  x-probed: https://5arz.com\n"
source_yaml_url: https://artifacts.apis.io/5arz-com/ai-preferences/5arz-com-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from 5arz's own page on 2026-11-09.
synthetic: false
tags:
- Human Verification
- Artificial Intelligence
- Privacy
- Developer Tools
- Authentication
---
